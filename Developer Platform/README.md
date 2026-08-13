# Developer Platform

This directory is part of the **[Notion Workspace Blueprint](https://github.com/andyleimc-source/notion-workspace-blueprint)**.

## Overview
`Developer Platform` provides an enterprise-grade operational foundation.

## Subdirectories & Modules

- **`MCP/`**: Model Context Protocol (MCP) server definitions, tools, resources, and stdio/SSE configs.
- **`Workers/`**: Cloudflare Workers and serverless functions automating Notion database events.
- **`API/`**: Notion REST API SDK patterns, pagination utilities, and rate-limiting middleware.
- **`ntn CLI/`**: Command-line tool configurations and shell aliases for fast workspace ops.
- **`Webhooks/`**: Payload schemas and listeners for page creation, property updates, and comment events.
- **`Syncs/`**: Two-way synchronization pipelines with PostgreSQL, MySQL, and Snowflake.
- **`Agent tools/`**: LLM function calling schemas and tool wrappers targeting Notion endpoints.
- **`Developer Portal/`**: Internal developer hub, token governance, and OpenAPI schema exports.
- **`External Agents API/`**: Headless API access gateways for autonomous agent swarms.
