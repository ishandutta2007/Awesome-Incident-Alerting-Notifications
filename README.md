# Awesome-Incident-Alerting-Notifications

# Top Incident Alerting & Notifications Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Multi-Channel Alert Routing, On-Call Escalation Schedules, Alert Deduplication & Grouping, Push/SMS/Voice Gateways & Cron/Heartbeat Monitoring*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Incident Alerting & Notifications**. These systems ingest threshold breaches, synthetic check failures, and missed cron heartbeats—applying deduplication, inhibition, maintenance silences, and multi-tier on-call escalation policies to deliver high-priority notifications across Slack, Microsoft Teams, Telegram, mobile push (with Do-Not-Disturb bypass), SMS, and automated voice calls.

**Examples** include Datadog Alerting and Notifications, PagerDuty, Opsgenie, Squadcast, Incident.io, Rootly, VictorOps (Splunk On-Call), Grafana OnCall, Better Stack, and Cronitor (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source alert routers & aggregators (`Prometheus Alertmanager`, `Keep`, `Alerta`, `Karma`), self-hosted on-call & paging engines (`Grafana OnCall OSS`, `GoAlert`, `OneUptime`, `Cabot`), self-hosted mobile push & multi-channel notification brokers (`ntfy`, `Gotify`, `Apprise`, `Shoutrrr`), and cron/uptime alerting monitors (`Healthchecks`, `Uptime Kuma`, `Gatus`) — ideal for SREs, DevOps engineers, NOC operators, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog Alerting and Notifications](https://datadoghq.com)**  
  Unified observability alerting engine supporting composite monitors, anomaly/forecast thresholds, dynamic `@slack`/`@pagerduty`/`@webhook` routing, and automated alert grouping.

- **[PagerDuty](https://pagerduty.com)**  
  Industry-standard on-call scheduling and incident alerting platform delivering multi-channel escalations (voice, SMS, mobile push, Slack/Teams) and dynamic event rules.

- **[Opsgenie (Atlassian / Jira Service Management)](https://atlassian.com)**  
  Alert routing and on-call management platform featuring alert deduplication, heartbeats, maintenance windows, and multi-step escalation policies.

- **[Squadcast](https://squadcast.com)**  
  Reliability automation and alerting platform offering on-call rotations, alert noise reduction, multi-channel notifications, and Slack/Teams war rooms.

- **[Incident.io](https://incident.io)**  
  Slack-native on-call and incident response platform unifying alert grouping, escalation schedules, mobile critical-alert overrides, and automated status updates.

- **[Rootly](https://rootly.com)**  
  Modern on-call alerting and incident orchestration platform featuring visual escalation workflows, multi-channel paging, and Slack/Teams automation.

- **[Splunk On-Call (formerly VictorOps)](https://splunk.com)**  
  Real-time incident alerting and on-call collaboration platform featuring intelligent alert routing rules, mobile paging, and automated context enrichment.

- **[Grafana OnCall (Grafana Cloud IRM)](https://grafana.com)**  
  Cloud-hosted on-call management and alert grouping service integrated natively with Grafana Alerting, Prometheus, Loki, and Tempo.

- **[Better Stack (Uptime & On-Call Alerting)](https://betterstack.com)**  
  Unified uptime monitoring, cron heartbeat checks, and on-call alerting service featuring unlimited voice/SMS escalations and public status pages.

- **[Cronitor](https://cronitor.io)**  
  Developer-focused monitoring and alerting service tracking scheduled cron jobs, background workers, heartbeats, and API uptime with instant Slack, PagerDuty, and SMS alerts.

## Open-Source GitHub Projects

- **[Prometheus Alertmanager (`prometheus/alertmanager`)](https://github.com)**  
  Apache-2.0 CNCF industry-standard alert router handling grouping, deduplication, inhibition (suppressing downstream alerts during root-cause outages), silencing, and webhook dispatch.

- **[Grafana OnCall OSS (`grafana/oncall`)](https://github.com)**  
  AGPL-3.0 developer-friendly on-call and alert routing engine featuring alert deduplication, multi-step escalation chains, Slack/Telegram/SMS/phone alerts, and iOS/Android apps.

- **[GoAlert (`target/goalert`)](https://github.com)**  
  Apache-2.0 open-source on-call scheduling, automated escalation, and multi-channel paging system (voice calls, SMS, Slack, webhooks) built in Go by Target.

- **[OneUptime (`oneuptime/oneuptime`)](https://github.com)**  
  Apache-2.0 all-in-one observability, synthetic alerting, on-call duty rotation, multi-channel paging, incident management, and status page platform.

- **[Keep (`keephq/keep`)](https://github.com)**  
  Apache-2.0 open-source AIOps and alert management platform deduplicating, correlating, and enriching alerts across Prometheus, Datadog, Sentry, and Grafana into YAML workflows.

- **[Alerta (`alerta/alerta`)](https://github.com)**  
  Apache-2.0 distributed monitoring alert aggregator consolidating and deduplicating events from Nagios, Zabbix, Prometheus, Sentry, and webhooks into a unified console.

- **[ntfy (`binwiederhier/ntfy`)](https://github.com)**  
  Apache-2.0 / GPL-2.0 self-hosted HTTP-based pub-sub notification server written in Go with native Android and iOS apps capable of bypassing Do-Not-Disturb for critical alerts.

- **[Gotify (`gotify/server`)](https://github.com)**  
  MIT-licensed lightweight self-hosted push notification server written in Go featuring a clean web UI, WebSocket real-time streaming, and native Android push notifications.

- **[Apprise (`caronc/apprise`)](https://github.com)**  
  BSD-2-Clause universal Python notification library and microservice gateway routing alerts simultaneously to 100+ platforms (Slack, Discord, Telegram, Teams, Twilio SMS, Email, ntfy).

- **[Shoutrrr (`nicholas-fedor/shoutrrr`)](https://github.com)**  
  MIT-licensed Go notification library and CLI unifying alert delivery across Slack, Discord, Telegram, Microsoft Teams, Gotify, Pushover, Matrix, and SMTP via URLs.

- **[Healthchecks (`healthchecks/healthchecks`)](https://github.com)**  
  BSD-3-Clause self-hosted cron job and background task monitoring service (Cronitor alternative) alerting teams via Slack, Telegram, SMS, voice, and webhooks when expected pings miss deadlines.

- **[Uptime Kuma (`louislam/uptime-kuma`)](https://github.com)**  
  MIT-licensed self-hosted monitoring and alerting tool supporting HTTP(s), TCP, Ping, DNS, Push/Heartbeat, and Docker checks with 90+ notification providers.

- **[Gatus (`TwiN/gatus`)](https://github.com)**  
  Apache-2.0 automated developer-oriented health dashboard and alerting engine written in Go evaluating HTTP, ICMP, TCP, and DNS endpoints with configurable threshold alerts.

- **[Karma (`prymitive/karma`)](https://github.com)**  
  Apache-2.0 alert dashboard and aggregation UI uniting multiple Prometheus Alertmanager clusters with smart label grouping, silence management, and noise filtering.

- **[kwatch (`abahmed/kwatch`)](https://github.com)**  
  Apache-2.0 lightweight Go Kubernetes event watcher monitoring clusters in real time for `CrashLoopBackOff`, `OOMKilled`, and pod failures with instant Slack/Teams/Telegram alerts.

- **[Robusta (`robusta-dev/robusta`)](https://github.com)**  
  MIT-licensed Kubernetes alert enrichment and automation engine intercepting Prometheus alerts to attach pod logs, Grafana graphs, and AI root-cause insights directly inside Slack alerts.

- **[Cabot (`arachnys/cabot`)](https://github.com)**  
  MIT-licensed self-hosted Python/Django infrastructure monitoring and incident alerting service supporting Twilio telephone calls, SMS, Slack, and email escalations.

### Additional Strong Open-Source Options

- **[Novu (`novuhq/novu`)](https://github.com)** for an MIT-licensed open-source notification infrastructure orchestrating multi-channel digesting, user preferences, and fallback delivery across SMS, push, email, and chat.
- **[Zabbix (`zabbix/zabbix`)](https://github.com)** for a GPL-2.0 enterprise monitoring suite featuring multi-step escalation actions, dependency-based alert suppression, and custom media scripts.
- **[elastalert2 (`jertel/elastalert2`)](https://github.com)** for an Apache-2.0 Python framework querying Elasticsearch and OpenSearch logs to trigger real-time anomaly, spike, and flatline alerts.
- **[Grafana Alerting (`grafana/grafana`)](https://github.com)** for unified multi-datasource alert rules, contact points, and notification policies across Prometheus, Loki, SQL, and CloudWatch.
- **[Alertmanager-bot / Prometheus-msteams (`prometheus-msteams/prometheus-msteams`)](https://github.com)** for lightweight Go webhook adapters formatting Alertmanager payloads into rich interactive cards for Microsoft Teams and Telegram.
