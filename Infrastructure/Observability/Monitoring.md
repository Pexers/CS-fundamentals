<h1 align='center'>Monitoring</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Monitoring is the practice of continuously collecting and analyzing [telemetry](./Telemetry.md), mostly metrics, to track the health and performance of systems and to notify the right people when something goes wrong.

## Monitoring Vs Observability

The two terms are often used interchangeably, but they are not the same:

- **Monitoring** is the practice of watching a predefined set of signals and alerting when they cross known thresholds. It answers questions we already knew we had to ask, such as _"Is the service up?"_ or _"Is the CPU usage above 90%?"_.
- **Observability** is a property of the system: the ability to understand its internal state by looking at the telemetry it produces. A system is observable when its telemetry is rich enough to investigate problems nobody anticipated, such as _"Why are requests slow only for customers in this region?"_.

In short, monitoring tells us **when** something is wrong, while observability helps us understand **why**. Monitoring is one of the practices built on top of an observable system.

## What to Monitor

### The Four Golden Signals

Introduced in Google's _Site Reliability Engineering_ book, these are the four signals every user-facing system should monitor:
- **Latency**: the time it takes to serve a request. Failed requests should be tracked separately, since a fast error is still an error.
- **Traffic**: how much demand is placed on the system, such as HTTP requests per second.
- **Errors**: the rate of requests that fail, either explicitly (e.g., HTTP 5xx) or implicitly (e.g., a wrong response).
- **Saturation**: how "full" the system is, such as CPU, memory, disk or queue usage, ideally before it starts to degrade.

### RED Vs USE methods

- **RED** (for services): **R**ate of requests, **E**rrors and **D**uration of requests.
- **USE** (for resources such as CPU, memory and disks): **U**tilization, **S**aturation and **E**rrors.

## Service Levels

- **SLI** (Service Level Indicator): a metric that measures the level of service, such as the percentage of successful requests or the p99 latency.
- **SLO** (Service Level Objective): an internal target for an SLI, such as _"99.9% of requests succeed over 30 days"_.
- **SLA** (Service Level Agreement): a contract with customers that defines the consequences (e.g., refunds) if the service level is not met. SLAs are usually looser than SLOs, so that teams are alerted before breaking the agreement.
- **Error budget**: the amount of unreliability allowed by an SLO. While there's budget left, teams can ship features faster; once it's spent, the focus shifts to reliability.

| Availability | Downtime per 30-day month |
| :----------: | :-----------------------: |
|     99%      |        ~7.2 hours         |
|    99.9%     |       ~43.2 minutes       |
|    99.99%    |       ~4.3 minutes        |
|   99.999%    |        ~26 seconds        |

## Alerting

- **Alert on symptoms, not causes**: page people when users are affected (e.g., error rate or latency above the SLO), not for every CPU spike.
- **Every alert must be actionable**: if nobody needs to do anything, it should be a dashboard or a ticket instead of a page.
- **Route by severity**: critical alerts page the on-call engineer, while lower-severity ones create tickets or chat notifications.
- **Avoid alert fatigue**: noisy or flapping alerts train people to ignore them. Review and tune alerts regularly.
- **Link a runbook**: each alert should point to documentation on how to diagnose and mitigate the problem.

## Dashboards

Dashboards provide a visual overview of the system. Good dashboards are focused on a single service or audience, show the golden signals at the top, and make it easy to drill down into more detailed views. Grafana is the most popular open-source tool for building them (see [Observability Stacks](./Telemetry.md#observability-stacks)).

## Prometheus

Prometheus is an open-source monitoring system and time-series database. It follows a **pull** model (see [Pull Vs Push Collection](./Telemetry.md#pull-vs-push-collection)): it periodically _scrapes_ metrics exposed by targets over HTTP, usually on a `/metrics` endpoint. It can also be configured to receive metrics pushed over OpenTelemetry's protocol, OTLP (see [Instrumentation](./Telemetry.md#instrumentation)).

- **Exporters** expose metrics for systems that don't do it natively, such as the _node_exporter_ for Linux hosts.
- **Pushgateway** lets short-lived batch jobs push their metrics before they exit. Prometheus then scrapes them from the Pushgateway.
- **PromQL** is the query language used to aggregate and analyze metrics.
- **Alertmanager** receives alerts fired by Prometheus rules, then groups, deduplicates and routes them to channels such as email, Slack or PagerDuty.

### _PromQL examples_

```promql
# Per-second rate of HTTP requests over the last 5 minutes
rate(http_requests_total[5m])

# Percentage of HTTP requests that returned a 5xx status code
sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) * 100

# 95th percentile request latency
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

### Scaling Prometheus

- **Performance**: Prometheus mostly scales vertically. A single instance can scrape thousands of targets every 15 seconds or so. Beyond that, the targets can be split across several Prometheus servers (_sharding_), for example one per team or service.
- **Storage**: Prometheus keeps its data on local disk, which limits retention and availability. Tools such as Mimir, Thanos or Cortex provide long-term, horizontally scalable storage for Prometheus metrics, and a single view to query across all instances.
