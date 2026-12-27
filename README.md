# chl-ly 小屋外部探活（uptime-watch）

这是「数据踏实」运维方案的**公开探活仓库**：每 10 分钟（每小时的 :03 / :13 / … / :53，避开整点高峰）由 GitHub Actions 从外部探测一次 https://chl-ly.xyz ，在站点异常时自动开 Issue 并 @ 维护者，恢复后自动评论并关闭。

> 本仓库**只有**监控工作流、说明和一份心跳文件。**不含**小屋的任何业务数据、照片、数据库、源码、服务器地址、备份密钥或健康检查密钥的值。请勿向本仓库提交任何敏感信息。

## 它检查什么

| 检查 | 方式 | 告警阈值 |
| --- | --- | --- |
| 站点可达 | `GET https://chl-ly.xyz/api/meta`（10s 超时） | curl 失败或 HTTP ≠ 200 |
| 健康接口 | `GET https://chl-ly.xyz/api/health`，请求头 `x-health-key` 取自仓库 secret `HEALTH_KEY` | curl 失败、HTTP ≠ 200、JSON 解析失败、或 `ok != true`（附带服务端 `alerts` 摘要） |
| HTTPS 证书 | `openssl s_client` 直连取 `notAfter`，并与健康接口的 `cert.daysLeft` 取更保守者 | 剩余 < 14 天或无法读取 |
| 手工模拟 | 仅 `workflow_dispatch` 时 `force_fail=true` | 追加一条「手工模拟告警（force_fail）」 |

健康接口返回的摘要里包含：服务是否运行、HTTPS 是否正常、证书剩余天数、磁盘使用率、备份本地/异地是否成功与时效、恢复演练是否成功与时效、监控状态是否陈旧。工作流只把这些状态写进 Issue 正文（不含服务器路径、密钥或业务数据）。

## 告警与恢复

- **新增告警**：仓库没有 open 的 `alert` label Issue 时，创建一条 `⚠️ 小屋告警：…`，正文列出告警项、探测时间与公开安全的健康摘要，并 @xiao-chen180（GitHub 会发邮件通知）。
- **持续告警**：已有 open Issue 时，只有**告警内容集合变化**或距上次更新**超过 6 小时**才追加评论，避免每 10 分钟刷屏。
- **恢复**：无告警且存在 open 的 `alert` Issue 时，评论「✅ 已恢复」并关闭。
- **可选 Webhook**：仓库 secret `ALERT_WEBHOOK` 非空时，告警/恢复各推送一次；按 URL 自动适配企业微信、钉钉、飞书、Server酱、Bark 或通用 `{"text": ...}`。未配置则仅靠 Issue 通知（不影响主链路）。
- **心跳**：`status/heartbeat.json` 记录最近一次探测时间与结论。超过 20 小时或 `ok` 状态变化时自动提交，一方面保持仓库活跃（避免 GitHub 对 60 天无活动仓库自动停用 schedule），另一方面方便人一眼看到最近探测时间。

所需仓库 secrets（**只在这里配置，值不进仓库**）：

| Secret | 必填 | 说明 |
| --- | --- | --- |
| `HEALTH_KEY` | 是 | 与服务器 `/opt/chlly/health.key` 相同的健康检查密钥 |
| `ALERT_WEBHOOK` | 否 | 可选告警 Webhook 完整 URL |

工作流使用内置 `GITHUB_TOKEN`（`permissions: contents: write, issues: write`）提交心跳、创建/关闭 Issue，无需额外 PAT。

## 手动触发与自测

```bash
# 正常探测（应无告警、不新建 Issue；心跳按需更新）
gh workflow run watch.yml --repo xiao-chen180/uptime-watch

# 模拟告警：应新建/追加 Issue 并 @xiao-chen180，可选 webhook 推送
gh workflow run watch.yml --repo xiao-chen180/uptime-watch -f force_fail=true

# 再正常跑一次：应评论「已恢复」并关闭 open 的告警 Issue
gh workflow run watch.yml --repo xiao-chen180/uptime-watch
gh run list --repo xiao-chen180/uptime-watch --limit 5
```

## 已知限制

- GitHub `schedule` 在高峰期可能延迟 5–20 分钟启动（官方说明；极端情况可能跳过某次），所以这是「分钟级到十几分钟级」的外部探活，不是秒级。
- Actions 的 `cron` 只在默认分支上生效；本仓库默认分支为 `main`。
- 私有仓库的 Actions 每月有免费额度；本仓库保持**公开**，Actions 免费且不限分钟数（代价是工作流与 Issue 公开可见，因此内容保持克制）。
- 本仓库只做外部探活；服务器侧每 10 分钟还会跑 `monitor.sh` 写 `/opt/chlly/status.json` 并在配置了 webhook 时直接推送。两层告警互为兜底。
