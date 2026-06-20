# Internal AI Ops Dashboard

A single internal command center for running a small business, with Claude wired in through a secure server side proxy so the team can use AI without any key ever touching the browser.

> **Status:** Built and in daily internal use. Private by design because it runs live operations. This repo documents the architecture and the security decisions, not the code.

## The problem

Running operations across a CRM, a dozen browser tabs, and a handful of AI tools means context lives everywhere and nowhere. I wanted one page the team opens in the morning: the numbers that matter, the queues that need action, and an AI assistant that already knows the business, without paying for and stitching together five separate SaaS tools.

The catch: the fast way to add AI to a web app is to call the model API straight from the browser. That ships your API key to every visitor. It is one of the most common ways small teams leak credentials.

## The approach

A static front end with a serverless function layer that holds all secrets and proxies every AI call.

- The browser never sees an API key. It calls our own endpoint.
- A serverless function injects the key server side, calls Claude, and returns the response.
- The dashboard surfaces live operational metrics and work queues in one view.
- An assistant panel runs prompts with business context preloaded, for drafting and triage.

## Architecture

```mermaid
flowchart LR
    A[Static dashboard in browser] -->|fetch, no secrets| B[Serverless function proxy]
    B -->|key injected server side| C[Claude API]
    C --> B --> A
    B --> D[CRM and data sources]
    E[Security headers and CSP] --- A
```

## Key decisions

- **Secrets never reach the client.** Everything sensitive lives in the serverless layer and in environment variables, never in shipped JavaScript. An earlier version called the model from the browser. Catching and fixing that is what drove this redesign.
- **Rotate anything the browser ever saw.** A key that was once client side is treated as compromised and rotated, not just hidden.
- **Static front end, serverless back.** Cheap, fast, and almost nothing to maintain. Deployed on a managed pages platform with security headers and a content security policy.
- **One page, not five tools.** Consolidating the metrics and queues the team actually uses beat paying for overlapping SaaS.

## What this demonstrates

- Practical API security: proxying model calls, keeping secrets server side, treating exposed credentials as burned.
- Shipping a useful internal tool on a lean serverless stack.
- Building AI into a product responsibly instead of bolting it onto the front end.

## Scope and what is omitted

Source, configuration, business data, and all credentials are intentionally not here. The working version lives in a private repository. This document is the architecture and the reasoning, which is the transferable part.

## About

Built by Luke Fitzgibbon, co-founder of Close Concierge. I build internal tools and automation that give a small team leverage, and I care about doing it without leaking secrets.

- Website: [thecloseconcierge.com](https://thecloseconcierge.com)
- More work: [github.com/fitzoutreach](https://github.com/fitzoutreach)
