<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Datadog Metrics, Logs, Traces, Monitors and Incidents in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-datadog/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-datadog/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-datadog/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-datadog?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/datadog/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-datadog</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

[Datadog](https://www.datadoghq.com) as SQL, read-only, on every Datadog site. Run metric queries and
get long rows `(metric, tags, ts, value)`; search logs, APM spans, events and the audit trail with your
`WHERE` clause translated into Datadog search syntax; let Datadog compute log and span analytics; and
list monitors, downtimes, SLOs, incidents, dashboards, synthetic tests, hosts, users, teams, roles, the
service catalog and usage metering as tables.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/datadog/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'datadog' AS datadog (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-datadog@v0.2.0 vgi-datadog-worker'
);

-- Metric names by namespace
SELECT split_part(metric, '.', 1) AS namespace, count(*) AS metrics
FROM datadog.main.metrics
GROUP BY namespace
ORDER BY metrics DESC;

-- Average CPU per production host over one hour
SELECT tags['host'] AS host, avg(value) AS avg_cpu
FROM datadog.main.metrics_query(
  'avg:system.cpu.user{env:prod} by {host}',
  TIMESTAMPTZ '2026-11-01 00:00:00+00',
  TIMESTAMPTZ '2026-11-01 01:00:00+00'
)
GROUP BY host
ORDER BY avg_cpu DESC;

-- Type and unit of one metric
SELECT type, unit, per_unit
FROM datadog.main.metric_metadata('system.net.bytes_rcvd');
```

## Credentials

Create an API key and an application key (Organization settings → API keys / Application keys), then
a DuckDB secret **after** `ATTACH`:

```sql
-- US1 (datadoghq.com) is the default site
CREATE SECRET dd (TYPE datadog, API_KEY '...', APP_KEY '...');

-- Any other site
CREATE SECRET dd (TYPE datadog, API_KEY '...', APP_KEY '...', SITE 'datadoghq.eu');
```

| Field | Required | Meaning |
|---|---|---|
| `API_KEY` | yes | Sent as `DD-API-KEY`. Redacted in `duckdb_secrets()`. |
| `APP_KEY` | yes | Sent as `DD-APPLICATION-KEY`. Scope it to read permissions. Redacted. |
| `SITE` | no | `datadoghq.com` (US1, default), `us3.datadoghq.com`, `us5.datadoghq.com`, `datadoghq.eu`, `ap1.datadoghq.com`, `ap2.datadoghq.com` or `ddog-gov.com`. Aliases: `us1`, `us3`, `us5`, `eu`, `ap1`, `ap2`, `gov`. Picks the API origin (`https://api.<site>`) and the app origin used in `url` columns. |
| `BASE_URL` | no | Override the API origin: a proxy, or a local fixture server in tests. |
| `PAGE_SIZE` | no | Rows per page on search endpoints, 1–1000 (default 1000). List endpoints cap it at their own maximum. |
| `TIMEOUT` | no | Per-request timeout in seconds (default 60). |

Suggested application-key scopes: `metrics_read`, `timeseries_query`, `logs_read_data`, `logs_read_index_data`,
`apm_read`, `events_read`, `audit_logs_read`, `monitors_read`, `monitors_downtime`, `slos_read`,
`incident_read`, `dashboards_read`, `synthetics_read`, `hosts_read`, `user_access_read`, `teams_read`,
`apm_service_catalog_read`, `usage_read`. The worker never calls a write endpoint.

Keys are read from the secret on every call. They never enter table-function state, logs or query
text.

## Documentation

- **[Orchard: Query Datadog Metrics, Logs, Traces, Monitors and Incidents](https://query.farm/products/orchard/connectors/datadog/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/datadog/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check                      # ruff, mypy, pydoclint, pytest, SQL over stdio/launch/http, vgi-lint
make test-sql TRANSPORT=stdio   # one transport
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
