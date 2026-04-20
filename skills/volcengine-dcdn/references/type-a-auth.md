# Type-A 鉴权详解

火山引擎 CDN 最常用的鉴权方式。签名参数通过 URL query 传递，算法基于 MD5，**无需 SDK**，任何语言均可实现。

## 适用场景

- URL 限时访问（`timestamp` 到期后 CDN 返回 403）
- 防盗链：签名与 URI 绑定，转发到第三方站点仍然有效但过期失效
- CDN 边缘节点本地校验，**不回源**判定权限

## 签名算法

```
URL 格式: https://{domain}/{path}?auth_key={timestamp}-{rand}-{uid}-{md5}

签名计算:
  sign_str = "/{path}-{timestamp}-{rand}-{uid}-{auth_key}"
  md5      = MD5(sign_str)   // 小写 hex

参数:
  timestamp = URL 过期的 Unix 秒时间戳（即 int(time.time()) + expires）
              CDN 节点在请求到达时校验 当前时间 < timestamp，否则返回 403
  rand      = 16 位随机 hex，防重放
  uid       = "0"（不校验用户标识）
  auth_key  = CDN 控制台设置的主鉴权密钥
```

## 伪代码实现（语言无关）

```
function sign_cdn_url(key, domain, auth_key, expires = 3600):
    uri       = "/" + key
    timestamp = current_unix_seconds() + expires    // URL 过期时间戳
    rand      = random_hex(16)                       // 16 字符随机 hex
    uid       = "0"

    sign_str  = uri + "-" + timestamp + "-" + rand + "-" + uid + "-" + auth_key
    md5hash   = MD5(sign_str)                        // 小写 hex

    return "https://" + domain + "/" + key + "?auth_key=" + timestamp + "-" + rand + "-" + uid + "-" + md5hash
```

## Python 参考实现

```python
import hashlib
import time
import uuid

def sign_cdn_url(
    key: str,
    domain: str,
    auth_key: str,
    expires: int = 3600,
) -> str:
    """生成带 Type-A 签名的 CDN URL。与具体 OSS / 源站无关。"""
    uri = f"/{key}"
    ts = int(time.time()) + expires
    rand = uuid.uuid4().hex[:16]
    uid = "0"

    sign_str = f"{uri}-{ts}-{rand}-{uid}-{auth_key}"
    md5hash = hashlib.md5(sign_str.encode()).hexdigest()

    return f"https://{domain}/{key}?auth_key={ts}-{rand}-{uid}-{md5hash}"
```

## 配置步骤

1. **火山引擎 CDN 控制台** → 选择加速域名 → 鉴权配置
2. **启用鉴权** → 选择 **Type-A**
3. **设置主密钥** → 随机高熵字符串（≥ 16 字符），记录到应用配置 `CDN_AUTH_KEY`
4. **（可选）备用密钥** → 密钥轮换期间配置备用，避免切换中途断服
5. **应用端注入密钥** → 通过环境变量或密钥管理服务，**禁止硬编码 / 提交到 Git**

## 常见错误

| 症状 | 可能原因 | 排查 |
|------|---------|------|
| 403 — 签名无效 | `sign_str` 拼接顺序错 | 确认顺序为 `uri-ts-rand-uid-authkey`，`uri` 以 `/` 开头 |
| 403 — timestamp 过期 | 服务器时钟漂移 | 服务器与 NTP 同步；与 CDN 节点偏差应 < 几秒 |
| 403 — key 不匹配 | 用到了旧密钥 | 确认用的是**当前生效**的主密钥或备用密钥 |
| 签名 URL 被盗转后仍可用 | `expires` 过长 | 生产建议 ≤ 1 小时；极敏感场景可降到数分钟 |
| 不同用户共享链接后互访 | Type-A 不绑定用户 | 如需用户级隔离，改用 Type-A + IP 绑定 或应用层 token |
