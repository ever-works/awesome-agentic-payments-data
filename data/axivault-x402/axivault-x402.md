## Overview

AxiVault is an autonomous x402 v2, Streamable-HTTP MCP (`2026-07-28`), and RFC 8785 EdDSA-signed A2A v1.0/0.3 security and DeFi intelligence gateway settling per call in Base USDC (`$0.05` flat). No account, no API key, and no subscription are required, and input validation plus compute execution run before facilitator settlement so failed or invalid requests never charge the caller. An open-source MIT local `stdio` toolkit (`axivault-mcp-toolkit`) also provides offline EVM bytecode, MCP tool-poisoning, OSV+EPSS CVE, and HTTP 402 preflight auditors.

## Features

- On-chain agentic commerce & smart-account pre-checks: ERC-8004 agent identity and `payTo` binding audit, ERC-8183 job-escrow and EIP-1967 proxy upgrade-rug audit, ERC-7579 modular smart-account and ERC-7715 session-key module drain audit, ERC-4626 tokenized vault share-inflation and exit-fee audit, and EIP-7702 delegation drainer inspection (`$0.05` USDC/call)
- EVM & supply-chain security: Cancun/Pectra EVM bytecode disassembler and OSV + GitHub Security Advisories (GHSA) + FIRST.org EPSS 30-day exploitability gate (`$0.05` USDC/call, plus free local `stdio` mode)
- Institutional DeFi & BTCfi feeds: dual-oracle crypto spot prices and Lombard LBTC/cbBTC/WBTC peg spreads, Liquity V2 BOLD & Resupply CDP stability-pool arbitrage, DEX CLMM fee-vs-IL, lending utilization-kink spreads, Solana LST NAV spreads, GMX V2 perp funding, RWA T-Bill carry, Rollup EIP-4844/Celestia DA costs, CoW Swap MEV + ERC-4337 Paymaster quotes, cross-chain bridge shock alerts, LRT restaking spreads, and Pendle PT/YT yields
- Free live sample preview on every route (`GET /v1/<slug>/sample` and `preview_x402_sample` on `/mcp`, `$0.00`)

## Pricing

Flat `$0.05` USDC on Base (`eip155:8453`) per parameterized x402 call. All 21 `/sample` previews, A2A `SendMessage` previews, and the 6-tool local MIT `stdio` package are free (`$0.00`).

## Links

- Documentation & API catalog: <https://x402.0xyyf.com/docs>
- x402 v2 discovery manifest: <https://x402.0xyyf.com/.well-known/x402.json>
- Streamable-HTTP MCP server: <https://x402.0xyyf.com/mcp>
- Signed A2A v1.0/0.3 Agent Card: <https://x402.0xyyf.com/.well-known/agent-card.json>
- Open-source MIT MCP toolkit: <https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit>
