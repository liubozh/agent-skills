# FastAPI 集成与工具函数

## File 模型（SQLAlchemy 示例）

```python
from datetime import datetime
from sqlalchemy import BigInteger, DateTime, ForeignKey, Index, String, func
from sqlalchemy.orm import Mapped, mapped_column, DeclarativeBase

class Base(DeclarativeBase):
    pass

class File(Base):
    __tablename__ = "files"

    id: Mapped[int] = mapped_column(BigInteger, primary_key=True, autoincrement=True)
    original_name: Mapped[str] = mapped_column(String(255), nullable=False)
    stored_name: Mapped[str] = mapped_column(String(255), nullable=False, unique=True)
    storage_path: Mapped[str] = mapped_column(String(512), nullable=False)
    mime_type: Mapped[str] = mapped_column(String(127), nullable=False)
    size: Mapped[int] = mapped_column(BigInteger, nullable=False)
    resource_type: Mapped[str] = mapped_column(String(50), nullable=False)
    uploader_id: Mapped[int] = mapped_column(BigInteger, nullable=False)
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), nullable=False
    )

    __table_args__ = (
        Index("ix_files_resource_type", "resource_type"),
    )
```

> [!IMPORTANT]
> `storage_path` 存的是 TOS Object Key（如 `prod/character/2026/04/abc.png`），**不是完整 URL**。
> 获取访问 URL 时通过 `storage.generate_presigned_url(storage_path)` 按需生成。

---

## FastAPI 集成

```python
from fastapi import APIRouter, UploadFile, Query, HTTPException, status
from fastapi.responses import RedirectResponse

router = APIRouter(prefix="/files", tags=["files"])

ALLOWED_EXTENSIONS = {"jpg", "jpeg", "png", "webp", "mp4", "mp3", "wav"}

@router.post("/upload", status_code=status.HTTP_201_CREATED)
async def upload_file(
    file: UploadFile,
    resource_type: str = Query(...),
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    ext = file.filename.rsplit(".", 1)[-1].lower() if "." in file.filename else ""
    if ext not in ALLOWED_EXTENSIONS:
        raise HTTPException(400, f"不支持: .{ext}")

    content = await file.read()
    if len(content) == 0:
        raise HTTPException(400, "文件内容为空")

    storage_path = make_object_key(resource_type, ext)
    stored_name = storage_path.rsplit("/", 1)[-1]
    storage.upload(storage_path, content, file.content_type or "application/octet-stream")

    file_record = File(
        original_name=file.filename,
        stored_name=stored_name,
        storage_path=storage_path,
        mime_type=file.content_type,
        size=len(content),
        resource_type=resource_type,
        uploader_id=current_user.id,
    )
    db.add(file_record)
    await db.flush()
    return {"file_id": file_record.id}


@router.get("/{file_id}/download")
async def download_file(file_id: int, db: AsyncSession = Depends(get_db)):
    """302 重定向到 CDN/预签名 URL。"""
    file_record = await db.get(File, file_id)
    if not file_record:
        raise HTTPException(404, "文件不存在")

    url = storage.generate_presigned_url(file_record.storage_path)
    return RedirectResponse(url=url, status_code=302,
                            headers={"Cache-Control": "private, no-store"})


@router.get("/{file_id}/thumbnail")
async def download_thumbnail(file_id: int, db: AsyncSession = Depends(get_db)):
    """302 重定向到缩略图（TOS 实时处理）。"""
    file_record = await db.get(File, file_id)
    if not file_record:
        raise HTTPException(404, "文件不存在")

    if file_record.mime_type.startswith("image/"):
        url = storage.generate_thumbnail_url(file_record.storage_path)
    else:
        url = storage.generate_presigned_url(file_record.storage_path)
    return RedirectResponse(url=url, status_code=302,
                            headers={"Cache-Control": "private, no-store"})
```

---

## 远程文件下载并入库

AI 生成的图片通常返回 URL 或 base64 data URI，需要下载后入库：

```python
import httpx
import base64
import re

async def download_and_save_file(
    url: str,
    resource_type: str,
    uploader_id: int,
    db,  # 你的数据库 session
) -> dict:
    """下载远程文件（HTTP URL 或 data URI），上传 TOS，返回元数据。"""

    if url.startswith("data:"):
        match = re.match(r"data:([^;]+);base64,(.+)", url, re.DOTALL)
        if not match:
            raise ValueError("Invalid data-URI")
        content_type = match.group(1)
        content = base64.b64decode(match.group(2))
    else:
        async with httpx.AsyncClient(timeout=60.0, follow_redirects=True) as client:
            resp = await client.get(url)
            resp.raise_for_status()
        content_type = (resp.headers.get("content-type") or "").split(";")[0].strip()
        content = resp.content

    MIME_TO_EXT = {
        "image/jpeg": "jpg", "image/png": "png", "image/webp": "webp",
        "video/mp4": "mp4", "audio/mpeg": "mp3",
    }
    ext = MIME_TO_EXT.get(content_type, "bin")

    storage_path = make_object_key(resource_type, ext)
    stored_name = storage_path.rsplit("/", 1)[-1]

    storage.upload(storage_path, content, content_type or "application/octet-stream")

    return {
        "stored_name": stored_name,
        "storage_path": storage_path,
        "mime_type": content_type,
        "size": len(content),
    }
```

---

## 本地文件迁移到 TOS

```python
"""迁移脚本：将本地文件上传到 TOS 并更新 DB。

用法:
    python migrate_to_tos.py          # 预览（dry-run）
    python migrate_to_tos.py --apply   # 执行迁移
"""

import asyncio
import mimetypes
import sys
from pathlib import Path


async def migrate(
    upload_dir: str,
    files: list,  # DB 中的文件记录列表
    storage: "StorageService",
    update_db_fn,  # 更新 DB 的回调函数
    env: str = "production",
    dry_run: bool = True,
):
    upload_path = Path(upload_dir)
    print(f"Found {len(files)} files | Mode: {'DRY RUN' if dry_run else 'APPLY'}")

    for f in files:
        local_path = upload_path / f.storage_path

        # 已迁移？跳过
        if f.storage_path.startswith(f"{env}/"):
            continue

        if not local_path.exists():
            print(f"  MISSING: id={f.id} path={f.storage_path}")
            continue

        ext = f.stored_name.rsplit(".", 1)[-1] if "." in f.stored_name else "bin"
        new_key = make_object_key(f.resource_type, ext, env=env)

        if dry_run:
            print(f"  WILL MIGRATE: {f.storage_path} -> {new_key}")
        else:
            data = local_path.read_bytes()
            content_type = (
                f.mime_type
                or mimetypes.guess_type(f.stored_name)[0]
                or "application/octet-stream"
            )
            storage.upload(new_key, data, content_type)
            await update_db_fn(f.id, new_key)
            print(f"  OK: {f.storage_path} -> {new_key}")


if __name__ == "__main__":
    # 根据你的框架自行实现 DB 查询和更新逻辑
    dry_run = "--apply" not in sys.argv
    # asyncio.run(migrate(...))
```
