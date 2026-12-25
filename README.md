![Awesome Incident Alerting & Notifications](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚨 Awesome-Incident-Alerting-Notifications

## 🔔 Top Incident Alerting & Notifications Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Multi-Channel Alert Routing, On-Call Escalation Schedules, Alert Deduplication & Grouping, Push/SMS/Voice Gateways & Cron/Heartbeat Monitoring*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Incident Alerting & Notifications**. These systems ingest threshold breaches, synthetic check failures, and missed cron heartbeats—applying deduplication, inhibition, maintenance silences, and multi-tier on-call escalation policies to deliver high-priority notifications across Slack, Microsoft Teams, Telegram, mobile push (with Do-Not-Disturb bypass), SMS, and automated voice calls.

**Examples** include Datadog Alerting and Notifications, PagerDuty, Opsgenie, Squadcast, Incident.io, Rootly, VictorOps (Splunk On-Call), Grafana OnCall, Better Stack, and Cronitor (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source alert routers & aggregators (`Prometheus Alertmanager`, `Keep`, `Alerta`, `Karma`), self-hosted on-call & paging engines (`Grafana OnCall OSS`, `GoAlert`, `OneUptime`, `Cabot`), self-hosted mobile push & multi-channel notification brokers (`ntfy`, `Gotify`, `Apprise`, `Shoutrrr`), and cron/uptime alerting monitors (`Healthchecks`, `Uptime Kuma`, `Gatus`) — ideal for SREs, DevOps engineers, NOC operators, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)

## 📊 Sector Overview & Market Dynamics

The core **incident management and alerting software market** is estimated at roughly **$2.5 billion–$2.6 billion** in 2025–2026 (with broader enterprise crisis and mass-notification platforms exceeding $137B+). The sector is **moderately fragmented**: while large ITSM and observability suites (such as Atlassian, Datadog, and Cisco/Splunk) command significant enterprise share, the pure-play on-call and Slack-native incident response segment remains highly competitive with agile specialists like PagerDuty, incident.io, and Rootly.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog Alerting and Notifications](https://datadoghq.com)** | Unified observability alerting engine supporting composite monitors, anomaly/forecast thresholds, dynamic `@slack`/`@pagerduty`/`@webhook` routing, and automated alert grouping. | $15/host/mo (Infrastructure Pro, annual) | Free forever: up to 5 hosts, 1-day metric retention, core dashboards & 1,000+ integrations (excludes APM/Logs/SIEM) | ~$70B+ market cap; ~$3.43B–$4.2B annual revenue |
| **[Opsgenie (Atlassian / Jira Service Management)](https://atlassian.com)** | Alert routing and on-call management platform featuring alert deduplication, heartbeats, maintenance windows, and multi-step escalation policies. | ~$21.50/agent/mo (JSM Standard, monthly); legacy Opsgenie ~$9.45/user/mo | Free forever (JSM): up to 3 agents, 2 GB storage, 3,000 automation steps; legacy Opsgenie Free: up to 5 users | ~$32B market cap; ~$4.8B–$6.5B+ annual revenue (Atlassian) |
| **[Splunk On-Call (formerly VictorOps)](https://splunk.com)** | Real-time incident alerting and on-call collaboration platform featuring intelligent alert routing rules, mobile paging, and automated context enrichment. | $5/user/mo (billed annually, up to 10 seats) | 14-day free trial (full alerting, incident response, and on-call scheduling; no permanent free tier) | $28B acquisition by Cisco; ~$4.22B standalone annual revenue (Splunk) |
| **[Grafana OnCall (Grafana Cloud IRM)](https://grafana.com)** | Cloud-hosted on-call management and alert grouping service integrated natively with Grafana Alerting, Prometheus, Loki, and Tempo. | $20/active IRM user/mo (Pro) | Free forever: up to 3 active IRM users/mo, on-call schedules, escalation chains, and Slack/Telegram/Webhook integrations | ~$8B–$9B valuation; ~$600M+ ARR (Grafana Labs) |
| **[PagerDuty](https://pagerduty.com)** | Industry-standard on-call scheduling and incident alerting platform delivering multi-channel escalations (voice, SMS, mobile push, Slack/Teams) and dynamic event rules. | $21/user/mo (Professional, billed annually) | Free forever: up to 5 users, 1 on-call schedule, 1 escalation policy, 100 SMS/phone notifications/mo | ~$1.25B–$1.32B market cap; ~$493M annual revenue |
| **[Incident.io](https://incident.io)** | Slack-native on-call and incident response platform unifying alert grouping, escalation schedules, mobile critical-alert overrides, and automated status updates. | $15/user/mo (Team, billed annually; +$10–$20/user/mo for On-Call) | Free forever (Basic): 2 core integrations, 1 on-call schedule, 1 workflow, 1 public status page | ~$400M valuation; ~$10M–$27M est. ARR |
| **[Rootly](https://rootly.com)** | Modern on-call alerting and incident orchestration platform featuring visual escalation workflows, multi-channel paging, and Slack/Teams automation. | $20/user/mo (Incident Response Essentials or On-Call Essentials) | 14-day free trial (extendable on request; no permanent free tier, though pay-what-you-can from $1 for teams <25 employees) | ~$51M–$188M est. valuation; ~$10M–$27M est. ARR |
| **[Better Stack (Uptime & On-Call Alerting)](https://betterstack.com)** | Unified uptime monitoring, cron heartbeat checks, and on-call alerting service featuring unlimited voice/SMS escalations and public status pages. | $29/responder/mo (billed annually; $34/mo monthly) | Free forever: up to 10 monitors/heartbeats (3-min checks), 1 status page, email/Slack alerts, ~1 GB logs/mo | ~$74M–$93M est. valuation ($28.6M+ raised); ~$3.4M–$3.8M est. ARR |
| **[Squadcast](https://squadcast.com)** | Reliability automation and alerting platform offering on-call rotations, alert noise reduction, multi-channel notifications, and Slack/Teams war rooms. | $12/user/mo (starting tier, annual billing) | Free trial available (gated by user seats, data retention, and SMS/voice notification caps) | ~$7M–$11M est. ARR prior to SolarWinds acquisition (~$9.3M–$10M raised) |
| **[Cronitor](https://cronitor.io)** | Developer-focused monitoring and alerting service tracking scheduled cron jobs, background workers, heartbeats, and API uptime with instant Slack, PagerDuty, and SMS alerts. | $2/monitor/mo + $5/additional user/mo (Business) | Free forever (Hacker): up to 5 monitors, 1 dashboard user, 5-min check frequency, 1 status page, email/Slack alerts | ~$417K–$833K est. valuation; ~$278K–$290K est. ARR |



## 🛠️ Open-Source GitHub Projects

- **[Uptime Kuma (`louislam/uptime-kuma`)](https://github.com/louislam/uptime-kuma)** [![GitHub_Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers)  
  MIT-licensed self-hosted monitoring and alerting tool supporting HTTP(s), TCP, Ping, DNS, Push/Heartbeat, and Docker checks with 90+ notification providers.

- **[Grafana Alerting (`grafana/grafana`)](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  AGPL-3.0 unified multi-datasource alert rules, contact points, and notification policies across Prometheus, Loki, SQL, and CloudWatch.

- **[Novu (`novuhq/novu`)](https://github.com/novuhq/novu)** [![GitHub_Stars](https://img.shields.io/github/stars/novuhq/novu?style=social&color=white)](https://github.com/novuhq/novu/stargazers)  
  MIT-licensed open-source notification infrastructure orchestrating multi-channel digesting, user preferences, and fallback delivery across SMS, push, email, and chat.

- **[ntfy (`binwiederhier/ntfy`)](https://github.com/binwiederhier/ntfy)** [![GitHub_Stars](https://img.shields.io/github/stars/binwiederhier/ntfy?style=social&color=white)](https://github.com/binwiederhier/ntfy/stargazers)  
  Apache-2.0 / GPL-2.0 self-hosted HTTP-based pub-sub notification server written in Go with native Android and iOS apps capable of bypassing Do-Not-Disturb for critical alerts.

- **[Apprise (`caronc/apprise`)](https://github.com/caronc/apprise)** [![GitHub_Stars](https://img.shields.io/github/stars/caronc/apprise?style=social&color=white)](https://github.com/caronc/apprise/stargazers)  
  BSD-2-Clause universal Python notification library and microservice gateway routing alerts simultaneously to 100+ platforms (Slack, Discord, Telegram, Teams, Twilio SMS, Email, ntfy).

- **[Gotify (`gotify/server`)](https://github.com/gotify/server)** [![GitHub_Stars](https://img.shields.io/github/stars/gotify/server?style=social&color=white)](https://github.com/gotify/server/stargazers)  
  MIT-licensed lightweight self-hosted push notification server written in Go featuring a clean web UI, WebSocket real-time streaming, and native Android push notifications.

- **[Gatus (`TwiN/gatus`)](https://github.com/TwiN/gatus)** [![GitHub_Stars](https://img.shields.io/github/stars/TwiN/gatus?style=social&color=white)](https://github.com/TwiN/gatus/stargazers)  
  Apache-2.0 automated developer-oriented health dashboard and alerting engine written in Go evaluating HTTP, ICMP, TCP, and DNS endpoints with configurable threshold alerts.

- **[Keep (`keephq/keep`)](https://github.com/keephq/keep)** [![GitHub_Stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers)  
  Apache-2.0 open-source AIOps and alert management platform deduplicating, correlating, and enriching alerts across Prometheus, Datadog, Sentry, and Grafana into YAML workflows.

- **[Healthchecks (`healthchecks/healthchecks`)](https://github.com/healthchecks/healthchecks)** [![GitHub_Stars](https://img.shields.io/github/stars/healthchecks/healthchecks?style=social&color=white)](https://github.com/healthchecks/healthchecks/stargazers)  
  BSD-3-Clause self-hosted cron job and background task monitoring service (Cronitor alternative) alerting teams via Slack, Telegram, SMS, voice, and webhooks when expected pings miss deadlines.

- **[Prometheus Alertmanager (`prometheus/alertmanager`)](https://github.com/prometheus/alertmanager)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/alertmanager?style=social&color=white)](https://github.com/prometheus/alertmanager/stargazers)  
  Apache-2.0 CNCF industry-standard alert router handling grouping, deduplication, inhibition (suppressing downstream alerts during root-cause outages), silencing, and webhook dispatch.

- **[OneUptime (`oneuptime/oneuptime`)](https://github.com/oneuptime/oneuptime)** [![GitHub_Stars](https://img.shields.io/github/stars/oneuptime/oneuptime?style=social&color=white)](https://github.com/oneuptime/oneuptime/stargazers)  
  Apache-2.0 all-in-one observability, synthetic alerting, on-call duty rotation, multi-channel paging, incident management, and status page platform.

- **[Zabbix (`zabbix/zabbix`)](https://github.com/zabbix/zabbix)** [![GitHub_Stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers)  
  GPL-2.0 enterprise monitoring suite featuring multi-step escalation actions, dependency-based alert suppression, and custom media scripts.

- **[Cabot (`arachnys/cabot`)](https://github.com/arachnys/cabot)** [![GitHub_Stars](https://img.shields.io/github/stars/arachnys/cabot?style=social&color=white)](https://github.com/arachnys/cabot/stargazers)  
  MIT-licensed self-hosted Python/Django infrastructure monitoring and incident alerting service supporting Twilio telephone calls, SMS, Slack, and email escalations.

- **[Grafana OnCall OSS (`grafana/oncall`)](https://github.com/grafana/oncall)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/oncall?style=social&color=white)](https://github.com/grafana/oncall/stargazers)  
  AGPL-3.0 developer-friendly on-call and alert routing engine featuring alert deduplication, multi-step escalation chains, Slack/Telegram/SMS/phone alerts, and iOS/Android apps.

- **[Robusta (`robusta-dev/robusta`)](https://github.com/robusta-dev/robusta)** [![GitHub_Stars](https://img.shields.io/github/stars/robusta-dev/robusta?style=social&color=white)](https://github.com/robusta-dev/robusta/stargazers)  
  MIT-licensed Kubernetes alert enrichment and automation engine intercepting Prometheus alerts to attach pod logs, Grafana graphs, and AI root-cause insights directly inside Slack alerts.

- **[GoAlert (`target/goalert`)](https://github.com/target/goalert)** [![GitHub_Stars](https://img.shields.io/github/stars/target/goalert?style=social&color=white)](https://github.com/target/goalert/stargazers)  
  Apache-2.0 open-source on-call scheduling, automated escalation, and multi-channel paging system (voice calls, SMS, Slack, webhooks) built in Go by Target.

- **[Karma (`prymitive/karma`)](https://github.com/prymitive/karma)** [![GitHub_Stars](https://img.shields.io/github/stars/prymitive/karma?style=social&color=white)](https://github.com/prymitive/karma/stargazers)  
  Apache-2.0 alert dashboard and aggregation UI uniting multiple Prometheus Alertmanager clusters with smart label grouping, silence management, and noise filtering.

- **[Alerta (`alerta/alerta`)](https://github.com/alerta/alerta)** [![GitHub_Stars](https://img.shields.io/github/stars/alerta/alerta?style=social&color=white)](https://github.com/alerta/alerta/stargazers)  
  Apache-2.0 distributed monitoring alert aggregator consolidating and deduplicating events from Nagios, Zabbix, Prometheus, Sentry, and webhooks into a unified console.

- **[elastalert2 (`jertel/elastalert2`)](https://github.com/jertel/elastalert2)** [![GitHub_Stars](https://img.shields.io/github/stars/jertel/elastalert2?style=social&color=white)](https://github.com/jertel/elastalert2/stargazers)  
  Apache-2.0 Python framework querying Elasticsearch and OpenSearch logs to trigger real-time anomaly, spike, and flatline alerts.

- **[kwatch (`abahmed/kwatch`)](https://github.com/abahmed/kwatch)** [![GitHub_Stars](https://img.shields.io/github/stars/abahmed/kwatch?style=social&color=white)](https://github.com/abahmed/kwatch/stargazers)  
  Apache-2.0 lightweight Go Kubernetes event watcher monitoring clusters in real time for `CrashLoopBackOff`, `OOMKilled`, and pod failures with instant Slack/Teams/Telegram alerts.

- **[Prometheus-msteams (`prometheus-msteams/prometheus-msteams`)](https://github.com/prometheus-msteams/prometheus-msteams)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus-msteams/prometheus-msteams?style=social&color=white)](https://github.com/prometheus-msteams/prometheus-msteams/stargazers)  
  Apache-2.0 lightweight Go webhook adapter formatting Alertmanager payloads into rich interactive cards for Microsoft Teams.

- **[Shoutrrr (`nicholas-fedor/shoutrrr`)](https://github.com/nicholas-fedor/shoutrrr)** [![GitHub_Stars](https://img.shields.io/github/stars/nicholas-fedor/shoutrrr?style=social&color=white)](https://github.com/nicholas-fedor/shoutrrr/stargazers)  
  MIT-licensed Go notification library and CLI unifying alert delivery across Slack, Discord, Telegram, Microsoft Teams, Gotify, Pushover, Matrix, and SMTP via URLs.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Incident-Alerting-Notifications&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Incident-Alerting-Notifications&type=date&legend=top-left)

## 💖 Support

Thank you for visiting and exploring this curated list! If you found this repository helpful, please consider giving it a **⭐ Star**, **🍴 Forking** it, or **📢 Sharing** it with your team and community.

☕ If you'd like to support the ongoing maintenance of this project, you can [buy me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007).
