# fuzhi-keepalive

给 `https://fuzhisub.eu.cc` 做定时健康检查，顺便把后端容器“吵醒”，避免冷启动时用户看到 500。

## 它在做什么

```
GitHub Actions (每 5 分钟) ──GET /health──> fuzhisub.eu.cc
                                              │
                                        Vercel 边缘（持证书）
                                              │
                                     腾讯云 CLB → 沙箱容器
```

- 每次 job 内部连续探测 6 次、间隔 40 秒（约 4 分钟），用来填补 GitHub cron 的延迟
- 任意一次返回 200 即视为正常
- 6 次全部失败才让 job 失败，GitHub 会发邮件告警

## 它能解决什么

- 沙箱闲置休眠：请求进入即算活动，基本压得住

## 它不能解决什么

- 平台主动回收工作空间（错误码 12809）：请求根本打不进去
- 容器崩溃、数据卷损坏：需要手动 `docker compose up -d`
- 让服务真正 7×24：唯一办法是搬到有公网 IP 的机器

## 手动触发一次

Actions → keepalive → Run workflow
