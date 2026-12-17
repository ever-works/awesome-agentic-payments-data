## Overview

korean-romanize converts Korean (Hangul) text such as addresses, place names, menus and signage to the official Revised Romanization of Korean (2000). It runs on Cloudflare Pages as a free HTTP API, a remote MCP server and an x402 pay-per-call endpoint, so an AI agent can call it with or without paying per request.

## Features

- Free HTTP API: `POST https://korean-romanize.pages.dev/` with `{"task":"<Korean text>"}`
- Remote MCP server (Streamable HTTP, no API key) with one tool, `romanize`
- x402 v2 paid endpoint `/x402/romanize`, exact scheme on Base USDC
- x402 discovery document at `/.well-known/x402`
- Rule-based: liaison, nasal assimilation, coda neutralization and road-name suffixes (-ro, -gil, -daero)

## Pricing

The HTTP API and MCP server are free with no sign-up. The x402 endpoint costs 0.002 USDC per call on Base. The code is open source under the MIT license.

## Links

- Website: <https://korean-romanize.pages.dev/home>
- Remote MCP: <https://korean-romanize.pages.dev/mcp>
- x402 discovery: <https://korean-romanize.pages.dev/.well-known/x402>
- Source code: <https://github.com/GeunwooH/korean-romanize>
