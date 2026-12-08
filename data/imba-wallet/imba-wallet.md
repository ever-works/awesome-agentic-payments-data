## Overview

IMBA Wallet Agent API & MCP enables autonomous AI agents to issue 3-D Secure virtual Visa/Mastercard cards (Apple Pay & Google Pay compatible), activate 150+ country Travel eSIMs, and purchase ~20,000 global digital gift cards inside strict prepaid spend limits.

## Features

- Keyless hosted Streamable HTTP docs MCP (`https://imbawallet.com/mcp/docs`, `com.imbawallet/agent-docs`)
- Ed25519-signed prepaid spend-only MCP (`https://imbawallet.com/mcp/spend`, `com.imbawallet/agent`)
- Zero crypto-withdrawal endpoints by architectural design (bounded blast radius)
- OpenAPI 3.0.3 (`https://imbawallet.com/openapi/agent.json`), `llms.txt`, and cross-IDE Agent Skill (`npx skills add IMBAwallet/agent-mcp --skill imba-agent`)
- MIT-licensed repository (`https://github.com/IMBAwallet/agent-mcp`)

## Pricing

- Free keyless documentation MCP and OpenAPI discovery; pay-as-you-go prepaid spend balance funded via USDT (TRC-20/TON), TON, or BTC

## Deployment

Cloud-hosted MCP and REST API at imbawallet.com; MIT open-source MCP packages via npm (`@imba_wallet/agent-mcp-docs`) and GitHub.

## Integrations

- Model Context Protocol (MCP) — Claude Code, Cursor, Codex, Windsurf, Cline
- OpenAPI 3.0.3 & Ed25519 request signing
- Virtual Visa/Mastercard (Apple Pay, Google Pay, 3-D Secure), Travel eSIM (150+ countries), 20,000+ digital gift cards
