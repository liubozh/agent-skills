# StorageService 核心类

框架无关的 TOS 存储服务封装，可直接复制到任何 Python 项目使用。

## 完整实现

```python
"""Volcengine TOS object storage service.

框架无关实现 — 不依赖任何 Web 框架或配置系统。
通过构造函数传入配置，或使用 from_env() 从环境变量读取。
"""

from __future__ import annotations

import hashlib
import logging
import os
import time
import uuid
from datetime import datetime

import tos

logger = logging.getLogger(__name__)


def make_object_key(
    resource_type: str,
    ext: str,
    *,
    env: str = "",
) -> str:
    """生成完整的 TOS Object Key，含环境前缀。

    格式: {env}/{resource_type}/{YYYY}/{MM}/{uuid}.{ext}
    示例: production/character/2026/04/a1b2c3d4e5f6.jpg

    此 key 直接存入 DB storage_path，与 TOS 实际路径一一对应。
    """
    env = env or os.getenv("APP_ENV", "development")
    now = datetime.now()
    return (
        f"{env}/{resource_type}"
        f"/{now.strftime('%Y')}/{now.strftime('%m')}"
        f"/{uuid.uuid4().hex}.{ext}"
    )


class StorageService:
    """火山引擎 TOS 对象存储服务封装。

    所有文件的上传、下载、预签名 URL 生成统一通过此服务完成。
    客户端惰性初始化，仅在首次调用时创建。

    用法 1 — 直接传参:
        storage = StorageService(
            ak="your-ak", sk="your-sk",
            endpoint="tos-cn-guangzhou.volces.com",
            region="cn-guangzhou",
            bucket="my-bucket",
        )

    用法 2 — 从环境变量读取:
        storage = StorageService.from_env()

    用法 3 — 全局单例（模块底部）:
        storage = StorageService.from_env()
    """

    _client: tos.TosClientV2 | None = None

    def __init__(
        self,
        *,
        ak: str,
        sk: str,
        endpoint: str,
        region: str,
        bucket: str,
        presign_expires: int = 3600,
        cdn_domain: str = "",
        cdn_auth_key: str = "",
        cdn_auth_expires: int = 3600,
    ):
        self._ak = ak
        self._sk = sk
        self._endpoint = endpoint
        self._region = region
        self._bucket = bucket
        self._presign_expires = presign_expires
        self._cdn_domain = cdn_domain
        self._cdn_auth_key = cdn_auth_key
        self._cdn_auth_expires = cdn_auth_expires

    @classmethod
    def from_env(cls) -> "StorageService":
        """从环境变量创建实例（支持 .env 文件，需自行加载）。"""
        return cls(
            ak=os.environ["TOS_ACCESS_KEY"],
            sk=os.environ["TOS_SECRET_KEY"],
            endpoint=os.getenv("TOS_ENDPOINT", "tos-cn-guangzhou.volces.com"),
            region=os.getenv("TOS_REGION", "cn-guangzhou"),
            bucket=os.environ["TOS_BUCKET"],
            presign_expires=int(os.getenv("TOS_PRESIGN_EXPIRES", "3600")),
            cdn_domain=os.getenv("TOS_CDN_DOMAIN", ""),
            cdn_auth_key=os.getenv("TOS_CDN_AUTH_KEY", ""),
            cdn_auth_expires=int(os.getenv("TOS_CDN_AUTH_EXPIRES", "3600")),
        )

    @property
    def client(self) -> tos.TosClientV2:
        if self._client is None:
            self._client = tos.TosClientV2(
                ak=self._ak,
                sk=self._sk,
                endpoint=self._endpoint,
                region=self._region,
            )
        return self._client

    @property
    def bucket(self) -> str:
        return self._bucket

    # ── 核心 CRUD ────────────────────────────────────────────────

    def upload(self, key: str, data: bytes, content_type: str) -> None:
        """上传文件到 TOS。"""
        self.client.put_object(
            bucket=self.bucket,
            key=key,
            content=data,
            content_type=content_type,
        )
        logger.info("Uploaded to TOS: %s (%d bytes)", key, len(data))

    def download(self, key: str) -> bytes:
        """下载文件内容。"""
        resp = self.client.get_object(bucket=self.bucket, key=key)
        return resp.read()

    def delete(self, key: str) -> None:
        """删除对象。"""
        self.client.delete_object(bucket=self.bucket, key=key)
        logger.info("Deleted from TOS: %s", key)

    def exists(self, key: str) -> bool:
        """检查对象是否存在。"""
        try:
            self.client.head_object(bucket=self.bucket, key=key)
            return True
        except tos.exceptions.TosServerError as exc:
            if exc.status_code == 404:
                return False
            raise

    # ── URL 生成 ─────────────────────────────────────────────────

    def generate_presigned_url(self, key: str, expires: int | None = None) -> str:
        """生成文件访问 URL。

        根据配置自动选择策略：
        1. CDN + Type-A 鉴权（cdn_domain + cdn_auth_key 均配置）
        2. CDN 无鉴权（仅 cdn_domain）
        3. TOS SDK 预签名 URL（兜底）
        """
        if self._cdn_domain:
            return self._cdn_url(
                key,
                domain=self._cdn_domain,
                auth_key=self._cdn_auth_key,
                auth_expires=self._cdn_auth_expires,
                expires=expires,
            )
        result = self.client.pre_signed_url(
            http_method=tos.HttpMethodType.Http_Method_Get,
            bucket=self.bucket,
            key=key,
            expires=expires or self._presign_expires,
        )
        return result.signed_url

    def public_url(self, key: str) -> str:
        """生成公有读 Bucket 的直接访问 URL（无签名）。

        仅在 Bucket 权限为公有读时使用。
        """
        return f"https://{self._bucket}.{self._endpoint}/{key}"

    def generate_thumbnail_url(
        self,
        key: str,
        *,
        width: int = 800,
        quality: int = 80,
        fmt: str = "webp",
        expires: int | None = None,
    ) -> str:
        """生成带 TOS 图片处理参数的访问 URL。

        TOS 服务端实时处理，无需预先生成缩略图；
        处理结果由 CDN 边缘节点缓存，后续请求直接命中。
        """
        process = f"image/resize,w_{width}/format,{fmt}/quality,q_{quality}"

        if self._cdn_domain:
            base_url = self._cdn_url(
                key,
                domain=self._cdn_domain,
                auth_key=self._cdn_auth_key,
                auth_expires=self._cdn_auth_expires,
                expires=expires,
            )
            sep = "&" if "?" in base_url else "?"
            return f"{base_url}{sep}x-tos-process={process}"

        result = self.client.pre_signed_url(
            http_method=tos.HttpMethodType.Http_Method_Get,
            bucket=self.bucket,
            key=key,
            expires=expires or self._presign_expires,
        )
        return f"{result.signed_url}&x-tos-process={process}"

    @staticmethod
    def _cdn_url(
        key: str,
        *,
        domain: str,
        auth_key: str = "",
        auth_expires: int = 3600,
        expires: int | None = None,
    ) -> str:
        """生成 CDN URL，如配置了鉴权密钥则附加 Type-A 签名。

        火山引擎 CDN Type-A 鉴权算法完整说明见同系列 volcengine-dcdn skill。
        """
        if not auth_key:
            return f"https://{domain}/{key}"

        uri = f"/{key}"
        ts = int(time.time()) + (expires or auth_expires)
        rand = uuid.uuid4().hex[:16]
        uid = "0"

        sign_str = f"{uri}-{ts}-{rand}-{uid}-{auth_key}"
        md5hash = hashlib.md5(sign_str.encode()).hexdigest()  # noqa: S324

        return f"https://{domain}/{key}?auth_key={ts}-{rand}-{uid}-{md5hash}"


# ── 全局单例（可选）──────────────────────────────────────────────
# 在模块级创建，整个进程复用同一个客户端
# storage = StorageService.from_env()
```

## Pydantic Settings 集成（可选）

如果项目使用 pydantic-settings，可以更优雅地管理配置：

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    TOS_ACCESS_KEY: str = ""
    TOS_SECRET_KEY: str = ""
    TOS_ENDPOINT: str = "tos-cn-guangzhou.volces.com"
    TOS_REGION: str = "cn-guangzhou"
    TOS_BUCKET: str = "my-bucket"
    TOS_PRESIGN_EXPIRES: int = 3600
    TOS_CDN_DOMAIN: str = ""
    TOS_CDN_AUTH_KEY: str = ""
    TOS_CDN_AUTH_EXPIRES: int = 3600
    APP_ENV: str = "development"

    model_config = {"env_file": ".env", "env_file_encoding": "utf-8"}

settings = Settings()

# 从 Settings 创建 StorageService
storage = StorageService(
    ak=settings.TOS_ACCESS_KEY,
    sk=settings.TOS_SECRET_KEY,
    endpoint=settings.TOS_ENDPOINT,
    region=settings.TOS_REGION,
    bucket=settings.TOS_BUCKET,
    presign_expires=settings.TOS_PRESIGN_EXPIRES,
    cdn_domain=settings.TOS_CDN_DOMAIN,
    cdn_auth_key=settings.TOS_CDN_AUTH_KEY,
    cdn_auth_expires=settings.TOS_CDN_AUTH_EXPIRES,
)
```
