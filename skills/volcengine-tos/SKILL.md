---
name: volcengine-tos
description: >-
  Volcengine TOS (火山引擎对象存储) integration — S3-compatible, language-neutral.
  Covers file upload/download, presigned URL generation, object key schema design,
  server-side image processing (x-tos-process), and CDN delivery patterns
  (public/private bucket × CDN combinations). USE WHEN: integrating Volcengine TOS
  for file storage, generating presigned or CDN-signed URLs, designing object key
  naming conventions, using TOS image resizing/transcoding, or architecting
  TOS + CDN delivery pipelines. Trigger words: TOS, volcengine, 火山引擎, 对象存储,
  object storage, presigned URL, S3, file upload, file download, 文件上传, 文件下载,
  图片处理, image processing, x-tos-process, object key, bucket, 文件存储.
  Companion: volcengine-dcdn (CDN auth & origin config for production deployments).
license: MIT
compatibility: >-
  Language-neutral core concepts. Python reference implementation requires
  Python 3.10+ and the tos SDK. Any S3-compatible SDK works for other languages.
metadata:
  author: liubozh
  version: "0.1.0"
---

# Volcengine TOS 对象存储 — 接入与最佳实践

> **S3 协议兼容** — 任何语言的 S3 SDK 均可对接火山引擎 TOS。
> 本指南核心概念（环境变量、Object Key 设计、部署场景选型）**语言无关**，
> 代码示例以 Python 为参考实现。

## 参考资料（按需加载）

| 文档 | 内容 | 加载时机 |
|------|------|----------|
| [deployment-scenarios.md](./references/deployment-scenarios.md) | 5 种部署场景（公有读/私有桶 × CDN）完整决策矩阵 | 架构选型、CDN 回源配置 |
| [storage-service.md](./references/storage-service.md) | Python `StorageService` 核心类 + Pydantic Settings 集成 | 首次集成、复制参考代码 |
| [image-processing.md](./references/image-processing.md) | `x-tos-process` 实时图片处理参数、CDN 缓存键配置 | 图片缩放/格式转换需求 |
| [framework-integration.md](./references/framework-integration.md) | FastAPI 上传/下载 API、File 模型、远程下载、迁移脚本 | Web 框架 API 开发 |
| [troubleshooting.md](./references/troubleshooting.md) | 常见错误与解决方案速查表 | 遇到错误时排查 |

> **Companion skill**: CDN Type-A 鉴权签名、回源鉴权等 CDN 专属配置见
> [volcengine-dcdn](../volcengine-dcdn/) skill（生产场景 E 需联合使用）。

---

## 1. Quick Start

### SDK 选择

TOS 兼容 S3 协议 — 任何语言的 S3 SDK 均可对接：

| 语言 | SDK | 安装 |
|------|-----|------|
| Python | `tos` | `uv add tos` / `pip install tos` |
| Go | `github.com/volcengine/ve-tos-golang-sdk` | `go get` |
| Java | `ve-tos-java-sdk` | Maven / Gradle |
| Node.js / others | AWS S3 SDK | 配置 endpoint 指向 TOS |

### 环境变量（`.env`）

```bash
# 必填
TOS_ACCESS_KEY=your-ak
TOS_SECRET_KEY=your-sk
TOS_ENDPOINT=tos-cn-guangzhou.volces.com
TOS_REGION=cn-guangzhou
TOS_BUCKET=your-bucket-name

# 可选 — 预签名
TOS_PRESIGN_EXPIRES=3600

# 可选 — CDN（生产推荐配置 CDN + Type-A 鉴权）
TOS_CDN_DOMAIN=cdn.yourdomain.com
TOS_CDN_AUTH_KEY=your-cdn-auth-key
TOS_CDN_AUTH_EXPIRES=3600

# 可选 — 环境前缀
APP_ENV=development
```

### 可用端点（Endpoints）

| 地域 | Region | Endpoint |
|------|--------|----------|
| 华北 2（北京） | `cn-beijing` | `tos-cn-beijing.volces.com` |
| 华东 2（上海） | `cn-shanghai` | `tos-cn-shanghai.volces.com` |
| 华南 1（广州） | `cn-guangzhou` | `tos-cn-guangzhou.volces.com` |
| 亚太 1（新加坡） | `ap-southeast-1` | `tos-ap-southeast-1.volces.com` |

---

## 2. Deployment Scenarios / 部署场景选型

根据安全性和性能需求选择（详见 [部署场景参考](./references/deployment-scenarios.md)）：

| 场景 | 组合 | 适用 |
|------|------|------|
| A | 公有读 | 开源素材 |
| B | 公有读 + CDN | 公开素材 + 加速 |
| C | 私有 + 预签名 | 开发环境 |
| D | 私有 + CDN 无鉴权 | 半公开内容 |
| **E** | **私有 + CDN + Type-A** | **生产推荐** |

`generate_presigned_url()` 根据 `cdn_domain` / `cdn_auth_key` 自动选择策略，**切换场景只改配置不改代码**。

---

## 3. Object Key Design / 设计规范

```
{env}/{resource_type}/{YYYY}/{MM}/{uuid32}.{ext}
```

| 部分 | 说明 | 示例 |
|------|------|------|
| `env` | 环境隔离 | `development`, `production` |
| `resource_type` | 业务分类 | `character`, `avatar`, `video` |
| `YYYY/MM` | 按月分区 | `2026/04` |
| `uuid32` | 32 位随机 hex | `a1b2c3d4e5f67890...` |
| `ext` | 文件扩展名 | `png`, `jpg`, `mp4` |

**设计决策**：环境前缀隔离（同 Bucket 多环境）、UUID 防冲突、**DB 只存 Object Key 不存完整 URL**。

---

## 4. API Quick Reference / 常用操作速查

### Python（StorageService）

```python
from your_module import storage, make_object_key

key = make_object_key("avatar", "png")                # → "production/avatar/2026/04/{uuid}.png"
storage.upload(key, image_bytes, "image/png")         # 上传
data = storage.download(key)                           # 下载
url = storage.generate_presigned_url(key)              # 访问 URL（按配置自动选 CDN/预签名）
url = storage.generate_thumbnail_url(key, width=800)   # 缩略图 URL
storage.delete(key)                                    # 删除
```

> 其他语言：使用任意 S3 兼容 SDK，配置 endpoint 指向 TOS 即可。
> CDN Type-A 签名算法见同系列 [volcengine-dcdn](../volcengine-dcdn/) skill（伪代码 + Python 参考实现）。

### Image Processing / 图片缩略图（无需代码处理）

TOS 服务端实时处理，在 URL 后追加 `x-tos-process` 参数即可（详见 [image-processing.md](./references/image-processing.md)）：

```
原图:  https://{domain}/{key}
缩略:  https://{domain}/{key}?x-tos-process=image/resize,w_800/format,webp/quality,q_80
小图:  https://{domain}/{key}?x-tos-process=image/resize,w_200/format,webp/quality,q_60
```

---

## 5. Best Practices / 最佳实践

### 设计原则

1. **DB 只存 Object Key** — 不存完整 URL，切换域名/CDN 无需迁移数据
2. **惰性初始化客户端** — 仅首次使用时创建 TOS Client
3. **环境前缀隔离** — `development/`、`staging/`、`production/` 前缀
4. **CDN 优先，预签名兜底** — 生产必配 CDN + Type-A；开发可用预签名
5. **上传后返回 file_id** — 前端按需获取最新签名 URL，不缓存
6. **语言/框架无关** — 核心概念适用于任何语言；Python 实现通过构造函数注入，不依赖框架

### Security / 安全要求

- AK/SK **绝不能**硬编码或提交到 Git
- CDN 鉴权密钥泄露 = 所有文件可公开访问
- 预签名 URL 有效期生产建议 ≤ 1 小时
- 需要访问控制时 Bucket **必须**设为私有读写
- 公有读 Bucket 上 CDN Type-A 鉴权**可被绕过**（攻击者可直连源站）
