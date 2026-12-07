# settle-demo
# Settle

Settle is an AI-powered freelance payment workflow built for SingHacks by Tenity's Ripple Track.

It explores how autonomous agents can select freelancers, lock payment before work begins, verify deliverables, and release payment automatically when agreed requirements are met.

## How It Works

1. The client agent receives a job and budget.
2. It evaluates available freelancers based on reliability and price.
3. An independent safeguard checks the decision against the spending limit.
4. The job payment is locked using XRPL escrow.
5. The agent pays a separate verification service through x402.
6. The verifier checks the submitted deliverable and payment transaction.
7. The escrow is released only if verification succeeds.

## Tech Stack

- Node.js
- Express
- `xrpl.js`
- XRPL Testnet
- x402
- JavaScript

## Repository Structure

- `agent/` — client agent and workflow orchestration
- `services/` — freelancer pool, verification service, and status server
- `samples/` — sample deliverables for successful and failed verification
- `wallets/` — Testnet wallet setup
- `public/` — demo/status interface

## How to Run

### 1. Install dependencies

```bash
npm install
