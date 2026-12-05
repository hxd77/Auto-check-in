# Auto-check-in

GitHub Actions 计划在每天北京时间 **08:07** 运行。也可以打开仓库的 **Actions → Auto Check-In → Run workflow** 手动触发。GitHub 的定时任务可能延迟。

在 **Settings → Secrets and variables → Actions** 中添加仓库 Secrets。

| 名称 | 用途 |
| --- | --- |
| `STUDENT_NO` | 登录打卡平台的学号 |
| `PASSWORD` | 打卡平台密码 |
| `FEISHU_WEBHOOK_URL` | 接收运行结果的飞书机器人地址 |

脚本登录后先查询当天记录，已打卡即结束。平台允许直接提交时，脚本会提交并检查返回结果。遇到滑块验证时，脚本停止并提醒本人完成。请求出错或平台拒绝提交时，任务标记为失败，已配置的飞书机器人会收到失败原因和运行链接。
