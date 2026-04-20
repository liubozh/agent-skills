---
name: volcengine-dcdn
description: >-
  Volcengine DCDN/CDN (火山引擎全站加速) integration — Type-A/B/C URL authentication
  signatures, origin configuration, and anti-hotlinking. Language-neutral
  (MD5-based algorithm). USE WHEN: configuring Volcengine CDN/DCDN, implementing
  Type-A auth signatures for time-limited signed URLs, setting up origin
  authentication for private OSS buckets (e.g. TOS), configuring cache keys, or
  protecting content with anti-hotlinking. Trigger words: DCDN, CDN, volcengine,
  火山引擎, 全站加速, CDN鉴权, Type-A, Type-A auth, auth_key, 鉴权签名, 防盗链,
  signed URL, origin auth, 回源鉴权, 回源配置, edge cache, cache key, CNAME.
  Companion: volcengine-tos (object storage for TOS + CDN production deployments).
license: MIT
compatibility: >-
  Language-neutral signing algorithm (MD5). Python reference implementation
  included. Any language with MD5 and hex-encoding support can implement the
  Type-A signing logic.
metadata:
  author: liubozh
  version: "0.1.0"
---

# Volcengine DCDN / CDN — 鉴权与回源接入

> 火山引擎全站加速（DCDN）/ 内容分发（CDN）服务。
> 本指南聚焦 **URL 鉴权签名**和**回源配置**，算法基于 MD5，**语言无关**。

## 参考资料（按需加载）

| 文档 | 内容 | 加载时机 |
|------|------|----------|
| [type-a-auth.md](./references/type-a-auth.md) | Type-A 签名算法（伪代码 + Python 实现）、配置步骤、常见 403 排查 | 实现 Type-A 鉴权 URL |
| [origin-config.md](./references/origin-config.md) | 回源鉴权、TOS 私有桶回源、任意 HTTPS 源站、Range 回源、缓存键 | 配置 CDN 回源 |

> **Companion skill**: TOS 对象存储集成（`StorageService` 自动切换 CDN/预签名 URL）见
> [volcengine-tos](../volcengine-tos/) skill。

---

## 1. When to Use Auth / 何时需要鉴权

CDN URL 默认公开可访问 — 任何拿到 URL 的人都能下载文件。需要**防盗链**或**限时访问**时启用鉴权：

| 场景 | 建议 |
|------|------|
| 完全公开（静态资源、公开图片） | 无需鉴权 |
| 付费内容 / 用户隐私文件 | **Type-A 鉴权**（推荐） |
| 回源到私有 OSS（如 TOS 私有桶） | **回源鉴权 + Type-A**（生产推荐） |

## 2. Auth Algorithm Comparison / 鉴权算法对比

火山引擎 CDN 支持三种鉴权方式：

| 方式 | 算法 | URL 形式 | 特点 |
|------|------|----------|------|
| **Type-A** | `MD5(/uri-ts-rand-uid-authkey)` | `?auth_key=ts-rand-uid-md5` | **推荐** — URL 易读，调试方便 |
| Type-B | `MD5(ts + authkey + uri)` | 请求头 / 路径前缀 | 较少使用 |
| Type-C | Type-A 变种 + URL base64 | 路径内嵌 | 较少使用 |

推荐 **Type-A** — 算法简单、兼容性最好、参数可见便于排错。详见 [type-a-auth.md](./references/type-a-auth.md)。

## 3. Quick Start / 快速开始

### 控制台配置

1. **创建加速域名** → 选择业务类型（下载/视频/网页）→ 配置回源（见 [origin-config.md](./references/origin-config.md)）
2. **开启鉴权** → 鉴权配置 → 选择 Type-A → 设置主密钥（**禁止硬编码，从配置注入**）
3. **绑定 CNAME** → 将业务域名 CNAME 到 CDN 分配的加速域名

### 环境变量（推荐）

```bash
CDN_DOMAIN=cdn.yourdomain.com      # 加速域名
CDN_AUTH_KEY=your-auth-key         # Type-A 主密钥（CDN 控制台获取）
CDN_AUTH_EXPIRES=3600              # 签名有效期（秒），生产建议 ≤ 3600
```

## 4. Type-A Signature Quick Reference / 签名速查

```
URL:   https://{domain}/{key}?auth_key={ts}-{rand}-{uid}-{md5}

计算:
  sign_str = "/{key}-{ts}-{rand}-{uid}-{auth_key}"
  md5      = MD5(sign_str)   // 小写 hex

参数:
  ts       = URL 过期的 Unix 秒时间戳（int(time.time()) + expires）
  rand     = 16 位随机 hex，防重放
  uid      = "0"（不校验用户标识）
  auth_key = CDN 控制台主密钥
```

完整伪代码 + Python 参考实现见 [type-a-auth.md](./references/type-a-auth.md)。

## 5. Troubleshooting / 常见错误速查

| 症状 | 原因 | 解决 |
|------|------|------|
| CDN URL 返回 403 | 鉴权失败：密钥不匹配/时钟偏差/签名过期 | 核对 `CDN_AUTH_KEY`；服务器 NTP 同步；检查 `ts` 是否过期 |
| 回源 403 | 私有源站未配回源鉴权 | 见 [origin-config.md](./references/origin-config.md) |
| 文件缓存为旧内容 | 缓存键未包含关键参数 | 控制台将业务参数（如 `x-tos-process`）加入保留参数 |
| URL 被转发后仍可访问 | 未设置 `expires` 或有效期过长 | Type-A 防盗链依赖过期时间，生产建议 ≤ 1 小时 |

## 6. TOS Integration / 与 TOS 对象存储集成

私有 TOS 桶 + CDN + Type-A 是**生产推荐**组合：源站私有、边缘加速、URL 限时防盗链。

TOS 侧集成（`StorageService.generate_presigned_url()` 自动切换 CDN/预签名）见
companion skill [volcengine-tos](../volcengine-tos/)。
