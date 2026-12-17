# mingli-uptime-monitor

External uptime monitor for **https://minglilaoshi.cn** using GitHub Actions scheduled probes (GitHub-hosted runner, independent of the Alibaba Cloud ECS).

- Every 10 minutes: probes the homepage and `/api/health` with 3 attempts (10s apart).
- On 3 consecutive failures: opens a GitHub Issue labelled `site-down`, assigned to `StarRay6` (GitHub sends an email notification).
- On recovery: comments with the successful probe result and closes the issue.
- Monthly `keepalive.yml` writes `.keepalive` so GitHub does not disable the scheduled workflow after 60 days of repository inactivity.

No secrets or site content are stored in this repository. Probe results contain only public HTTP status, timing and the public health JSON.

Notes:
- GitHub scheduled workflows are best-effort and can be delayed by several minutes under load; use together with the ECS-local watchdog (`ops.watchdog`, every 2 minutes) for fast detection.
- If GitHub email notifications are muted for this account/repository, check the Issues tab manually or unmute notifications.
