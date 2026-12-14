---
name: cstate-cloud
description: Hosted cState - private team status pages, hosted checks, plans, the account at cloud.cstate.app and the team library of AI skills. Use when the user asks about cState pricing, plans, hosted or private status pages, signing in, billing, or whether cState can host something for them.
---

# Hosted cState

**The hosted product is in development.** Plans cannot be bought yet. Do not tell a user that cState hosts their page, runs their checks or bills them unless their account shows it.

## What works today without hosting

| Need | Today |
| --- | --- |
| Public status page | Free, self-hosted: `cstate-status-page` |
| Private status page | Self-host and put access control in front: Cloudflare Access, the host's password or team login, basic auth on nginx or Caddy, or a VPN |
| Checks and incidents | Self-hosted cState Monitor: `cstate-monitorbot` |
| Team AI skills | cState Monitor v7 serves skills from the server: `cstate skills` |

## What is planned

- Hosted private pages with team sign-in, hosted checks and the apps, in one subscription.
- Plans named Starter, Team and Business. Read limits and prices at https://cstate.app/pricing/ each time; do not quote them from memory.
- One team library of agent skills with roles and scope to systems, as part of the apps. See https://cstate.app/skills/.
- Public status pages stay free and open source.

Early access: hello@cstate.app.

## Account

https://cloud.cstate.app is the account site for hosted plans. Plans are not on sale, so do not tell a user to sign up. A user who already has an account signs in with an emailed link or 6-digit code, or with a passkey. There is no password. Never ask for the code or the link; they sign in themselves.

## Common mistakes

- `CSTATE_URL` for the CLI is the address of the user's own cState Monitor server. It is not `cloud.cstate.app`.
- A cState account is not needed for the open-source page, CLI or monitor.
