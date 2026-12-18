<h1 align='center'>Telemetry</h1>

Copyright &copy; 2026, [Pexers](https://github.com/Pexers)

**Telemetry** is the data that applications and infrastructure emit about their own behavior while they run, such as metrics, logs and traces. It is collected and sent to backends where it can be stored, queried and visualized, and it's the raw material that makes a system _observable_ (see [Monitoring Vs Observability](./Monitoring.md#monitoring-vs-observability)). The richer the telemetry, the more questions we can answer about a system's behavior without having to ship new code to investigate it.

## Telemetry Signals

Metrics, logs and traces are often called the _three pillars of observability_. Each one answers a different kind of question, and they are most useful when they can be correlated with each other (e.g., jumping from a latency spike on a dashboard, to the traces of the slow requests, to the logs of the failing component).

| Signal  | What it is                                   | Best for                                  | Volume & cost |
| ------- | -------------------------------------------- | ----------------------------------------- | ------------- |
| Metrics | Numeric measurements aggregated over time    | Dashboards, trends, alerting              | Low           |
| Logs    | Timestamped records of discrete events       | Debugging specific events and errors      | High          |
| Traces  | The path of a single request across services | Finding where latency or failures happen  | Medium/High   |

### Metrics

Metrics are numeric measurements collected at regular intervals, such as CPU usage, free disk space or network traffic. They are cheap to store and query, which makes them ideal for dashboards and alerts that notify us when something goes wrong.

Common metric types:
- **Counter**: a value that only increases (or resets to zero on restart), such as the total number of requests served.
- **Gauge**: a value that can go up and down, such as memory usage or the number of items in a queue.
- **Histogram**: samples observations into configurable buckets, such as request durations, so that percentiles (e.g., p95, p99) can be calculated.
- **Summary**: also tracks observations such as request durations, but calculates the percentiles in the application. Unlike histogram percentiles, they can't be aggregated across instances.

Metrics are usually enriched with **labels** (e.g., `method="GET"`, `status="500"`). Each unique combination of labels creates a new time series, so labels with unbounded values, such as user IDs, cause a **high cardinality** problem that can overload the metrics database.

### Logs

Logs are timestamped records of events, written by applications and systems. For instance, when someone accesses our web application, the request should appear in the logs.

Each log entry is usually tagged with a **log level** that indicates its severity: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` and `FATAL`. Production systems typically only keep `INFO` and above to control volume and cost.

**Structured logging** (e.g., JSON) is preferred over free text, since it makes logs easy to filter and aggregate:

```json
{
	"timestamp": "2026-11-30T16:51:25Z",
	"level": "ERROR",
	"service": "payments",
	"trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
	"message": "Payment provider timed out",
	"duration_ms": 3000
}
```

Logs should never contain secrets or sensitive personal data, and including a `trace_id` allows correlating a log entry with the trace of the request that produced it.

### Traces

Traces record the path of a single request as it moves through the components of a system, and how long each step took. They are essential to find bottlenecks and failures in distributed systems, such as microservices, where a single request touches many services.

- **Span**: a single unit of work, such as an HTTP call or a database query, with a start time, a duration and metadata.
- **Trace**: the tree of spans that represents the full journey of a request. All spans of a trace share the same **trace ID**, and each span references its parent span.
- **Context propagation**: to link spans across services, the trace context is passed along with each request, usually through the W3C `traceparent` HTTP header.
- **Sampling**: tracing every request can be expensive, so systems often keep only a percentage of traces, or only the interesting ones (e.g., slow or failed requests).

## Instrumentation

Instrumentation is the code that makes an application emit telemetry. It can be **automatic**, where an agent or library hooks into common frameworks (HTTP servers, database drivers, etc.) without code changes, or **manual**, where developers add custom metrics, logs and spans for business-specific operations.

**OpenTelemetry (OTel)** is the vendor-neutral, open-source standard for instrumentation. It provides APIs, SDKs and a **Collector** that receives, processes and exports metrics, logs and traces to any backend, which avoids being locked into a single observability vendor. Telemetry is usually sent in OTel's own protocol, **OTLP**, which most backends accept.

## Pull Vs Push Collection

- **Push**: targets send their telemetry to the collector.
    - Use cases:
        - Logs and traces, since they are produced irregularly, so there's no point in polling for them.
        - Targets the collector can't reach, such as those behind firewalls or NAT, and short-lived jobs that may end before being polled.
    - Problems:
        - The collector doesn't know which targets should exist, so it can't tell whether a silent target is down or was intentionally removed.
        - Requires an agent or library on each target to push the data.
        - Many targets pushing at once can overload the collector.
- **Pull**: the collector periodically requests (_scrapes_) telemetry from each target.
    - Easier to detect whether a target is up, since a failed scrape is itself a signal.
    - The collector controls the collection rate, so targets can't overload it.
    - Requires the collector to discover and reach every target, which can be challenging at large scale (see [Scaling Prometheus](./Monitoring.md#scaling-prometheus)).

## Observability Stacks

### LGTM stack

The **LGTM** stack splits observability into three roles: **collectors** (such as the OpenTelemetry Collector, Grafana Alloy or Prometheus) gather telemetry from applications, three storage backends persist it, and **Grafana** queries it:

```text
Applications ──► Collector (OTel / Alloy / Prometheus) ──┬── logs    ──► Loki   ──┐
                                                         ├── metrics ──► Mimir  ──┼──► Grafana
                                                         └── traces  ──► Tempo  ──┘
```

- **Loki** (_logs_): indexes only labels, not the full log content, which keeps storage cheap. Grafana Alloy replaced the retired Promtail as Grafana's log collector.
- **Grafana** (_visualization_): single UI for dashboards, cross-signal exploration and alerting across all three backends.
- **Tempo** (_traces_): high-scale trace backend that accepts formats such as OTLP, either via a collector or directly from applications.
- **Mimir** (_metrics_): adds long-term, horizontally scalable storage for [Prometheus](./Monitoring.md#prometheus) metrics, which Prometheus alone can't provide since it mostly scales vertically. It doesn't scrape targets itself—a collector scrapes and pushes metrics to it.

### Other stacks

- **Elastic Stack (ELK)**: Elasticsearch (storage and search), Logstash (ingestion) and Kibana (visualization), mostly used for logs.
- **Jaeger**: an open-source distributed tracing backend.
- **Commercial platforms**: Datadog, New Relic, Dynatrace, Splunk, etc., which bundle all signals in a managed service.
