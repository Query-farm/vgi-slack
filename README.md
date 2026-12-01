<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">VGI Slack Worker</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-slack/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-slack/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-slack/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-slack?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/slack/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-slack</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm/vgi) worker that brings the Slack Web API into DuckDB. Query
channels, users and history like tables, join them with your other data, and post
messages from a SQL pipeline. Written in TypeScript on
[`@query-farm/vgi`](https://github.com/Query-farm/vgi-typescript).

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/slack/">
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

ATTACH 'slack' AS slack (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-slack'
);

-- Check which workspace and bot the token is for
SELECT team, user, bot_id FROM slack.main.auth_info();

-- The ten largest channels the bot is in
SELECT name, num_members
FROM slack.main.channels()
WHERE is_member
ORDER BY num_members DESC
LIMIT 10;

-- Count public and private channels, including archived ones
SELECT is_private, count(*) AS channels
FROM slack.main.channels(exclude_archived := false)
GROUP BY is_private;
```

## Documentation

- **[Orchard: VGI Slack Worker](https://query.farm/products/orchard/connectors/slack/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/slack/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (worker subprocess + mock Slack API)
make test-sql                  # test/sql/*.test through Haybarn (stdio)
make test-sql TRANSPORT=http   # ...over HTTP (also: launch)
make verify-duckdb             # vgi-worker.json through stock DuckDB 2.0 (needs a verifier with attach_options)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
