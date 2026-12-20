## Overview

PC Place rents always-on Linux cloud computers to AI agents: full KVM virtual machines with a desktop and Chrome, SSH, and an API to run commands and move files. An agent can pay for its own PC over MPP (Machine Payments Protocol): `POST https://api.pc.place/v1/credit` answers `402` with a `Payment` challenge (`method="stripe"`, `intent="charge"`), the agent pays it with a card or Link through a Stripe Shared Payment Token, and gets back the API token of a new prepaid account. No card page, signup or person is needed. PCs then bill by the minute from the credit.

## Features

- MPP `402` challenge on `POST /v1/credit`; a retry with the same credential never charges twice
- Pay with a card or Link (Stripe Shared Payment Token), e.g. `npx @stripe/link-cli mpp pay https://api.pc.place/v1/credit -X POST -d '{"amount":"10"}'`
- New prepaid account and `api_token` in one paid request; top-ups with the same endpoint
- Full Linux VMs with a desktop and Chrome a person can watch and take over
- Pause keeps memory and disk; a paused PC pays only for storage
- E2B, Daytona, Vercel Sandbox and Modal SDKs work against it
- `x-payment-info` in the OpenAPI spec; llms.txt and an agent skill

## Pricing

- Credit in $2, $5, $10, $25, $50 or $100 payments; credit doesn't expire, unused credit is refunded on request
- PCs by the minute, capped per month: 1 GB RAM $2, 4 GB $8, 8 GB RAM / 2 vCPU / 50 GB disk $15
- Up to 3 PCs, 16 GB RAM and $200 of credit per prepaid account

## Deployment

Cloud-hosted at api.pc.place.

## Integrations

- MPP (Machine Payments Protocol), Stripe Shared Payment Tokens (card, Link)
- REST API, OpenAPI: https://pc.place/openapi.json
- llms.txt: https://pc.place/llms.txt
- Docs: https://pc.place/docs/agents.md
- Agent skill: https://pc.place/skills/pc-place/SKILL.md
- Terms: https://pc.place/terms#prepaid-credit
