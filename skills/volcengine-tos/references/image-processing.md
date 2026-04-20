# TOS 图片实时处理

TOS 原生支持**服务端图片处理**，通过 URL 参数实时缩放/转码，**无需预先生成缩略图**。
处理结果由 CDN 边缘缓存，后续请求直接命中。

- ✅ **零存储成本** — 只存原图，缩略图按需生成
- ✅ **任意尺寸** — URL 参数动态指定，无需预定义
- ✅ **无额外依赖** — 不需要 Pillow 等图片处理库
- ✅ **无维护负担** — 不需要 backfill 脚本

## URL 格式

```
https://{domain}/{key}?x-tos-process=image/{操作1}/{操作2}/...
```

## 常用操作

| 操作 | 参数 | 示例 |
|------|------|------|
| 按宽缩放 | `resize,w_{宽}` | `resize,w_400` |
| 按高缩放 | `resize,h_{高}` | `resize,h_300` |
| 限长边等比缩放 | `resize,l_{像素}` | `resize,l_800` |
| 格式转换 | `format,{格式}` | `format,webp` |
| 质量压缩 | `quality,q_{1-100}` | `quality,q_80` |
| 组合操作 | 用 `/` 分隔 | `resize,w_400/format,webp/quality,q_80` |

## 代码实现

`generate_thumbnail_url()` 已内置于 [StorageService](./storage-service.md)，
根据 `cdn_domain` / `cdn_auth_key` 配置自动选择 CDN URL 或预签名 URL 作为基底，
并在其后追加 `x-tos-process` 参数。

## 使用示例

```python
# 800px 宽 WebP 缩略图（列表页）
thumb_url = storage.generate_thumbnail_url(key, width=800)

# 200px 小图（卡片/网格）
small_url = storage.generate_thumbnail_url(key, width=200, quality=60)

# 原图（不处理）
original_url = storage.generate_presigned_url(key)
```

## CDN 缓存键配置

> [!IMPORTANT]
> 使用图片处理 + CDN 时，**必须**在 CDN 控制台配置缓存键：
>
> 1. 进入 CDN 控制台 → 缓存配置 → 缓存键值设置
> 2. 将 `x-tos-process` 添加为**保留参数**
> 3. 鉴权参数 `auth_key` 由系统自动忽略，无需处理
>
> 不配置此项会导致不同尺寸的图片被 CDN 当作同一资源缓存，返回错误结果。

## 支持的原图格式

JPG/JPEG、PNG、BMP、GIF、WebP、TIFF。其他格式（如 SVG）不支持实时处理。
