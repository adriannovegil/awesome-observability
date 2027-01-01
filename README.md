# Awesome Observability [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Monitoring as defined by the Oxford dictionary is to "Observe and check the progress or quality of (something) over a period of time; keep under systematic review".

For systems monitoring that means being able to give an overview over the state of a system by exposing key metrics about the systems. The monitoring can be implemented in different ways:

- one can push metrics from a service,
- pull metrics from it or
- use a combined hybrid approach

Furthermore, the concept of __observability__ can be seen a superset of monitoring where it is a part of giving visibility into the system. Providing the  ability to reason about the system health in a better way.

It can be said to  consist of three parts:

- The __event logs__ (can be in different forms, plain text, structured or binary and is in general about having a log about what happened at a certain time),
- The __metrics__ (measurement over time, for example number of failed requests) and
- The __tracing__ (represent related and distributed events together as a request flows through a system)

> __Metrics__, __Logs__ and __Traces__: The Golden Triangle of Observability in Monitoring

This repo is not only for monitoring. As said Adrian Cole's in the talk about "[Observability 3 Ways](https://www.youtube.com/watch?v=juP9VApKy_I)" we are going to focus on the three types of systems necessaries to understand how your applications behave: Logging, Metrics & Tracing.

## Contents

- [1. Best Practices](#1-best-practices)
- [2. Standards & Specifications](#2-standards--specifications)
- [3. General Tools](#3-general-tools)
- [4. Collect](#4-collect)
- [5. Load Generators and Synthetic Traffic](#5-load-generators-and-synthetic-traffic)
- [6. Transport](#6-transport)
- [7. Collector](#7-collector)
- [8. Storage](#8-storage)
- [9. Visualization](#9-visualization)
- [10. Processing and Analyze and Act](#10-processing-and-analyze-and-act)
- [11. LLM & AI Observability](#11-llm--ai-observability)
- [12. GPU Observability](#12-gpu-observability)
- [13. Service Mesh](#13-service-mesh)
- [14. Uptime](#14-uptime)
- [15. Observability Platforms](#15-observability-platforms)
- [16. Examples and Sandboxes](#16-examples-and-sandboxes)
- [17. Documentation](#17-documentation)
- [18. References](#18-references)
- [19. License](#19-license)
- [20. Contributing](#20-contributing)

## 1. Best Practices

Practices, checklists and templates for designing, operating and observing reliable systems.

- [Best practices for monitoring cloud applications](https://docs.microsoft.com/en-us/azure/architecture/best-practices/monitoring)
- [RMM Network Device Monitoring Acceptance Checklist](https://izikipizi.github.io/nizlo-msp-operations-resources/rmm-network-device-monitoring-acceptance-checklist.html) - Vendor-neutral checklist and CSV template for validating discovery, polling, data freshness, alert delivery, failure behavior, recovery, and operational ownership during a monitoring trial.

## 2. Standards & Specifications

Specifications, protocols and conventions that define interoperable observability data and APIs.

- [OpenTelemetry Specification](https://opentelemetry.io/docs/specs/otel/) - Vendor-neutral APIs, SDKs and protocols for traces, metrics, logs and baggage.
- [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/) - Standard names and attributes for common telemetry data.
- [W3C Trace Context](https://www.w3.org/TR/trace-context/) - Standard HTTP headers for propagating trace context across services.
- [Open Cybersecurity Schema Framework (OCSF)](https://schema.ocsf.io/) - Vendor-neutral schema for security and observability events.

## 3. General Tools

Lightweight tools and utilities for quickly inspecting and troubleshooting a system before adopting a full observability stack.

The following post from Netflix, written by [Brendan Gregg](http://www.brendangregg.com/), shows this clearly.

https://netflixtechblog.com/linux-performance-analysis-in-60-000-milliseconds-accc10403c55

In the article you can see how with a few tools and in a short time, you can get a lot of information about your system ;-)

```
 $ uptime
 $ dmesg | tail
 $ vmstat 1
 $ mpstat -P ALL 1
 $ pidstat 1
 $ iostat -xz 1
 $ free -m
 $ sar -n DEV 1
 $ sar -n TCP,ETCP 1
 $ top
```

There are many more commands and methodologies you can apply to drill deeper.

## 4. Collect

 Get any data – metrics, events, logs, traces – from everywhere – systems, sensors, queues, databases and networks.

### Metrics

- [SSL Certificate Monitor](https://github.com/brancogao/ssl-certificate-monitor) - Open-source SSL/TLS certificate expiry monitoring tool with email alerts for observability of certificate health.
- [Check Expiry](https://github.com/hal-boring-utils/check-expiry-action) - GitHub Action for TLS certificate and domain-registration expiry checks, with workflow summaries and configurable warning thresholds.
- [DNS Propagation Checker](https://github.com/brancogao/dns-propagation-checker) - Open-source DNS propagation monitoring tool with global DNS server coverage for DNS observability.
- [Kuberhealthy](https://github.com/kuberhealthy/kuberhealthy) - Kubernetes operator for synthetic monitoring and continuous process verification.
- [ingraind](https://github.com/foniod/foniod) - Security monitoring agent built around RedBPF for complex containerized environments and endpoints.
- [Opentelemetry](https://opentelemetry.io/) - Integrated set of APIs and libraries as well as a collection mechanism via an agent and collector.
- [SenHub Agent](https://github.com/senhub-io/senhub-agent) - Open source OpenTelemetry agent; host metrics, logs, traces and SNMP collected once and served to OTLP, Prometheus, Zabbix, PRTG and Nagios at the same time.
- [top](https://www.booleanworld.com/guide-linux-top-command/) - Allows users to monitor processes and system resource usage on Linux. It is one of the most useful tools in a sysadmin's toolbox, and it comes pre-installed on every distribution.
- [htop](https://support.cloudways.com/system-monitoring-using-htop-command/) - Command line utility that allows you to interactively monitor your system's vital resources or server's processes in real time.
- [host-pressure](https://github.com/elfenomenokim/host-pressure) - Reports CPU, memory and system pressure on one line or as JSON and lets scripts wait until a host has capacity for another job.
- [ctop](https://github.com/bcicen/ctop) - Top-like interface for container metrics.
- [sls-dev-tools](https://github.com/Theodo-UK/sls-dev-tools) - The Developer Tools for the Serverless World - think Chrome Dev Tools but for Serverless.
- [OpenCensus](https://opencensus.io/) - Set of libraries for various languages that allow you to collect application metrics and distributed traces, then transfer the data to a backend of your choice in real time.
- [Opentracing](https://opentracing.io/) - Vendor-neutral APIs and instrumentation for distributed tracing.
- [Openmetrics](https://openmetrics.io/) - An effort to create an open standard for transmitting metrics at scale, with support for both text representation and Protocol Buffers.
- [Micrometer](https://micrometer.io/) - Simple facade over the instrumentation clients for the most popular monitoring systems, allowing you to instrument your JVM-based application code without vendor lock-in. Think SLF4J, but for metrics.
- [cAdvisor](https://github.com/google/cadvisor) - Container Advisor that provides container users an understanding of the resource usage and performance characteristics of their running containers.
- [Node-exporter](https://github.com/prometheus/node_exporter) - Prometheus stack, Exporter for machine metrics.
- [otel-budget-check](https://github.com/northstarappstudio-ops/otel-budget-check) - GitHub Action that runs your tests with a local OTLP receiver and fails PRs on telemetry cost/cardinality regressions before merge.
<!--lint ignore double-link-->
- [Elastic Beats](https://github.com/elastic/beats) - Lightweight shippers for Elasticsearch & Logstash, Elastic stack.
- [Collectd](http://collectd.org/) - The system statistics collection daemon.
- [Tcollector](https://github.com/OpenTSDB/tcollector) - Data collection framework for OpenTSDB.
- [Performance Co-Pilot](https://pcp.io/) - System performance analysis toolkit.
<!--lint ignore double-link-->
- [inspectIT Ocelot](https://github.com/inspectIT/inspectit-ocelot) - Java agent for collecting performance, tracing and business data.
- [PHPRay](https://github.com/stephen1137/phpray) - Always-on request tracing for PHP: records every request with its SQL fingerprints, outbound HTTP calls, errors and N+1 patterns, without a privileged agent.
- [Kamon](https://kamon.io/) - Monitoring applications running on the JVM.
- [Netflix Vector](https://github.com/Netflix/vector) - An on-host performance monitoring framework which exposes hand picked high resolution metrics to every engineer's browser.
- [Express State Metrics](https://github.com/RafalWilinski/express-status-monitor) - Simple, self-hosted module based on Socket.io and Chart.js to report realtime server metrics for Express-based node servers.
- [Kepler](https://github.com/sustainable-computing-io/kepler) - Prometheus exporter that reads hardware power sensors and attributes energy use to Kubernetes nodes, containers, pods, and VMs.
- [Kube State Metrics](https://github.com/kubernetes/kube-state-metrics) - The kube-state-metrics is a simple service that listens to the Kubernetes API server and generates metrics about the state of the objects.
- [MyPerf4J](https://github.com/LinShunKang/MyPerf4J) - High performance Java APM. Powered by ASM. Try it. Test it. If you feel its better, use it.
- [SkyAPM-dotnet](https://github.com/SkyAPM/SkyAPM-dotnet) - Native support agent in C# and .NETStandard platform, with the helps from Apache SkyWalking committer team.
- [pktvisor](https://github.com/ns1labs/pktvisor) - Observability agent for summarizing high volume, information dense data streams down to lightweight, immediately actionable observability data directly at the edge.
- [duplicacy-exporter](https://github.com/GeiserX/duplicacy-exporter) - Real-time Prometheus exporter for Duplicacy backups with live speed, progress, and completion metrics.
- [Kilobat CLI](https://github.com/seifip/kilobat-cli) - GPL-3.0-only macOS command-line network monitoring and diagnostics with JSON output and a local MCP server.
- [netwatch](https://github.com/matthart1983/netwatch) - Network diagnostics TUI for operators: real-time per-process connection attribution via an eBPF kprobe (with `lsof`/`ss` fallback), libpcap-based deep packet inspection across 13 protocols (TLS, QUIC, HTTP, DNS, SSH, MQTT, SNMP, ...), full RFC 9001 QUIC Initial decryption with cross-packet ClientHello reassembly, JA4 fingerprinting, TCP retransmit and out-of-order analytics, and an optional Landlock sandbox. Rust, MIT, macOS and Linux.
- [Whilo Trace](https://github.com/Whilo-Labs/whilo-trace) - Desktop app and CLI that watch the network path to several hosts at once: per-hop packet loss and latency over time, local SQLite history and a report for the ISP. Rust, MIT or Apache-2.0.

- [server-spy](https://lennart-rth.github.io/server-spy/) - A monitoring tool for multi-run experiments on shared servers. It tracks congestion (PSI, scheduler wait) and shows how much specific runs got slowed down by other users' jobs, helping researchers identify skewed experiment comparisons.
- [ros2_pulse](https://github.com/TanayK07/ros2_pulse) - LD_PRELOAD library that counts per-topic publish and callback rates inside ROS 2 processes, with a Prometheus and OTLP exporter, alert rules and a Grafana dashboard.
- [certfan](https://github.com/Blackman99/certfan) - Checks that every A/AAAA address (or listed backend) behind a TLS hostname serves the same valid, unexpired certificate; exit codes, JSON and Prometheus textfile output.

### Tracing

- [Sleuth](https://docs.spring.io/spring-cloud-sleuth/docs/current/reference/html/) - Spring Cloud Sleuth implements a distributed tracing solution for Spring Cloud, borrowing heavily from Dapper, Zipkin and HTrace.
<!--lint ignore double-link-->
- [inspectIT Ocelot](https://github.com/inspectIT/inspectit-ocelot) - Java agent for collecting performance, tracing and business data.
- [OpenTelemetry eBPF Instrumentation](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation) - Zero-code instrumentation that uses eBPF to produce OpenTelemetry trace spans and RED metrics for HTTP/S and gRPC services, without changing the application; the upstream project of Grafana Beyla.
- [contextpropagation.io](https://contextpropagation.io/) - Open test matrix of trace context and baggage propagation across OpenTelemetry, Datadog, Elastic APM and New Relic, 8 languages, HTTP/gRPC/Kafka/RabbitMQ.
- [apiprofiler](https://github.com/jul6art/apiprofiler) - Per-request profiler for Node.js (Express, Fastify, NestJS, Hono) that records each request's SQL queries, outgoing HTTP calls and timeline through OpenTelemetry instrumentations, without wrapping database clients; flags N+1 queries and keeps profiles on the developer's machine.

### Logging

<!--lint ignore double-link-->
- [Elastic Beats](https://github.com/elastic/beats) - Lightweight shippers for Elasticsearch & Logstash, Elastic stack.
- [Grafana Alloy](https://github.com/grafana/alloy) - Grafana's OpenTelemetry Collector distribution that unifies logs, metrics, and traces in a single agent; the supported successor to Promtail and Grafana Agent.
- [mTAIL](http://ophilipp.free.fr/op_tail.htm) - Windows program that extract internal monitoring data from application logs for collection in a timeseries database.

### Events & Problems

- [Ambera Forge](https://ambera.app/) - Hosted error and event tracking for web apps: errors grouped by fingerprint, an error spike read within minutes, and an issue opened when a count crosses a stated threshold, with alerts to e-mail, Slack, Discord or a webhook.
- [CrashPilot](https://github.com/CrashPilotX/crashpilot-agent) - Open-source (MIT) Linux crash forensics agent that explains why a machine went down: OOM kills, kernel panics, NVIDIA Xid GPU faults, thermal shutdowns, PCIe and disk errors. `crashpilot classify` works offline on pasted logs, and a Kubernetes DaemonSet is included.
- [kausa](https://github.com/fedeam/kausa) - Kubernetes controller that groups the Warning events and failing Pods of a workload into one incident and writes an LLM-generated explanation as an Event on the workload. Read-only, redacts what it sends and works with local models. Pre-alpha.
- [kubernetes-event-exporter](https://github.com/opsgenie/kubernetes-event-exporter) - This tool allows exporting the often missed Kubernetes events to various outputs so that they can be used for observability or alerting purposes.
- [kspan](https://github.com/weaveworks-experiments/kspan) - Turning Kubernetes Events into spans.
- [KubeEye](https://github.com/kubesphere/kubeeye) - Aims to find various problems on Kubernetes, such as application misconfiguration (using Polaris), cluster components unhealthy and node problems (using Node-Problem-Detector).

## 5. Load Generators and Synthetic Traffic

Tools that generate load or synthetic traffic to test, benchmark and validate systems and applications.

- [JMeter](https://jmeter.apache.org/) - Java application designed to load test functional behavior and measure performance. It was originally designed for testing Web Applications but has since expanded to other test functions.
- [Taurus](https://github.com/Blazemeter/taurus) - Relies on JMeter, Gatling, Locust.io, Grinder and Selenium WebDriver as its underlying tools. Free and open source under Apache 2.0 License.
- [K6](https://k6.io/) - Developer-centric, free and open-source load testing tool built for making performance testing a productive and enjoyable experience.
- [Vegeta](https://github.com/tsenart/vegeta) - HTTP load testing tool built out of a need to drill HTTP services with a constant request rate. It can be used both as a command line utility and a library.
- [Trunks](https://github.com/straightdave/trunks) - Like every son, is derived from the father Vegeta with some enhanced skills.
- [Yandex Tank](https://github.com/yandex/yandex-tank) - Yandex.Tank is an extensible open source load testing tool for advanced Linux users which is especially good as a part of an automated load testing suite.
- [ghz](https://github.com/bojand/ghz) - Simple gRPC benchmarking and load testing tool inspired by hey and grpcurl.
- [drainwatch](https://github.com/jaynirmal15/drainwatch) - Generates TCP and UDP flows against a Kubernetes workload and measures what happens to them when the pod terminates, reporting connection fate, drain behavior, and endpoint-removal timing.
- [Locust](https://github.com/locustio/locust) - Easy-to-use, distributed, user load testing tool. It is intended for load-testing web sites (or other systems) and figuring out how many concurrent users a system can handle.
- [Pandora](https://github.com/yandex/pandora) - High-performance load generator in Go language. It has built-in HTTP(S) and HTTP/2 support and you can write your own load scenarios in Go, compiling them just before your test.
- [Gatling](https://gatling.io/) - Load test as code.
- [GoReplay](https://github.com/buger/goreplay) - Open-source tool for capturing and replaying live HTTP traffic into a test environment in order to continuously test your system with real data.
- [Keploy](https://keploy.io) - Captures real API traffic and replays it as regression tests with dependency mocks in isolated sandboxes. Free and open source under Apache 2.0 License.
- [phantom](https://github.com/yandex-load/phantom/tree/master/examples) - Evgeniy Mamchits' phantom is a very fast (100 000+ RPS) shooter written in C++ (default).
- [BFG](https://github.com/yandex-load/bfg) - A modular tool and framework for load generation that supports HTTP/2.
- [Bender](https://github.com/pinterest/bender) - Makes it easy to build load testing applications for services using protocols like HTTP, Thrift, Protocol Buffers and many more. Bender provides a library of flexible, powerful primitives that can be combined (with plain Go code) to build load testers customized to any use case and that evolve with your service over time.
- [Eventum](https://github.com/eventum-generator/eventum) - Data generation platform for producing synthetic event streams based on templates, scripts or log samples.
- [MiniPerf](https://github.com/MaxoPerf/miniperf) - Deterministic AI tests for APIs, browsers and load, written in plain English and YAML. Also runs existing JMeter, k6, Gatling and Locust tests. Free and open source under Apache 2.0 License.

## 6. Transport

The transport tools simply serve as transport pipelines for data. This includes messaging systems, proprietary protocols and exchange formats.

- [Apache Kafka](http://kafka.apache.org/) - Publish-subscribe messaging rethought as a distributed commit log.
- [Vector](https://vector.dev/) - Collect, transform, and route all your logs and metrics with one simple tool.
- [Stanza](https://github.com/observIQ/stanza) - Fast and lightweight log transport and processing agent. It's designed as a modern replacement for Fluentd, Fluent Bit, and Logstash.
- [Redis](https://redis.io/) - Open source, in-memory data structure store, used as a database, cache and message broker. It supports many different data structures such as stringes, hashes, list, etc.
- [Rsyslog](https://www.rsyslog.com/) - The rocket-fast system for log processing.
- [ØMQ](http://zeromq.org/) - Brokerless intelligent transport layer.
- [ActiveMQ](http://activemq.apache.org/) - Powerful open source messaging and integration patterns server.
- [Aeron](https://github.com/real-logic/Aeron) - Efficient reliable UDP unicast, UDP multicast, and IPC message transport.
- [Ascoltatori](https://github.com/mcollina/ascoltatori) - Pub/sub library for Node.
- [Beanstalk](http://kr.github.io/beanstalkd/) - Simple, fast work queue.
- [Disque](https://github.com/antirez/disque) - Distributed message broker.
- [Eventuate](http://eventuate.io/) - A platform for developing asynchronous microservices solving the distributed data management problems.
- [Malamute](https://github.com/zeromq/malamute) - ZeroMQ enterprise messaging broker.
- [Mist](https://github.com/nanopack/mist) - A distributed, tag-based pub/sub service.
- [Mosca](http://www.mosca.io/) - MQTT broker as a module.
- [Mosquitto](http://mosquitto.org/) - Open source message broker that implements the MQTT protocol.
- [Nanomsg](http://nanomsg.org/) - Socket library that provides several common communication patterns for building distributed systems.
- [NATS](https://nats.io/) - Open source, high-performance, lightweight cloud messaging system.
- [NSQ](http://nsq.io/) - A realtime distributed messaging platform.
- [Pulsar](https://pulsar.apache.org/) - Distributed pub-sub messaging system.
- [Qpid](https://qpid.apache.org/) - Cross-platform messaging components built on AMQP.
- [RabbitMQ](https://www.rabbitmq.com/) - Open source Erlang-based message broker that just works.
- [RocketMQ](https://github.com/apache/incubator-rocketmq) - A low latency, reliable, scalable, easy to use message oriented middleware born from alibaba massive messaging business.
- [VerneMQ](https://github.com/vernemq/vernemq) - Open source software, extendable, and enterprise support is available.
- [Zenoh](https://zenoh.io/) - A low overhead, low latency, high throughput open-source protocol that blends traditional pub/sub with geo distributed storage, queries and computations for unifying data in motion, data at rest and computations.
- [Edge Stream Hub](https://hyperi.io/edge-stream-hub/) - Collects, filters and secures data at the source. Sends the filtered data to DFE, a SIEM or S3.

## 7. Collector

Receive data from the agents or instrumentation frameworks. The received data is usually persisted to some kind of storage or piped to another tool.

Depending on the collector type, performance data enhancement and modification is also possible inside of the collector.

In addition, collectors can have other responsibilities. For example, some expose the data access API, configuration points for the agents or user interface for interaction with the stored data.

### Metrics

- [Telegraf](https://github.com/influxdata/telegraf) - TICK stack, The plugin-driven server agent for collecting & reporting metrics.
<!--lint ignore double-link-->
- [Prometheus](https://prometheus.io/) - The Prometheus monitoring system and time series database.
- [statsd](https://github.com/statsd/statsd) - A network daemon that runs on the Node.js platform and listens for statistics, like counters and timers, sent over UDP or TCP and sends aggregates to one or more pluggable backend services.
- [Grafana Mimir](https://grafana.com/oss/mimir/) - Mimir is an open source, horizontally scalable, highly available, multi-tenant TSDB for long-term storage for Prometheus.

### Logging

<!--lint ignore double-link-->
- [Graylog](https://www.graylog.org/) - Simply great centralized log management.
- [Loki](https://github.com/grafana/loki) - Horizontally-scalable, highly-available, multi-tenant log aggregation system inspired by Prometheus.
- [Brubeck](https://github.com/github/brubeck) - Statsd-compatible stats aggregator written in C.
- [GoAccess](https://goaccess.io/) - Open source real-time web log analyzer and interactive viewer that runs in a terminal in \*nix systems or through your browser. It provides fast and valuable HTTP statistics for system administrators that require a visual server report on the fly.
- [Logbook](https://github.com/zalando/logbook) - Extensible Java library to enable complete request and response logging for different client- and server-side technologies.
- [logdy](https://github.com/logdyhq/logdy-core) - Supercharge terminal logs with web browser UI and low-code. It's like jq, tail, less, grep and awk merged together and available in a clean UI. Self-hosted, single binary.
- [Last9](https://last9.io/docs/logs/) - Unified Logs Explorer with search, filters, SQL query support, and OpenTelemetry-native ingestion.
- [PFC-JSONL](https://github.com/ImpossibleForge/pfc-jsonl) - Specialized JSONL log compressor with block-level timestamp indexing for efficient log storage. ~9% compression ratio with Fluent Bit integration and DuckDB queryable archives.
- [logden](https://github.com/ginkida/logden) - Compact centralized logging gateway that ingests logs over HTTP into a Go stdlib service and stores them in ClickHouse, built to run on a ~1 GB RAM VPS.
- [kibbr](https://github.com/pratyaydeep/kibbr) - Log store for structured JSON logs that compresses them, often below zstd -19, and keeps them queryable from a CLI or web console. Single static Rust binary.
- [LogCompress](https://github.com/TimurRakhmatullin86/logcompress) - Selects relevant log lines and correlated context for investigation from large log volumes. Reduces 100k+ lines to the ones that matter for a given query or incident.
- [datapuppy](https://github.com/mdijkstra-oss/datapuppy) - Datadog-style log explorer that runs in the terminal. Reads JSON logs from files, folders or pipes and searches them live, with filter autocomplete, a zoomable chart of lines and errors, and a query mode for scripts.

### Events

- Nothing for the moment :-P

### Configuration & Linters

- [Augur](https://github.com/starkross/augur) - Static analysis linter for OpenTelemetry Collector configurations. Detects misconfigurations, hardcoded credentials, and missing critical components (memory limiters, batch processors) before deployment. Built on OPA/Rego with customizable policies and CI/CD integration.
- [OpenTelemetry Collector Recipes](https://github.com/Fractal-Techware/opentelemetry-collector-recipes) - OpenTelemetry Collector configurations validated in CI against a pinned otelcol-contrib version, covering a hardened OTLP agent, file logs to Loki via OTLP and basic PII redaction with OTTL.
- [amlint](https://github.com/danikdanik2013/amlint) - Linter and routing simulator for Prometheus Alertmanager configurations. Finds routes that never match, inhibit rules that mute too much and notification templates that fail at send time, and runs routing unit tests in CI.
- [zeroreads](https://github.com/Bisman-Singh/zeroreads) - Finds the Loki log lines no logged query, alert or dashboard reads, proves it for each rule, and writes OpenTelemetry Collector, Vector or Fluent Bit configuration that aggregates, samples, archives or drops them, with a shadow mode that measures before anything is removed.
- [logspend](https://github.com/hamarshehmhmd/logspend) - CLI that groups a log sample into patterns, prices each at Datadog, CloudWatch, New Relic or Grafana Cloud rates, and generates OpenTelemetry Collector, Vector or Fluent Bit drop/sample rules, with a simulate step that fails CI if any warn/error line would be dropped.
- [OpenTelemetry Collector error lookup](https://rahulranjan.org/2026/10/04/opentelemetry-collector-troubleshooting/) - Paste a Collector error message to find its cause and fix. Covers startup, connection, TLS, authentication and queue errors, reproduced with Collector contrib v0.167.0.
- [MetricGuard](https://github.com/Maffiay/metricguard) - Zero-dependency offline observability FinOps static linter CLI that detects high-cardinality metric labels across OpenTelemetry, Prometheus, Datadog, AWS CloudWatch, and Sentry Metrics with monthly blast-radius cost estimates and SARIF CI output.
- [otel-as-code](https://github.com/radra23/otel-as-code-plugin) - Claude Code plugin and Codex skills that generate OpenTelemetry SDK bootstrap, Collector configuration and Terraform for observability backends from a repository scan, with semantic-convention linting.

## 8. Storage

Databases and storage backends for telemetry data, from time series and logs to traces and graph data.

### Time Series Database

<!--lint ignore double-link-->
- [Prometheus](https://prometheus.io/) - The Prometheus monitoring system and time series database.
- [VictoriaMetrics](https://victoriametrics.com/) - Fast, cost-effective and scalable monitoring solution and time series database.
- [InfluxDB](https://influxdata.com) - Open-source time series database developed by InfluxData.
- [OpenTSDB](http://opentsdb.net/) - Distributed, scalable time series database, written in Java.
- [kairosDB](http://kairosdb.github.io/) - Fast Time Series Database on Cassandra.
- [Graphite](https://graphiteapp.org/) - Store numeric time-series data and render graphs of this data on demand.
- [M3DB](https://www.m3db.io/) - Fully open source metrics platform built on M3DB, a distributed timeseries database.
- [Thanos](https://thanos.io/) - Highly available Prometheus setup with long term storage capabilities.
- [Cortex](https://github.com/cortexproject/cortex) - Horizontally scalable, highly available, multi-tenant, long term storage for Prometheus.
- [Netflix Atlas](https://github.com/Netflix/atlas) - Atlas features in-memory data storage, allowing it to gather and report very large numbers of metrics, very quickly.
- [TimescaleDB](https://www.tigerdata.com/) - PostgreSQL for time-series.
- [QuestDB](https://questdb.com/) - The fastest open source time series database.
- [GreptimeDB](https://github.com/GreptimeTeam/greptimedb) - Open-source, cloud-native observability database with unified SQL and PromQL support for metrics, logs, and traces.
- [LynxDB](https://github.com/lynxbase/lynxdb) - Open-source, S3-native search and columnar analytics for unstructured data. Query Parquet and Iceberg in place with SQL and PPL. One static Go binary, Apache 2.0.

### Time Series Cache

- [Trickster](https://github.com/Comcast/trickster) - Open Source HTTP Reverse Proxy Cache and Time Series Dashboard Accelerator.

### Observability Backends

Self-hosted backends that ingest, store and query multiple telemetry signals such as metrics, logs and traces.

- [qryn](https://qryn.metrico.in/) - Polyglot observability stack compatible with Loki, Prometheus, Tempo and Pyroscope for logs, metrics, traces and profiling.
- [PulsusDB](https://github.com/digitalis-io/pulsusdb) - Open-source observability backend for metrics, logs and traces, using ClickHouse with OpenTelemetry ingestion and PromQL, LogQL and TraceQL query APIs.
- [Observatorium](https://github.com/observatorium/observatorium) - This system will allow you to ingest, store and use common observability signals like metrics, logging and tracing.

### Tracing

<!--lint ignore double-link-->
- [Zipkin](https://github.com/openzipkin/zipkin) - A distributed tracing system.
- [Jaeger](https://www.jaegertracing.io/) - Monitor and troubleshoot transactions in complex distributed systems.
- [Grafana Tempo](https://github.com/grafana/tempo) - Open source, easy-to-use and high-scale distributed tracing backend.
<!--lint ignore double-link-->
- [Haystack](https://expediadotcom.github.io/haystack/) - A resilient, scalable tracing and analysis system.

### Search Engine

- [Apache Lucene](https://lucene.apache.org/) - Java library providing powerful indexing and search features.
- [Apache Solr](https://solr.apache.org/) - Solr is the popular, blazing-fast, open source enterprise search platform built on Apache Lucene.
- [Elasticsearch](https://www.elastic.co/es/enterprise-search) - Free and Open, Distributed, RESTful Search Engine.

### Graph Database

- [Neo4j](https://github.com/neo4j/neo4j) - Graphs for Everyone.
- [Arango](https://arango.ai/) - Contextual data platform for AI agents, assistants and applications, with graph, document and search data models.

### SQL Database

- [MySQL](https://www.mysql.com/) - Relational database management system.
- [MariaDB](https://mariadb.org/) - Open source relational database.
- [PostgreSQL](https://github.com/postgres/postgres) - Open source relational database.
- [CockroachDB](https://www.cockroachlabs.com/) - Delivers Distributed SQL, combining the familiarity of relational data with limitless, elastic cloud scale, bulletproof resilience, and more.
- [ClickHouse](https://clickhouse.com/) - Fast open-source OLAP database management system.

### NoSQL Database (The Others :-P)

- [Apache Cassandra](https://cassandra.apache.org/) - Scalability and high availability with linear scalability and proven fault-tolerance on commodity hardware or cloud infrastructure.
- [MongoDB](https://www.mongodb.com/) - Document database with the scalability and flexibility that you want with the querying and indexing that you need.
- [Redis](https://redislabs.com/) - Multi-model NoSQL database server enables search, messaging, streaming, graph, and other capabilities.
- [RethinkDB](https://rethinkdb.com/) - Pushes JSON to your apps in realtime.
- [SQLite](https://www.sqlite.org/index.html) - C-language library that implements a small, fast, self-contained, high-reliability, full-featured, SQL database engine.
- [CouchDB](https://couchdb.apache.org/) - Seamless multi-master sync, that scales from Big Data to Mobile, with an Intuitive HTTP/JSON API and designed for Reliability.
- [Apache HBase](https://hbase.apache.org/) - The Hadoop database, a distributed, scalable, big data store.

## 9. Visualization

Tools for exploring, querying and displaying telemetry through dashboards, traces, logs and uptime views.

### Dashboarding

- [Grafana](https://grafana.com/oss/grafana/) - The first really good dashboard for displaying metrics.
- [KubeStellar Console](https://github.com/kubestellar/console) - AI-powered multi-cluster Kubernetes dashboard with real-time observability across edge and cloud clusters, CNCF project integrations (Prometheus, Grafana, Istio, Falco, OPA), and 160+ monitoring cards.
- [Skooner](https://github.com/skooner-k8s/skooner) - Simple Kubernetes real-time dashboard and management.
- [SLO-Tracker](https://github.com/roshan8/slo-tracker) - A simple but effective way to track SLO's and Error budgets. SLO-tracker can be integrated with few alerting tools via webhook integration to receive SLO voilating incidents.
- [StatLite](https://github.com/PVRLabs/statlite) - Ultra-light self-hosted metrics dashboard for small Spring Boot deployments. Polls Spring Boot Actuator directly, stores samples in SQLite, and runs as a single Go binary.
- [Chronograf](https://github.com/influxdata/chronograf) - User interface and administrative component of the InfluxDB platform.
- [Kibana](https://github.com/elastic/kibana) - Elastic stack.
<!--lint ignore double-link-->
- [Prometheus](https://prometheus.io/) - The Prometheus monitoring system and time series database.
- [PromViz](https://github.com/nghialv/promviz) - Application that helps you visualize the traffic of your cluster from Prometheus data.
- [Grafterm](https://github.com/slok/grafterm) - Visualize metrics dashboards on the terminal, like a simplified and minimalist version of Grafana for terminal.
- [PromPilot](https://github.com/ismailperim/prompilot) - Self-hosted assistant that turns natural-language requests into Prometheus dashboards and exports them as Grafana JSON.
- [Oxynote](https://github.com/oxynote/oxynote) - Self-hosted documentation workspace where pages embed live Prometheus charts next to the text explaining them, with draft review for runbooks.
- [RKE2 observability pack](https://github.com/lbarrosby/rke2-observability-pack) - Grafana dashboards and Prometheus alerts for RKE2 clusters: control plane, embedded etcd and its snapshots, certificates, networking, ingress, and cost per namespace with or without OpenCost.
- [NetCockpit](https://github.com/B2ZO0/netcockpit) - Self-hosted network monitoring cockpit for IT teams, built on Prometheus, Grafana, Loki and Zabbix: live network map, servers, VMware and Proxmox, alerts and a TV wall screen.
- [Mothlight](https://github.com/k1yr5/mothlight) - Single-file, zero-dependency, read-only Node.js dashboard for live logs, listening ports, processes, system metrics, and SQLite databases.

### Tracing

<!--lint ignore double-link-->
- [Zipkin](https://github.com/openzipkin/zipkin) - A distributed tracing system.
- [Jaeger](https://www.jaegertracing.io/) - Monitor and troubleshoot transactions in complex distributed systems.
- [Grafana Tempo](https://github.com/grafana/tempo) - Open source, easy-to-use and high-scale distributed tracing backend.
<!--lint ignore double-link-->
- [Haystack](https://expediadotcom.github.io/haystack/) - A resilient, scalable tracing and analysis system.
- [Last9](https://last9.io/docs/traces/) - Traces Explorer with filtering, span attributes, waterfall visualizations, and SQL ad-hoc querying; fully OpenTelemetry-native.

### Graph of Nodes

- [Vizceral](https://github.com/netflix/vizceral) - Component for displaying traffic data on a WebGL canvas. If a graph of nodes and edges with data about traffic volume is provided, it will render a traffic graph animating the connection volume between nodes.
- [Novatec Service Dependency Graph Panel](https://github.com/NovatecConsulting/novatec-service-dependency-graph-panel) - A Grafana panel for visualizing a Service Dependency Graph.

### Other Visualization Tools

- [ExplorViz](https://github.com/ExplorViz) - Live trace visualization for large software landscapes.
- [Flame Graph](https://www.brendangregg.com/flamegraphs.html) - Visualization of profiled software, allowing the most frequent code-paths to be identified quickly and accurately.
- [Flame Scope](https://github.com/Netflix/flamescope) - Visualization tool for exploring different time ranges as flame graphs.

## 10. Processing and Analyze and Act

Tools for processing system data.

- Pipeline tools that receive system data in one format, buffer or generate additional value on the raw data, and usually output or store it in another or the same format
- Usually ingests the data from a multitude of sources and also sends the results to different destinations
- Can setup alerts with a simple click or perform complex anomaly detection based on machine learning algorithms
- Send alerts to popular services like Slack, Email, SMS or PagerDuty
- Create custom triggers to perform any action. Integration with the corporative systems like Jira, CI/CD environment, source code anayze tools, etc.

### Processing

- [Logstash](https://www.elastic.co/es/products/logstash) - Open source, server-side data processing pipeline that ingests data from a multitude of sources simultaneously, transforms it, and then sends it to your favorite "stash".
- [Fluentd](https://www.fluentd.org/) - Open source data collector for unified logging layer.
- [Vector](https://github.com/timberio/vector) - High-performance observability data router. It makes collecting, transforming, and sending logs, metrics, and events easy. It decouples data collection & routing from your services, giving you control and data ownership, among many other benefits.
<!--lint ignore double-link-->
- [Haystack](https://expediadotcom.github.io/haystack/) - A resilient, scalable tracing and analysis system.
- [Kapacitor](https://www.influxdata.com/time-series-platform/kapacitor/) - Real-time streaming data processing engine.
- [secure-log2test](https://github.com/golikovichev/secure-log2test) - Python CLI that turns structured Kibana and Elasticsearch log exports into runnable pytest regression suites. Runs fully on-premises with no external API calls; auth headers and secret-looking body fields are redacted before output.
- [MB3R Stack](https://github.com/MB3R-Lab/mb3r-stack) - Model-based resilience toolchain combining telemetry-driven topology discovery with virtual failure simulation for continuous resilience assessment and pre-release analysis.
- [log10x-mcp](https://github.com/log-10x/log10x-mcp) - MCP server that ranks log patterns by volume and cost and plans compact, tier down or offload for the excess over each cap on Splunk, Datadog, Elasticsearch, CloudWatch and ClickHouse. Runs locally; read-only without an API key.
- [LogReducer](https://github.com/hyperi-io/logreducer) - Reduces gigabytes of logs to a small sample. The sample keeps every log pattern and every error. CLI or Python library.
- [Data Fusion Engine](https://hyperi.io/data-fusion-engine/) - Writes data from every source to ClickHouse with its context joined in. Has ready-to-use schemas, pipelines and dashboards. Runs in your environment.

### Alerts

- [Sloth](https://github.com/slok/sloth) - Easy and simple Prometheus SLO (service level objectives) generator.
- [Pyrra](https://github.com/pyrra-dev/pyrra) - Kubernetes operator and UI that turns SLO definitions into Prometheus recording rules and multi-window, multi-burn-rate alerts.
- [slo-burn-rate-alerts](https://github.com/oreondev/helm-charts/tree/main/charts/slo-burn-rate-alerts) - Helm chart that turns a list of SLOs into multi-window burn-rate alerts and recording rules for the Prometheus Operator.
<!--lint ignore double-link-->
- [Bosun](https://bosun.org/) - Is an open-source, MIT licensed, monitoring and alerting system.
- [Last9](https://last9.io/docs/alert-rules/) - Alert Studio for managing alerts with flexible grouping, routing, and correlation, built on top of OpenTelemetry signals.
- [ElastAlert](https://github.com/YelpArchive/elastalert) - Easy & Flexible Alerting With Elasticsearch.
<!--lint ignore double-link-->
- [Haystack](https://expediadotcom.github.io/haystack/) - A resilient, scalable tracing and analysis system.
- [Kapacitor](https://github.com/influxdata/kapacitor) - TICK stack, written in go.
- [Prometheus Alertmanager](https://github.com/prometheus/alertmanager) - Prometheus stack, Prometheus Alertmanager, written in go.
- [X-Pack](https://www.elastic.co/cn/products/x-pack) - Elastic stack.
<!--lint ignore double-link-->
- [Bosun](https://bosun.org/) - Time Series Alerting Framework.
- [Moira](https://github.com/moira-alert) - Most powerful alerting system, backed by Graphite.
- [Alerta](https://alerta.io/) - Tool used to consolidate and de-duplicate alerts from multiple sources for quick "at-a-glance" visualisation.
- [Nightingale](https://github.com/ccfos/nightingale) - Self-hosted alerting engine for metrics, logs, and databases, including Prometheus, VictoriaMetrics, Elasticsearch, and ClickHouse.
- [Flapjack](http://flapjack.io/) - Monitoring notification routing & event processing system.
- [Seyren](https://github.com/scobal/seyren) - An alerting dashboard for Graphite.
- [Cabot](https://cabotapp.com/) - Get alerted when services go down or metrics go crazy.
- [NthLayer](https://github.com/rsionnach/nthlayer) - Reliability requirements as code. Generates Grafana dashboards, Prometheus alerts, SLOs, and PagerDuty configs from service.yaml. Includes deployment gates that block deploys when error budget is exhausted.
- [devalerts](https://github.com/sslinNn/devalerts) - Zero-dependency Python library that sends unhandled exceptions straight to Telegram or Slack, with fingerprint-based dedup and rate-limiting.
- [Awesome Prometheus Alerts](https://samber.github.io/awesome-prometheus-alerts/) - Collection of ready-to-use Prometheus alerting rules for databases, message brokers, Kubernetes, runtimes, and network devices.
- [RMM Alert Escalation Matrix](https://izikipizi.github.io/nizlo-msp-operations-resources/rmm-alert-escalation-matrix-template.html) - Editable alert-escalation matrix template for defining severity, ownership, response targets, notification channels, and escalation steps.

- [dead-mans-switch](https://github.com/jimy-r/dead-mans-switch) - Sentinel-freshness checker for scheduled jobs that alerts on missing success instead of on errors.
- [SLO Error Budget Calculator](https://github.com/kkkevins/slo-error-budget-calculator) - Browser-based SLO error budget and burn-rate calculator that generates multiwindow, multi-burn-rate Prometheus alerting rules.
- [anypush-alertmanager](https://github.com/anypush/anypush-alertmanager) - Alertmanager webhook receiver that sends alerts to a phone with Ack and Snooze; Ack creates a silence while the alert fires. MIT bridge, delivery through the hosted anypush app.
- [Lapilli](https://github.com/lapilli-project/lapilli) - Replays Prometheus alerting rules over past metrics and judges each alert against an incident record, showing which rules caught incidents and which only made noise.

### Triggers

- [Odin](https://github.com/theycallmemac/odin) - A programmable, observable and distributed job orchestration system.
- [prometheus-am-executor](https://github.com/imgix/prometheus-am-executor) - HTTP server that receives alerts from the Prometheus Alertmanager and executes a given command with alert details set as environment variables.
- [Akmatori](https://github.com/akmatori/akmatori) - Open source (Apache-2.0), self-hosted AIOps platform that receives alerts from Alertmanager, PagerDuty, Grafana, Datadog and Zabbix webhooks, runs an LLM agent investigation through tools such as SSH, Kubernetes and VictoriaMetrics, and puts risky remediation actions behind approval in the UI or Slack.
- [HauntOps](https://github.com/codzz/HauntOps) - Open source (MIT), self-hosted incident investigator that opens incidents from Alertmanager and Grafana alerts, maps stack traces to the commits that changed the code, runs the repository's own tests before and after the suspect commit, and ranks root-cause hypotheses with links to the evidence behind each. Messages to Jira or Slack wait for human approval.

### Anomalies Detection

- [Failure Mode and Effects Analysis (FMEA)](https://asq.org/quality-resources/fmea) - Documents current knowledge and actions about the risks of failures, for use in continuous improvement.
- [Banshee](https://github.com/bbotte/banshee-detection_system) - Real-time anomalies(outliers) detection system for periodic metrics.
- [Project Scorpio](https://github.com/AICoE/log-anomaly-detector) - Log Anomaly Detector.
- [Anomaly Detection in Prometheus Metrics](https://github.com/AICoE/prometheus-anomaly-detector) - Prototype for a Prometheus Anomaly Detector (PAD) which can be deployed on OpenShift. The PAD is a framework to deploy a metric prediction model to detect anomalies in prometheus metrics.
- [Prophet](https://facebook.github.io/prophet/) - Forecasting procedure implemented in R and Python. It is fast and provides completely automated forecasts that can be tuned by hand by data scientists and analysts.
- [Anomaly Detection Toolkit (ADTK)](https://adtk.readthedocs.io/en/stable/) - Python package for unsupervised / rule-based time series anomaly detection.
- [Chaos Genius](https://github.com/chaos-genius/chaos_genius) - ML powered analytics engine for anomaly/outlier detection and root cause analysis.
- [observability-mcp](https://github.com/ThoTischner/observability-mcp) - Cross-signal anomaly detection (z-score) over Prometheus metrics and Loki logs, exposed to AI agents through the Model Context Protocol. Pluggable connectors for additional backends, weighted health scoring, Web UI, and an ArtifactHub-listed Helm chart.
- [PySAD](https://github.com/selimfirat/pysad) - Python library for anomaly detection on streaming data, with online detectors that update one sample at a time.
- [OpenSRE.in](https://opensre.in/) - Open-source (Apache-2.0), self-hosted AI SRE agent that queries Prometheus, Grafana, Datadog, Elasticsearch, Loki, Jaeger and other backends to investigate incidents and recalls similar past investigations from memory.
- [Ruptura](https://github.com/benfradjselim/ruptura) - Open-source Kubernetes and OpenShift operator that predicts workload failures from Prometheus metrics, with a time-left window, evidence and blast radius, and routes them to Alertmanager.

## 11. LLM & AI Observability

As LLMs and AI agents become core to modern applications, observability for these systems has emerged as a discipline of its own. Unlike traditional APM, LLM observability focuses on __prompt tracing__, __token & cost tracking__, __evaluation & quality metrics__, and __agent workflow debugging__.

### Platforms

- [Langfuse](https://github.com/langfuse/langfuse) - Open source LLM engineering platform for observability, metrics, evals, prompt management and datasets. Integrates with OpenTelemetry, LangChain, OpenAI SDK, LiteLLM, and more.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) - Open-source AI observability platform for tracing, evaluation, datasets, experiments, prompt management and playground. Built on OpenTelemetry with Python and TypeScript support.
- [agent-watch](https://github.com/soul-sol/agent-watch) - POSIX shell monitor that classifies background Claude Code and Codex jobs from process, exit-code, and log-tail signals, with credential-free transport preflight.
- [agent-chain-doctor](https://github.com/elfovo/agent-chain-doctor) - Read-only utility for investigating missed or stalled scheduled AI-agent jobs from scheduler state and local logs, with a missed-run alarm.
- [Helicone](https://github.com/Helicone/helicone) - Open source LLM observability platform and AI Gateway. One line of code to monitor, evaluate, and experiment across 100+ providers.
- [Bifrost](https://github.com/maximhq/bifrost) - Go-native, OpenAI-compatible AI gateway with multi-provider routing, automatic failover, load balancing, and built-in logs, metrics, and tracing for LLM applications.
- [GoModel](https://github.com/ENTERPILOT/GoModel) - Self-hosted AI gateway in Go that exports OpenTelemetry traces and keeps per-request logs with token usage and cost.
- [AISIX](https://github.com/api7/aisix) - Self-hosted AI gateway that exports model request traces over OTLP and exposes Prometheus metrics.
- [OpenLIT](https://github.com/openlit/openlit) - OTel-native observability and evals for LLMs and GPUs.
- [Langtrace](https://github.com/Scale3-Labs/langtrace) - Open source OpenTelemetry-based observability for LLM applications.
- [Lookspan](https://github.com/JoniMartin27/lookspan) - Local-first observability for AI agents. One command (`npx lookspan`) runs a dashboard with traces, a timeline/waterfall view, cost tracking, replay & LLM-as-judge, and datasets. MCP-native, with OpenAI/Anthropic drop-ins and an OpenTelemetry receiver — all data stays on your machine.
- [Opik](https://github.com/comet-ml/opik) - Debug, evaluate, and monitor LLM applications, RAG systems, and agentic workflows with comprehensive tracing, automated evaluations, and production-ready dashboards.
- [Vobo](https://github.com/getbeton/vobo) - Open-source human review for AI output. Anchored comments and a hashed evidence chain. Self-hostable.
- [Laminar](https://github.com/lmnr-ai/lmnr) - Open-source observability and analytics platform purpose-built for AI agents. Built in Rust for performance.
- [Agenta](https://github.com/Agenta-AI/agenta) - Open-source LLMOps platform for prompt playground, prompt management, LLM evaluation, and observability.
- [Pydantic Logfire](https://github.com/pydantic/logfire) - AI observability platform for production LLM and agent systems. Built on OpenTelemetry with first-class Pydantic AI support.
- [Nika](https://github.com/supernovae-st/nika) - Workflow engine for AI where observability is built into the runtime: every run emits a typed event stream and a hash-chained, tamper-evident trace (`nika trace verify` · `nika trace show`), with static cost floors before the run and per-task cost rows after. Local-first, single Rust binary, AGPL.
- [Traccia](https://traccia.ai) - Open-source observability and governance platform for AI agents. Integrates with OpenAI Agents SDK, CrewAI, LangChain, Claude Code, and more.
- [Respan](https://www.respan.ai/) - Full-stack AI engineering platform for tracing agent workflows, evals with custom graders, prompt management, and an AI gateway routing 250+ models. Supports OTLP ingestion and framework integrations (OpenAI Agents SDK, Vercel AI, LangGraph, Mastra).
- [Seerlens](https://github.com/eladser/seerlens) - Local-first, .NET-first observability and evals for LLM apps. Live tracing, cost in dollars against a budget, CI-gateable evals, and agent/MCP tool-call scoring. Built on OpenTelemetry with .NET, Python and JS SDKs.
- [Heron](https://github.com/Netis/heron) - Passive, SDK-free observability for LLM and agent traffic. Reconstructs agent turns and service topology from post-TLS HTTP on the wire — no SDK and no proxy in the request path. Decodes OpenAI/Anthropic/Gemini, folds multi-leg proxy hops, auto-classifies vLLM/SGLang/Ollama backends. Single static binary with embedded console, Apache-2.0.
- [Voight](https://voight.xyz) - Real-time LLM observability platform. Drop-in SDK wrappers for OpenAI, Anthropic, Vercel AI SDK + hooks for Claude Code and Cursor capture prompts, tokens, cache reads, tool calls, cost, latency, and errors. OpenTelemetry-compatible via `otel: true` opt-in.
- [Latitude](https://github.com/latitude-dev/latitude-llm) - Open-source LLM observability and evaluation platform. Traces, monitors, and evaluates AI agents in production, clusters failures into issues, and generates evals from real-world failures. Built on OpenTelemetry with OpenInference and OpenLLMetry support.
- [OpenSpans](https://github.com/openspans/openspans) - Open-source router for AI agent traces. Receives OpenTelemetry spans once and delivers them to Langfuse, Braintrust, Datadog, LangSmith, S3 and other destinations, with sampling, filtering and PII redaction set per destination.
- [telemetry.dev](https://telemetry.dev) - OpenTelemetry-native observability for LLM and agent apps: per-span tokens, cost, latency, and errors from any OTLP exporter.
- [SourceryKit](https://github.com/ProvablyAI/sourcerykit) - Observability and governance for AI agent egress. Logs every outbound request and MCP handoff and verifies each against a source of truth with a zero-knowledge proof, blocking anything not on the trusted allow-list. Python SDK (source-available) with a hosted verification backend.
- [YYLO Benchmark](https://github.com/yylo-dev/yylo-benchmark) - Isolated evaluation layer for agent runs. Normalizes every case into one attempt contract, runs each candidate in a private fresh-repository workspace, and evaluates retained evidence with ordered deterministic and/or LLM profiles; workspace receipts, repository manifests, and terminals stay hash-linked, and records are immutable. Installs via npm as @yylo/benchmark.
- [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) - Record, replay and fork runs of coding agents (Claude Code, Codex, opencode, Qwen Code, Cursor and others). Captures below the harness at the process and socket boundary, so model traffic, shell exit codes, per-turn file changes and MCP JSON-RPC share one timeline. Replays a recording offline with the network off, or forks it from a checkpoint onto a different model. Node, Apache-2.0.
- [Vessel](https://github.com/spenceclark/Vessel) - Local-first reverse proxy for LLM traffic (Ollama, OpenAI-compatible, Anthropic Messages). Captures requests and responses byte-for-byte to local SQLite with full-text search, TTFT and token metrics, warnings for truncation, cold loads and fumbled tool calls, and replay across models. No SDK; single binary.
- [Rius](https://www.glassflow.ai/rius) - Managed OpenTelemetry-native observability for AI agents from GlassFlow. Traces LLM calls, tool calls and agent steps with cost per call, alerts on recurring errors, swallowed errors and tool loops, and traces Claude Code, Codex and Cursor sessions. Ingests plain OTLP and normalizes OpenTelemetry GenAI, OpenLLMetry, OpenInference and Vercel AI SDK spans. MIT SDKs (Python, TypeScript) with a hosted backend.
- [Speakeasy control plane](https://github.com/speakeasy-api/gram) - MCP gateway and agent observability platform with tool-call audit logs, identity-enriched telemetry, and OpenTelemetry ingestion and export.
- [MCPOp](https://github.com/jangtrinh/mcpop) - Stdio proxy for MCP servers that records JSON-RPC traffic to local SQLite and flags repeated failed tool calls, arguments that break the tool schema, and slow calls, with a localhost dashboard and replay of recorded calls. Single Go binary, source-available (PolyForm Shield 1.0.0).
- [realornoise](https://github.com/ajaysurya1221/agent-reliability-ci) - Local CLI that compares recent Claude Code and Codex session logs with earlier days on recorded measures such as reasoning tokens per response and failed file edits, reporting REAL DROP, NO DROP or CANNOT TELL. It does not prove a quality loss or identify its cause. Apache-2.0.
- [Agnost AI](https://agnost.ai/) - Managed, OpenTelemetry-native monitoring for AI agents in production: traces, conversation analysis, failure detection and fixes verified against past runs.
- [AiEnsured agentest](https://github.com/srpadmanabhuni/agentest) - Offline, deterministic evaluation runner for OpenTelemetry GenAI agent traces, A2A AgentCards, and MCP tool lists.
- [Uncoil](https://github.com/Uncoil-dev/Uncoil) - Tracing for AI agents: each run is one timeline of model calls, tool calls, retries, tokens and cost, with the first failed step marked. TypeScript and Python SDKs (MIT) and OTLP/HTTP ingest.
- [ctxflow.sh](https://ctxflow.sh/) - Context observability for AI agents and RAG pipelines: records the document, version, chunk and hash behind each retrieval and flags answers built on stale or deleted sources. OTLP/HTTP ingest; Apache-2.0 OpenTelemetry SDKs for Python, Node.js and PHP with a hosted backend.
- [traceroot](https://github.com/traceroot-ai/traceroot) - Open-source AI agent improvement and observability platform. Traces model and tool calls, flags failing production runs with detectors, and runs evals against datasets. Self-hostable.
- [obstack](https://github.com/ZiGudist/obstack) - Open-source observability for AI software. Joins API requests, agent steps, tool calls, LLM calls, logs and Kubernetes pods in one OpenTelemetry trace, with cost per request and an MCP server for coding agents. Self-hostable with Docker or Helm, AGPL-3.0.
- [Evidova](https://evidova.com/) - Managed monitoring for live AI agents: scores real conversations against your own rules and shows which rules failed and where. Workspaces by invitation.
- [LangWatch](https://github.com/langwatch/langwatch) - Open-source platform to trace, evaluate and test LLM apps and AI agents. Accepts traces from any OpenTelemetry library over OTLP/HTTP and can be self-hosted.

### Instrumentation & SDKs

- [OpenLLMetry](https://github.com/traceloop/openllmetry) - Open-source observability for LLM applications, based on OpenTelemetry.
- [MyScale Telemetry](https://github.com/myscale/myscale-telemetry) - Tool designed to enhance the observability of LLM applications by capturing trace data from LangChain-based applications and storing it in MyScaleDB or ClickHouse.
- [BrowserTrace](https://github.com/aaronlab/browsertrace) - Local-first trace viewer for AI browser-agent failures, capturing screenshots, URLs, actions, model I/O, status, errors, and public-safe HTML exports.
- [Cognipeer Observability](https://github.com/Cognipeer/cognipeer-observability) - Python and TypeScript packages that send traces, tool calls, token usage, cost and latency from agent frameworks such as LangChain, LangGraph and OpenAI Agents, and from OpenTelemetry-instrumented agents, to Cognipeer Console.
- [spantruth](https://github.com/Plexito-de/spantruth) - Checks whether LLM instrumentation reports the truth. A local fake provider serves OpenAI and Anthropic responses, including streams, prompt-cache hits, 429s and dropped connections, to OpenLLMetry, OpenInference and the OpenTelemetry GenAI instrumentation, and spantruth compares the token counts, models and errors on their spans, and whether each span ends, with what was sent. Apache-2.0.

### Cost & Usage Tracking

- [Aether](https://github.com/connectchiragg/aether) - Local observability TUI for Claude Code and Codex. Tracks context, cost, tokens, duration, tools, compactions, agents, code changes, and per-request input attribution from provider-local session files.
- [LLM Gateway](https://github.com/mnfst/llm-gateway) - Open-source LLM gateway for routing and managing LLM traffic.
- [onWatch](https://github.com/onllm-dev/onwatch) - Open-source Go CLI that tracks AI API quota usage across 7 providers. Background daemon with SQLite storage, Material Design 3 web dashboard, and zero telemetry.
- [burn0](https://github.com/burn0-dev/burn0) - Open-source Node.js cost observability with one import. Auto-detects and tracks per-request costs for 50+ services (LLMs, SaaS, databases) via HTTP interception. Sub-millisecond overhead, local-first with optional cloud dashboard.
- [agenttrace](https://github.com/luoyuctl/agenttrace) - TUI observability for AI coding agents. Tracks cost, tokens, tool failures, anomalies, health, and CI gates across Claude Code, Codex, Gemini CLI, Aider, and Cursor exports.
- [Preflight](https://github.com/newrelic-experimental/preflight) - Local-first observability for AI coding assistants. Captures every tool call (reads, edits, commands, searches), tracks USD cost per session/day/week and per model, scores efficiency, and detects anti-patterns (re-reads, blind edits, stuck loops) on a live local dashboard. Offline by default, Apache-2.0; optional New Relic backend for team rollups and alerting. Works with Claude Code, Cursor, Windsurf, Copilot, Zed, Continue.dev, and Amazon Q.
- [ax](https://github.com/Necmttn/ax) - Local telemetry for AI coding agents.
- [whatbroke](https://github.com/arthi-arumugam-git/whatbroke) - CLI that diffs an AI agent's behavior between two runs: dropped or added tool calls, changed arguments and outputs, cost and latency. Imports OTLP GenAI span exports, Langfuse and LangSmith dumps. npx-installable, MIT.
- [grafana-llmops-forge](https://github.com/alebgl77/grafana-llmops-forge) - CLI that generates AI/LLM observability dashboards from an existing Grafana, covering FinOps by provider, agents/RAG, and EU AI Act governance. Zero-dependency.
- [Reduce AI Costs](https://github.com/cheaper-inference/reduce-ai-costs) - Records OpenAI and Anthropic token usage locally, separating cache reads and writes from uncached input for cost comparisons with Cheaper Inference.
- [Weckr](https://github.com/Ghiles3232/weckr-sdks) - Cost and margin attribution per end customer rather than per session. SDK wrappers for OpenAI, Anthropic, Gemini and Kimi tag each call with a user id, feature and plan; cost is recomputed server-side from token counts and compared against that user's plan price, and per-plan caps block or downgrade a call before the provider bills for it. Prompts and responses are never transmitted. MIT SDKs (TypeScript, Python) with a hosted backend.
- [Caprock](https://github.com/dspv/caprock) - Local dashboard for Claude Code, Codex, OpenCode and Gemini CLI sessions. Shows live activity, token cost per repository and per model at API list prices, the 5-hour and weekly plan-limit windows, and alerts when a session repeats the same tool call; everything the agent wrote is searchable across sessions. Single Go binary with SQLite, loopback only, no telemetry, Apache-2.0.
- [giuggiai-meter](https://github.com/giuggiai/giuggiai-meter) - Python library that wraps OpenAI, Anthropic, Gemini and other SDK clients and records tokens and cost per project and agent in a local SQLite file. Budgets are checked before each call and can block it or switch to a cheaper model. Standard library only, MIT.

- [LLMBrake](https://github.com/llmbrake/llmbrake) - In-process TypeScript library that enforces a monthly USD budget per customer on OpenAI-compatible chat-completions calls (Anthropic via its OpenAI-compatible endpoint), downgrades to a cheaper model near the cap, and throws before the provider call at 100%.
- [Kaeso](https://github.com/logicplanes/kaeso) - MIT Rust self-hosted AI gateway with hard or soft budgets and request logs that record cost and timing.
- [Spend Brake](https://github.com/KIvanow/spend-brake) - Egress proxy that prices paid API calls before they leave and enforces hard dollar caps per org, key, agent, session and SKU, with Prometheus metrics and OpenTelemetry spans. Self-hostable with Docker Compose, Apache-2.0 core.

## 12. GPU Observability

As GPU workloads become central to AI/ML production systems, observability at the GPU level has emerged as a discipline of its own. Unlike traditional APM, GPU observability focuses on __CUDA tracing__, __causal chain analysis__ linking host kernel events to GPU latency, and __zero-config eBPF instrumentation__ for always-on production use.

- [Denpex Xid reference](https://denpex.com/xid) - NVIDIA Xid lookup and evidence checks for GPU incident investigation, with links to vendor guidance.
- [AI observability pack](https://github.com/lbarrosby/ai-observability-pack) - Grafana dashboards, Prometheus alerts and Zabbix templates for self-hosted AI inference: vLLM, SGLang, llama.cpp, TEI, Triton, NVIDIA DCGM, Volcano, KServe, Ray Serve, LiteLLM, Qdrant and Weaviate.
- [GPUFleet](https://github.com/stlin256/GPU-Fleet) - Self-hosted dashboard for multiple NVIDIA GPU hosts on Windows and Linux, with read-only agents, utilization, temperature, power and process metrics, offline buffering, and historical rollups. AGPL-3.0.
- [HomeLab Monitor](https://github.com/SikamikanikoBG/homelab-monitor) - Self-hosted dashboard that shows which Docker container is actually holding the GPU - per-container VRAM attribution, not just total utilization. Also covers host vitals, Docker health, systemd services, and multiple machines over SSH. MIT license.
- [NVIDIA DCGM Exporter](https://github.com/NVIDIA/dcgm-exporter) - Official NVIDIA Prometheus exporter for GPU metrics via DCGM. Kubernetes-native with Helm support, Grafana dashboards, per-process GPU metrics, MIG support, and TLS/auth.
- [nvidia_gpu_exporter](https://github.com/utkuozdemir/nvidia_gpu_exporter) - Lightweight Prometheus exporter for NVIDIA GPUs using nvidia-smi. No DCGM or C bindings required. Works on Linux and Windows with auto-discovered metric fields and Grafana dashboard.
- [nvitop](https://github.com/XuehaiPan/nvitop) - Interactive NVIDIA GPU process viewer with rich Python API. Ships nvitop-exporter for Prometheus metrics and Grafana dashboards, plus ResourceMetricCollector API for custom monitoring and ML framework callbacks.
- [NVTOP](https://github.com/Syllo/nvtop) - Task monitor for GPUs and accelerators, similar to htop. Multi-vendor support: NVIDIA, AMD, Intel, Apple, Huawei Ascend, Qualcomm Adreno and more.
- [piqc](https://github.com/paralleliq/piqc) - Model-aware GPU waste scanner for Kubernetes inference clusters. Detects tier misplacement, idle capacity, OOM risk, and CPU:GPU imbalance, each quantified in dollars. Read-only, deploys as a Kubernetes Job.

## 13. Service Mesh

Service mesh platforms with built-in telemetry, traffic control and observability features.

- [Istio](https://istio.io/latest/docs/concepts/observability/) - Generates detailed telemetry for all service communications within a mesh.
- [Kiali](https://www.kiali.io/) - Observability console for Istio with service mesh configuration capabilities. It helps you to understand the structure of your service mesh by inferring the topology, and also provides the health of your mesh.

## 14. Uptime

Tools for uptime, synthetic and status monitoring across websites, APIs and services.

- [API Status Check](https://apistatuscheck.com) - Free real-time status monitoring for 285 developer APIs across 29 categories, including AWS, Stripe, GitHub, and OpenAI. Track third-party API availability with alerts and status pages.
- [Checkmate](https://github.com/bluewave-labs/Checkmate) - Open-source, self-hosted tool to track server hardware, uptime, response times and incidents in real time.
- [Monitive](http://monitive.com) - Free for 1 service, checked every 10 minutes with unlimited email & twitter alerts.
- [OutageDeck](https://outagedeck.com) - Third-party cloud and SaaS status monitoring with incident history, dependency stack checks, alerts, and a keyless JSON API.
- [UptimeRobot](https://uptimerobot.com) - Free for 50 monitors, checked every 5 minutes.
- [Uptime Kuma](https://github.com/louislam/uptime-kuma) - Self-hosted uptime monitoring for HTTP(s), TCP, ping, DNS, push heartbeats and Docker containers, with status pages and notifications to 90+ services.
- [Uptimeify.io](https://uptimeify.io) - Website and API monitoring with global uptime checks, instant alerts, and hosted status pages.
- [Harness AI SRE](https://www.harness.io/products/ai-sre) - AI-driven incident triage, contextual insights and root cause analysis.
- [FlareWarden](https://flarewarden.com) - Uptime, content, dependency, and SSL monitoring with multi-region verification and status pages. Free plan includes 15 monitors, 5-minute checks, and 90 days of history.
- [Oh Dear](https://ohdear.app) - Uptime, performance, SSL certificate, broken link, and DNS monitoring, with hosted status pages.
- [Drumbeats](https://drumbeats.io) - Cron, heartbeat, and HTTP uptime monitoring for background jobs and services, with duration/hang alerts, concurrent-job correlation, incident management, and hosted status pages. Free for up to 50 monitors, 200K Beats/mo, no credit card. One curl ping instruments a job; no agent or SDK.
- [Hyperping](https://hyperping.com) - Uptime, API, cron, and server monitoring from 18 locations, with on-call scheduling, escalation policies, and hosted status pages.
- [Prismix](https://prismix.dev) - Real-time status monitoring and incident tracking for 75+ AI services (OpenAI, Anthropic, Cursor, Gemini). Free REST API at /api/v1/statuses, email/webhook alerts, 30-day uptime history.
- [sunwatch](https://sunwatch.sunfamily.xyz) - Crypto-paid uptime monitoring for side projects. 3 free monitors; extras are $1/monitor/month via USDC on Base. Webhook alerts on down/up state changes. Open source.
- [Merlonix](https://merlonix.com) - Uptime, SSL certificate, and DNS monitoring with white-label hosted status pages and a built-in MCP server for AI-agent access. Free plan includes 3 monitors, no credit card.
- [LastPing](https://lastping.dev) - Dead man's switch monitoring for cron jobs, CI/CD pipelines and AI agents. A job checks in with one HTTP request after it runs; an incident opens when it goes silent, stalls or fails, with alerts to email, Slack, Discord, Telegram and webhooks. Free for individuals; includes an MCP server and a Terraform provider.
- [Vivere](https://vivere.dev) - Heartbeat monitoring for cron jobs, scheduled automations and AI agents, with HTTP uptime checks and status pages. Free for up to 25 monitors.
- [exit1.dev](https://exit1.dev) - Uptime monitoring for websites, APIs and servers with live probe timings, SSL and domain expiry alerts, and status pages. Free for 50 monitors, checked every 5 minutes.
- [Visual Sentinel](https://visualsentinel.com) - Uptime, SSL, DNS history, performance and pixel-level visual monitoring in a real headless browser, with status pages and 10 alert channels including WhatsApp Business. Paid plans from $15/month.
- [Fettle](https://fettle.sh) - HTTP, SSL, ping, TCP, DNS and cron heartbeat monitoring from multiple regions, with hosted status pages, a REST API on every plan and an MCP server. Free plan includes 20 monitors with 3-minute checks from a region of your choice.
- [maintenant](https://maintenant.dev/) - Self-hosted monitoring for Docker, Swarm and Kubernetes covering container discovery, endpoint and TLS checks, cron heartbeats, logs, image updates and a status page, in a single Go binary.
- [SolidPing](https://solidping.io) - Open-source, self-hostable uptime monitoring with 40 check types, multi-region workers, private agents, status pages, incidents and on-call escalation. Single Go binary (AGPL-3.0).
- [gha-deadman](https://github.com/GeiserX/gha-deadman) - Dead-man's switch that runs on GitHub Actions, free on a public repository. Probes a URL on a schedule from outside your network and sends Telegram alerts when it goes down, reminders while it stays down, and one on recovery.
- [SiteWatch Action](https://github.com/linhchicot/sitewatch-action) - Zero-dependency GitHub Action that fails CI or a scheduled workflow when a public page returns the wrong status, loses expected text, changes content hash, or its TLS certificate nears expiry. MIT licensed.
- [Pingstack](https://pingstack.io) - Heartbeat monitoring for cron jobs and scheduled tasks, plus website, TCP, DNS, SSL certificate and domain expiry checks from multiple regions, with hosted status pages, a REST API and an MCP server. Free plan includes 15 checks at 5-minute intervals and 1 status page.
- [SiteWatcher](https://github.com/NikKurkov/sitewatcher) - Self-hosted website uptime and response-time monitoring with TLS certificate expiry, domain registration expiry, and public status pages.
- [WatchFor](https://watchfor.io/) - Uptime, API, SSL, DNS and cron heartbeat monitoring from 20 locations, Linux server monitoring through an open-source agent, on-call schedules and hosted status pages, with a REST API and an MCP server. Free plan includes 15 monitors.
- [Some Systems Operational](https://github.com/thumsl/somesystemsoperational) - Open source, self-hostable aggregator of the official status pages of 250+ cloud and SaaS providers, with 90-day incident history and a keyless JSON API.
- [12happy](https://www.12hpy.com/) - Hosted uptime and visual monitoring with status pages. Free for 50 uptime monitors, checked every 5 minutes; by default, failures are confirmed from a second location before alerting. Screenshot comparison is on paid plans.
- [Upwatchly Verify Deployment](https://github.com/upWatchly/verify-action) - GitHub Action that runs existing Upwatchly HTTP, TCP, ping and Playwright monitors after a deployment and fails the job when a check fails or returns no result. MIT licensed; requires an Upwatchly plan with REST API access.
- [Checkly](https://www.checklyhq.com/) - Synthetic monitoring for APIs and browsers with Playwright-based checks, defined as code.
- [Gatus](https://github.com/TwiN/gatus) - Self-hosted health dashboard with HTTP, TCP, ICMP, and DNS checks defined as code and multi-channel alerting.
- [NextReset](https://nextreset.ai/) - Independent, source-linked health and status tracker for AI services, including incident links and Codex reset history.
- [Beamfar](https://beamfar.com) - Uptime, SSL certificate, DNS and SEO-signal monitoring for websites from more than one region, where each incident lists what changed just before it, with status pages, a REST API and a read-only MCP server. Free for 1 website, checked every 5 minutes.
- [ZoneBI](https://zonebi.com/en/) - Checks domain expiry, DNS, SSL certificates, uptime and email authentication (SPF/DKIM/DMARC) for a domain, with alerts and status pages.

## 15. Observability Platforms

Platforms and services for application and infrastructure observability, grouped by deployment model.

### Self-hosted

- [DeepFlow](https://github.com/deepflowio/deepflow) - Implemented Zero Code data collection with eBPF for metrics, distributed tracing, request logs and function profiling, and is further integrated with SmartEncoding to achieve Full Stack correlation and efficient access to all observability data.
- [DataBuff](https://github.com/databufflabs/databuff) - Open-source AI-native OpenTelemetry APM with an LLM-powered multi-agent workspace for querying traces, service topology, RED metrics, and alerts in natural language.
- [coroot](https://coroot.com/) - Open-source eBPF-based observability tool that turns telemetry data into actionable insights, helping you identify and resolve application issues quickly.
- [robusta](https://home.robusta.dev/) - Unified Kubernetes  monitoring, observability, and operations.
- [Odigos](https://odigos.io/) - Production context platform for observability, security, and coding-agent workflows.
- [Zabbix](https://github.com/zabbix/zabbix) - Real-time monitoring of IT components and services, such as networks, servers, VMs, applications and the cloud.
- [Centreon](https://www.centreon.com/) - Business-aware and AIOps-ready IT Monitoring.
- [Pixie](https://docs.px.dev/) - Open source observability tool for Kubernetes applications. Pixie uses eBPF to automatically capture telemetry data without the need for manual instrumentation.
- [swagger-stats](https://swaggerstats.io/) - API Telemetry and APM.
- [Cloudprober](https://github.com/google/cloudprober) - An active monitoring software to detect failures before your customers do.
- [Hubble](https://github.com/cilium/hubble) - Network, Service & Security Observability for Kubernetes.
- [DeepOps](https://github.com/origin-brain/deepops) - Observe any stack, any service and any data using your preferred UI components.
- [SigNoz](https://github.com/SigNoz/signoz) - Monitor your applications and troubleshoot problems in your deployed applications, an open-source alternative to DataDog, New Relic, etc.
- [OpenObserve](https://github.com/openobserve/openobserve) - Open source observability platform for logs, metrics, traces and RUM, shipped as a single binary that stores data as Parquet on object storage.
- [SkyWalking](https://skywalking.apache.org/) - Application performance monitor tool for distributed systems, especially designed for microservices, cloud native and container-based (Docker, Kubernetes, Mesos) architectures.
- [Pinpoint](https://github.com/pinpoint-apm/pinpoint) - APM (Application Performance Management) tool for large-scale distributed systems written in Java / PHP/PYTHON.
- [Falcon Plus](https://github.com/open-falcon/falcon-plus) - An open-source and enterprise-level monitoring system.
- [Elastic APM](https://www.elastic.co/es/apm) - Application performance monitoring system built on the Elastic Stack.
- [Scouter](https://github.com/scouter-project/scouter) - Open source APM (Application Performance Management) tool.
- [Netdata](https://www.netdata.cloud/) - Full-stack observability built on OpenTelemetry traces, logs and per-second metrics, with anomaly detection and root cause analysis.
- [Stagemonitor](https://www.stagemonitor.org/) - An open source solution to application performance monitoring for java server applications.
- [Checkmk Server](https://checkmk.com/) - Monitor your entire hybrid IT infrastructure.
- [Icinga](https://icinga.com/) - The Icinga stack spans six core strengths that cover all aspects of monitoring.
- [Sentry](https://sentry.io/welcome/) - From error tracking to performance monitoring, developers can see what actually matters, solve quicker, and learn continuously about their applications - from the frontend to the backend.
- [Caliper APM](https://github.com/caliper-apm/caliper) - Self-hosted mobile monitoring for comparing crash rates and slow frames across Android and iOS releases.
- [GlitchTip](https://glitchtip.com/) - Open source, Sentry-compatible error tracking that can be self-hosted, with uptime monitoring.
- [Epure](https://github.com/epure-sh/epure) - Error tracking that keeps your Sentry SDK (change the DSN). Errors only, Rust + PostgreSQL, AGPL-3.0.
- [OpenFault](https://github.com/OpenFault/openfault) - Self-hosted, Sentry-compatible error tracker. One container, SQLite, MCP-first.
- [Nagios](https://www.nagios.com/) - Computer system, network and infrastructure monitoring software application.
- [Sensu](https://sensu.io/) - The Observability Pipeline that delivers monitoring as code on any cloud.
- [Kieker](https://kieker-monitoring.net/) - Monitoring, analysis and tool integration.
- [Soda Sql](https://github.com/sodadata/soda-sql) - Data profiling, testing, and monitoring for SQL accessible data.
- [rrweb](https://github.com/rrweb-io/rrweb) - Open-source session replay library that records the DOM and user interactions as a typed JSON event stream and replays them. Powers the session replay features of Sentry, PostHog, Amplitude, and Highlight.
- [App Health](https://github.com/sass-maker/app-health) - Privacy-first endpoint health for Node, Go, and OpenTelemetry services; projects only method, normalized route, status, duration, timestamp, and optional release into aggregate views.
- [Maple](https://maple.dev/) - OpenTelemetry-native observability platform for traces, logs, and metrics, backed by ClickHouse, with dashboards, alerting, error tracking, service maps, and an MCP server. Source-available under FSL-1.1-ALv2, and runs as a single local binary with an embedded ClickHouse.
- [Gotcha](https://github.com/OtezVikentiy/gotcha) - Self-hosted error tracking, distributed tracing, metrics, logs, profiling and uptime monitoring in a single Go binary on top of PostgreSQL and ClickHouse; accepts Sentry SDK and OTLP protocols. Apache-2.0.
- [Micromegas](https://github.com/madesroches/micromegas) - Unified observability stack for logs, metrics and traces: low-overhead instrumentation, OTLP ingestion to Parquet, SQL analytics via DataFusion and FlightSQL, and Grafana or notebook front ends.
- [Telemetry Tracker](https://github.com/Telemetry-Tracker/telemetry-tracker) - Open-source, self-hostable error tracker for side projects and small teams, with grouped errors, source maps and alerts.
- [Replayowl](https://github.com/replayowl/replayowl) - Open-source, self-hosted session replay that records DOM changes, masked input and console errors; the server runs as one Cloudflare Worker or one Node process and keeps recordings in your own S3-compatible bucket.
- [KittyTrace](https://kittytrace.com/) - Self-hosted error tracking that takes events from existing Sentry SDKs. Runs on your own Cloudflare account (Workers and D1) or on a Linux server with Docker, and has a CLI that lets coding agents read issues, events and stack traces. One-time license.
- [GenClass Runtime](https://github.com/genclass-dev/GenClass) - Open-source browser library that reports race conditions in web apps while they happen (stale responses landing over newer data, duplicate submits, failure storms), each with its evidence, using a small on-device model; report-only by default. Anonymous diagnostics are on by default on public hosts, off on localhost, and turned off with `telemetry: false`.
- [NexClipper](https://github.com/NexClipper) - Full stack visibility and intelligence for cloud native applications.
- [Geneos](https://www.itrsgroup.com/platform/geneos) - Real-time monitoring for all your environments in one platform.
- [Measure](https://measure.sh/) - Open-source mobile observability platform for monitoring and debugging crashes, ANRs, and performance issues across Android, iOS, Flutter, React Native, and Kotlin Multiplatform.

### SaaS

- [servicenow - Cloud Observability](https://www.servicenow.com/products/observability.html) - Gain AI-powered insights to detect and quickly respond to changes in cloud-native and monolithic applications.
- [BugSnag Distributed Tracing](https://www.bugsnag.com/distributed-tracing/) - Distributed tracing to inspect performance bottlenecks and errors across microservices.
- [Apica](https://www.apica.io/) - Telemetry pipeline for observability data that controls cost and scales for AI workloads.
- [Epsagon](https://github.com/epsagon) - Application Monitoring Built for Containers and Serverless.
- [Chronosphere](https://chronosphere.io/) - Scalable, reliable, and customizable monitoring solution built for cloud-native applications.
- [catchpoint](https://www.catchpoint.com/) - From the edge to the cloud, our proactive observability platform gives you the power to fix problems before your users notice.
- [Blue Matador](https://www.bluematador.com/) - Easiest and fastest way to monitor your cloud environments on the market.
- [Aternity](https://www.riverbed.com/products/application-performance-monitoring/) - Simplified high-definition APM visibility leveraging Real User Monitoring, Synthetic Monitoring, and OpenTelemetry, that is scalable, easy to use and deploy, and unifies insights across end users, applications, networks, and the cloud-native ecosystem.
- [SolarWinds Observability](https://www.solarwinds.com/solarwinds-observability) - Cloud, on-prem and hybrid observability with application and infrastructure monitoring.
- [Last9](https://last9.io/) - OpenTelemetry-native observability platform for APM, metrics, logs, and traces, built to handle high-cardinality telemetry at scale.
- [Dynatrace APM](https://www.dynatrace.com/platform/application-observability/) - Best-in-class APM from the category leader. Ensure application performance, innovate faster, collaborate efficiently, and deliver more value with dramatically less effort.
- [DataDog](https://www.datadoghq.com/) - Unified Monitoring For Metrics, Traces, & Logs.
- [Middleware](https://middleware.io/) - Full stack observability solution with real-time monitoring and diagnostics.
- [Honeycomb](https://www.honeycomb.io/) - Give all software engineering teams the observability they need to eliminate toil and delight their users.
- [NewRelic](https://newrelic.com/) - Complete view of your applications and operating environment.
- [AppDynamics](https://www.splunk.com/en_us/products/observability.html) - Business and application performance monitoring, now part of Splunk Observability.
- [Instrumental](https://www.expectedbehavior.com/products/instrumental/) - Real-time application and server monitoring.
- [Kamon apm](https://kamon.io/apm/) - Point and click to find the endpoints, database queries, and API calls that affect your user's experience.
- [ForgeOps](https://getforgeops.net/) - Hosted error tracking with issue grouping, request traces, uptime checks and alerting, plus MIT-licensed SDKs for 20 languages and platforms.
- [Sematext Cloud](https://sematext.com/) - Infrastructure, log and digital experience monitoring with service and log auto-discovery, website uptime, API and SSL certificate monitoring, status pages and scriptable multi-page user transaction monitoring. Basic plan is free.
- [TraceKit](https://tracekit.dev) - Lightweight APM combining distributed tracing, live breakpoints, and session replay. Built on OpenTelemetry with SDKs for 13+ languages (frontend to backend).
- [Apitally](https://apitally.io) - API monitoring, analytics, and request logging for REST APIs, with lightweight open-source SDKs for Python, Node.js, Go, .NET, and Java.
- [CoreDash](https://coredash.app) - Real user monitoring for Core Web Vitals (LCP, INP, CLS, TTFB, FCP) with element level attribution, phase breakdowns, LoAF data, and a built in MCP server for AI agents. EU hosted, GDPR compliant.
- [Muscula](https://muscula.com/) - Error tracking, centralized logging, uptime monitoring, and debugging platform with AI agent integration via Model Context Protocol (MCP) and CLI for modern applications and websites.
- [LogBrew](https://logbrew.co/en) - Hosted error tracking, logs, traces, and metrics with native OTLP ingest, errors grouped into issues linked to their traces and logs, alert rules, and a hosted MCP server for coding agents.
- [CronAlive](https://cronalive.com) - Cron job heartbeat monitoring with HTTP uptime checks verified from a second region and TLS expiry alerts. Free plan includes 10 checks, 5-minute intervals and 30 days of history.
- [BetterDB Monitor](https://betterdb.com) - Monitoring for Valkey, Redis, and Dragonfly, with Prometheus and OpenTelemetry (OTLP) metrics export and OTLP ingest.
- [DeadBro](https://www.deadbro.com/) - Hosted performance monitoring and error tracking for Ruby on Rails, with request traces, SQL timings and N+1 query detection. Free plan available.
- [servicepilot](https://www.servicepilot.com/en/) - Modern monitoring platform.
- [Instana](https://www.ibm.com/es-es/products/instana) - IBM® Instana® Observability is the gold standard of incident prevention with automated full-stack visibility, 1-second granularity and 3 seconds to notify.
- [Mackerel](https://ja.mackerel.io/) - A SaaS server monitoring service with an intuitive UI, optimized for the cloud era, that fosters a culture of team-based system monitoring/operation.
- [Grafana Cloud](https://grafana.com/products/cloud/?plcmt=nav-products-cta1&cta=cloud) - Composable observability platform, integrating metrics, traces and logs with Grafana.
- [Sysdig Prometheus](https://sysdig.com/products/monitor/) - Cloud scale monitoring solution with full Prometheus compatibility.
- [WhaTap](https://whatap.io/en/) - Provides an integrated monitoring service for DevOps that analyzes application performance issue running on Kubernetes in real time.
- [CloudWatch](https://aws.amazon.com/es/cloudwatch/) - Observability of your AWS resources and applications on AWS and on-premises.
- [Nuberio](https://www.nuberio.com/audit) - Free AWS CloudWatch alarm audit for small teams. Hygiene score out of 100, missing and noisy alarms across 18 AWS services (RDS, Lambda, ECS, ALB), with alarm classification and top fixes — read-only scan, no credentials required.
- [Google Cloud Monitoring](https://cloud.google.com/monitoring) - Gain visibility into the performance, availability, and health of your applications and infrastructure.
- [Azure Monitor](https://azure.microsoft.com/en-us/services/monitor/#overview) - Full observability into your applications, infrastructure, and network.
- [Guance](https://www.guance.com) - China local "All in one" observability platform, it can integrate any open source collecting method.
- [Alibaba Cloud Logs Service](https://www.alibabacloud.com/es/product/log-service) - Complete real-time data logging service that has been developed by Alibaba Group.
<!--lint ignore double-link-->
- [Graylog Cloud](https://www.graylog.org/) - Seamless log data collection, faster analysis, and the answers you need when you need them.
- [CrowdStrike Falcon LogScale](https://www.crowdstrike.com/en-us/platform/next-gen-siem/falcon-logscale/) - Log management and streaming observability at scale.
- [Mezmo](https://www.mezmo.com/) - Log management and telemetry pipeline platform.
- [loggly](https://www.loggly.com/) - See it all in one place. Dozens of log sources, no proprietary agents.
- [SentinelOne DataSet](https://www.sentinelone.com/dataset/) - Log analytics and observability at petabyte scale.
- [splunk](https://www.splunk.com/) - Extensible data platform powers unified security, full-stack observability and limitless custom applications.
- [sumo logic](https://www.sumologic.com/) - Reduce downtime with real-time alerting, dashboards, and machine-learning-powered analytics for all three types of telemetry — logs, metrics, and traces.
- [Tencent Cloud Log Service](https://cloud.tencent.com/product/cls) - Tencent is an internet service portal offering value-added internet, mobile, telecom, and online advertising services.
- [Last9 Metrics](https://last9.io/metrics/) - High-cardinality time series metrics platform.
- [Dash0](https://www.dash0.com/) - Modern OpenTelemetry Native Observability, built on CNCF Open Standards such as PromQL, Perses and OLTP with full cost control. Supports monitoring metrics, logs and traces. With dashboarding and alerting capabilities.
- [Uptrack](https://uptrack.app) - Uptime monitoring with 30-second checks on the free tier, consecutive-check alert confirmation (multi-region majority vote), hosted status pages, and a built-in MCP server for AI-agent-driven incident triage. HTTP, SSL, TCP, DNS, Ping, Heartbeat, and Cron monitors.
- [Rivana](https://rivana.io) - Storage-fleet monitoring for enterprise SSD/HDD fleets, tracking 10,000+ devices across thousands of hosts to surface latency and performance issues that generic monitoring and SMART alerts miss.
- [Yorker](https://yorkermonitoring.com) - OpenTelemetry-native synthetic monitoring. Runs HTTP, Playwright browser and MCP server checks and forwards each run as enriched OTLP (anomaly scoring, third-party attribution, W3C traceparent) to any OTel backend.
- [Monitorable](https://monitorable.io/) - Hosted Linux server monitoring built on OpenTelemetry. An open-source Collector-based agent sends host, Docker, systemd and SMART disk metrics over OTLP, with alerting in the service.
- [Axiom](https://axiom.co/) - Modern machine data platform for high-volume OpenTelemetry logs, traces, metrics and other event data. Petabyte-scale, schema-less ingest on a fully managed event store.
- [LogDrop](https://logdrop.io/) - Mobile and web observability platform. SDKs for iOS, Android, React Native, Flutter and web collect crashes, logs, network requests, device context and performance data from real users' devices, with APM, backend infrastructure monitoring, anomaly detection and an MCP server for AI assistants.
- [Waitcher](https://waitcher.dev/docs/) - Synthetic monitoring from your repository. HTTP, certificate, API and Playwright-based browser checks are declared in `waitcher.json` and deployed with a CLI, with screenshots, logs and traces kept for every run and hosted status pages. Free plan available.

### BYOC / Hybrid

- [Kloudfuse](https://www.kloudfuse.com/) - Single unified observability platform for metrics, events, logs and traces.
- [groundcover](https://www.groundcover.com/) - eBPF-based observability platform for Kubernetes with logs, metrics, traces, and APM; deployed entirely inside the user's own cloud (BYOC) for data residency.
- [Loglane](https://loglane.dev) - OpenTelemetry-native observability platform for logs, traces and metrics that runs on your own Cloudflare account (Workers, R2 and Analytics Engine), with alerts, dashboards, error tracking, a service map and an MCP server. MIT licensed.

## 16. Examples and Sandboxes

Runnable demos, labs and sandboxes for learning and testing observability stacks and tools.

- [My Observability Sandbox](https://github.com/adriannovegil/observability-sandbox) - Get up and running with Prometheus, Thanos, Grafana, and more using Docker and Docker Compose.
- [My Spring PetClinic Sample Application](https://github.com/adriannovegil/spring-petclinic-microservices-sre) - My fork of the official repository.
- [Grafana tns](https://github.com/grafana/tns) - Observability Demo App.
- [Node.js boilerplate app (JavaScript)](https://github.com/Olivr/app-node-js) - Docker and Kubernetes ready. Observability (logs, metrics, traces) included.
- [Spring PetClinic Sample Application](https://github.com/spring-petclinic/spring-petclinic-microservices) - Distributed version of the Spring PetClinic Sample Application built with Spring Cloud.
- [FastAPI with Observability](https://github.com/Blueswen/fastapi-observability) - Docker ready. Telemetry FastAPI application with three pillars of observability: Traces (Tempo), Metrics (Prometheus), Logs (Loki) on Grafana through OpenTelemetry and OpenMetrics. Using examplar for cross querying between traces, metrics and logs.
- [OpenChainBench](https://github.com/ChainBench/OpenChainBench) - Open benchmark stack for Blockchain RPC providers. Multi-region harnesses scrape live tx-landing, latency and finality metrics; Next.js front-end exposes the dashboards and the raw Prometheus data ([website](https://openchainbench.com)).
- [Forge](https://github.com/reliant-labs/forge) - Open-source Go + React framework and CLI with OpenTelemetry built in. `forge env up dev` starts a local OTel Collector, ClickHouse and HyperDX already receiving traces, metrics and logs, and `forge obs check` judges each deploy against its own telemetry.
- [Prod Forge Backend](https://github.com/prod-forge/backend) - NestJS reference API with a local Prometheus, Loki, Tempo and Grafana stack on Docker Compose, structured logs with trace IDs and a script that verifies the pipeline end to end.
- [SnowOps Labs](https://github.com/snowops-oss/snowopslabs) - Local Kubernetes lab with Prometheus, Grafana, Loki and Tempo installed, plus injected faults to diagnose from the metrics, logs and traces.
- [Observability in a Box (OIB)](https://github.com/matijazezelj/oib) - Docker Compose observability sandbox with Prometheus, Loki, Tempo, Alloy and Grafana, plus instrumented application examples.

## 17. Documentation

Books, papers, articles and talks for learning about observability and related practices.

### Books

- [The Three Pillars of Observability](https://learning.oreilly.com/library/view/distributed-systems-observability/9781492033431/ch04.html) - Chapter from Distributed Systems Observability on logs, metrics and traces.

### Papers

- [Dapper, a Large-Scale Distributed Systems Tracing Infrastructure](https://research.google/pubs/dapper-a-large-scale-distributed-systems-tracing-infrastructure/) - Google's foundational paper on distributed tracing and sampling.

### Articles

- [AIOps Platforms and Tools Compared](https://aiagentsearch.ai/aiops-platforms-and-tools.html) - Comparison of eight AIOps platforms on self-hosting, OpenTelemetry support, approval before automated remediation, MCP support, and billing.
- [OpenSearch, Loki, Quickwit and ClickHouse: Which Platform Should You Choose for Logs and Observability in 2026?](https://alexandre-vazquez.com/opensearch-loki-quickwit-clickhouse-observability-2026/) - Comparison of four log backends by storage and index model, full-text search, query latency, cost, Kubernetes and Grafana fit, and main operational risk, with guidance by team profile.
- [We Instrumented GitHub Actions](https://depot.dev/blog/we-instrumented-github-actions) - How Depot collects metrics and logs from GitHub Actions jobs with OpenTelemetry Collectors and stores them in ClickHouse.
- [Observing Lambda Durable Functions](https://depot.dev/blog/observing-lambda-durable-functions) - How to trace AWS Lambda durable functions with OpenTelemetry, covering replayed spans, startup time and grouping of durable steps.

### Talks & Videos

- [Observability 3 Ways](https://speakerdeck.com/adriancole/observability-3-ways-logging-metrics-and-tracing) - Adrian Cole's talk on logging, metrics and tracing.

## 18. References

Additional lists, repositories and reference material related to observability.

- [My Awesome SRE Repo ;-)](https://github.com/adriannovegil/awesome-sre)
- [My Awesome Chaos Engineering Repo ;-)](https://github.com/adriannovegil/awesome-chaos-engineering)
- [My Awesome Profiling Repo ;-)](https://github.com/adriannovegil/awesome-profiling)
- https://github.com/crazy-canux/awesome-monitoring
- https://github.com/Enapiuz/awesome-monitoring
- https://landscape.cncf.io/

## 19. License

This work is released under the CC0 1.0 Universal license.

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)

## 20. Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

Thank you!
