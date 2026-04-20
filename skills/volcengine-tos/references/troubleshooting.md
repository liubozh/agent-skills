# 故障排查

| 症状 | 原因 | 解决 |
|------|------|------|
| `TosClientError: InvalidAccessKeyId` | AK 无效或未配置 | 检查 `TOS_ACCESS_KEY` 环境变量 |
| `TosServerError 403 AccessDenied` | AK 权限不足或 Bucket 策略限制 | IAM 控制台检查权限 |
| `TosServerError 404 NoSuchKey` | 文件不存在或 key 错误 | 检查 `storage_path` 是否含环境前缀 |
| CDN URL 返回 403 | 鉴权密钥不匹配或时间偏差 | 检查 `TOS_CDN_AUTH_KEY` 和服务器时间 |
| CDN 回源 403 | 私有桶未配置 IAM 回源鉴权 | CDN 控制台添加 TOS AK/SK 回源鉴权 |
| 公有桶 CDN 回源 403 | Bucket 权限未设为公有读 | TOS 控制台检查 Bucket ACL |
| 图片加载缓慢 | 未配置 CDN，直连 TOS | 配置 CDN 域名 |
| 缩略图显示尺寸错误 | CDN 未保留 `x-tos-process` 参数 | CDN 缓存键设置中添加为保留参数 |
| `KeyError: 'TOS_ACCESS_KEY'` | `from_env()` 缺少必需环境变量 | 配置 `.env` 文件或导出环境变量 |
