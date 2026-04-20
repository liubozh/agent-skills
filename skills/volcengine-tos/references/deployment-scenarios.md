# 部署场景详解

根据业务对安全性和性能的需求，TOS 接入分为以下场景。`StorageService` 通过构造参数自动适配。

## 完整组合矩阵

| 场景 | Bucket 权限 | CDN | CDN 鉴权 | 回源鉴权 | 适用场景 | 安全性 |
|------|------------|-----|----------|---------|----------|--------|
| A. 公有读 | 公有读 | ❌ | — | — | 公开素材、对延迟不敏感 | ⭐ |
| B. 公有读 + CDN | 公有读 | ✅ | 无 | 不需要 | 公开素材、需加速 | ⭐ |
| C. 私有 + 预签名 | 私有 | ❌ | — | — | 开发环境、无 CDN 简单部署 | ⭐⭐⭐ |
| D. 私有 + CDN 无鉴权 | 私有 | ✅ | 无 | 需要（IAM） | 半公开、防盗链要求不高 | ⭐⭐ |
| E. 私有 + CDN + Type-A | 私有 | ✅ | Type-A | 需要（IAM） | **生产推荐**，用户文件 | ⭐⭐⭐⭐ |

> [!WARNING]
> **公有读 + CDN + Type-A 鉴权**在技术上可行，但**不推荐**：
> Bucket 为公有读时，攻击者可绕过 CDN 直连 `{bucket}.{endpoint}/{key}` 访问文件，
> CDN 上的 Type-A 签名形同虚设。如需防盗链，请使用**私有 Bucket**（场景 E）。

---

## 场景 A：公有读 Bucket（无 CDN）

> 最简方案。适用于不需要访问控制、对延迟不敏感的公开资源。

Bucket 设为**公有读**，文件上传后可通过 TOS 域名直接访问，无需签名。

```bash
# .env
TOS_BUCKET=my-public-bucket
# 不配置 TOS_CDN_DOMAIN
```

```python
# 公有读 Bucket 的访问 URL 直接拼接
def public_url(key: str, endpoint: str, bucket: str) -> str:
    return f"https://{bucket}.{endpoint}/{key}"

# 示例: https://my-public-bucket.tos-cn-guangzhou.volces.com/prod/banner/2026/04/abc.jpg
```

特点：
- ✅ 零配置，上传即可访问
- ⚠️ 直连 TOS 源站，无边缘加速
- ⚠️ 任何人可直接访问所有文件

> [!WARNING]
> 公有读 Bucket 中的所有文件均可被任何人直接访问，**不要存放用户隐私数据或付费内容**。
> `StorageService.generate_presigned_url()` 在此场景下仍返回预签名 URL（可用但多余）。
> 如需直接 URL，请在业务层自行拼接。

---

## 场景 B：公有读 Bucket + CDN（无鉴权）

> 公开静态资源需 CDN 加速的最简方案。Bucket 公有读，CDN 回源**无需配置回源鉴权**。

```bash
# .env
TOS_BUCKET=my-public-bucket
TOS_CDN_DOMAIN=cdn.yourdomain.com
# TOS_CDN_AUTH_KEY 留空
```

`generate_presigned_url()` 返回：
```
https://cdn.yourdomain.com/prod/banner/2026/04/abc.jpg
```

特点：
- ✅ CDN 边缘加速
- ✅ URL 短小干净
- ✅ 回源配置最简单（Bucket 公有读，无需 IAM 回源鉴权）
- ⚠️ 无防盗链，URL 永不过期
- ⚠️ TOS 直连 URL 也可访问（Bucket 公有读）

> [!NOTE]
> 与场景 D（私有 + CDN 无鉴权）代码行为完全相同，区别仅在 CDN 回源配置：
> - 场景 B：Bucket 公有读 → CDN 回源**不需要鉴权**
> - 场景 D：Bucket 私有 → CDN 回源**必须配置 IAM 鉴权**，否则回源 403

---

## 场景 C：私有 Bucket + TOS 预签名 URL（无 CDN）

> 适用于开发环境或无 CDN 的简单部署。访问通过 SDK 生成限时签名 URL。

```bash
# .env
TOS_BUCKET=my-private-bucket
TOS_PRESIGN_EXPIRES=3600
# 不配置 TOS_CDN_DOMAIN
```

`generate_presigned_url()` 返回：
```
https://my-private-bucket.tos-cn-guangzhou.volces.com/dev/avatar/abc.png?X-Tos-Algorithm=...&X-Tos-Signature=...
```

特点：
- ✅ 文件默认不可访问，需有效签名
- ✅ 无需配置 CDN，开箱即用
- ⚠️ URL 较长，包含 AK 信息
- ⚠️ 直连 TOS 源站，无边缘缓存加速

---

## 场景 D：私有 Bucket + CDN（无鉴权）

> 需要 CDN 加速但对防盗链要求不高。CDN 回源 TOS 私有桶，**必须配置 IAM 回源鉴权**。

```bash
# .env
TOS_BUCKET=my-private-bucket
TOS_CDN_DOMAIN=cdn.yourdomain.com
# TOS_CDN_AUTH_KEY 留空
```

`generate_presigned_url()` 返回：
```
https://cdn.yourdomain.com/dev/avatar/abc.png
```

特点：
- ✅ URL 短小干净
- ✅ CDN 边缘缓存加速
- ✅ 源站私有，无法绕过 CDN 直连 TOS 访问
- ⚠️ CDN URL 不过期，知道路径就能访问（路径含 UUID 不易猜测）
- ⚠️ 无法防止 URL 被转发/盗链

> [!IMPORTANT]
> CDN 回源私有桶**必须**在火山引擎 CDN 控制台配置**回源鉴权**（使用 TOS 的 AK/SK），
> 否则 CDN 无法从私有桶拉取文件，会返回 403。

---

## 场景 E：私有 Bucket + CDN + Type-A 鉴权（生产推荐）

> **生产环境首选。** 兼具 CDN 加速和访问控制，URL 带签名且有过期时间。

```bash
# .env
TOS_BUCKET=my-private-bucket
TOS_CDN_DOMAIN=cdn.yourdomain.com
TOS_CDN_AUTH_KEY=your-cdn-auth-key
TOS_CDN_AUTH_EXPIRES=3600
```

`generate_presigned_url()` 返回：
```
https://cdn.yourdomain.com/dev/avatar/abc.png?auth_key=1713264000-a1b2c3d4-0-md5hash
```

特点：
- ✅ CDN 加速 + 签名防盗链
- ✅ URL 到期自动失效
- ✅ 源站私有，不可绕过 CDN 直接访问
- ✅ 签名算法简单高效（MD5），无需 SDK

> [!NOTE]
> Type-A 签名算法、配置步骤、常见 403 排查见同系列
> [volcengine-dcdn](../../volcengine-dcdn/) skill。CDN 回源私有 TOS 桶的
> IAM 鉴权配置也在该 skill 的 `origin-config.md` 中。

---

## 自动适配逻辑

`StorageService.generate_presigned_url()` 通过配置自动选择 URL 策略：

```
cdn_domain 有值？
  ├─ Yes → cdn_auth_key 有值？
  │         ├─ Yes → 场景 E: CDN + Type-A 签名 URL
  │         └─ No  → 场景 B/D: CDN 明文 URL
  └─ No  → 场景 C: TOS SDK 预签名 URL
```

> [!TIP]
> - 场景 A（公有读无 CDN）不走 `generate_presigned_url()`，需自行拼接 TOS 直接 URL
> - 场景 B 和 D 的代码行为完全相同，差异仅在 CDN 控制台的回源配置
> - **切换场景只需修改配置，无需改代码**
