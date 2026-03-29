# n8n AI Ticket Triage

![Status](https://img.shields.io/badge/status-public--safe-blue)
![Workflow](https://img.shields.io/badge/orchestrator-n8n-ef6d5a)
![LLM](https://img.shields.io/badge/llm-OpenRouter-4f46e5)
![Database](https://img.shields.io/badge/database-Supabase-16a34a)

Automated ticket intake and triage workflow built with n8n, OpenRouter, and Supabase, then deployed for webhook-based usage on Azure Container Instances.

## Overview

This project receives an inbound support message, classifies it with an LLM, normalizes the response into a strict JSON shape, and stores the triaged record in Supabase for downstream operations.

## Problem Statement

Support and internal operations teams often receive free-form requests that still need to be categorized, prioritized, summarized, and routed before anyone can act on them. This workflow reduces that manual triage step by turning unstructured text into structured ticket metadata in a single webhook-driven flow.

## Architecture

```mermaid
flowchart LR
    A[Client or App] --> B[n8n Webhook]
    B --> C[OpenRouter Chat Completion]
    C --> D[Parse AI Output]
    D --> E[Supabase REST API]
    E --> F[(tickets table)]
```

More detail: see [docs/architecture.md](/mnt/hdd/Job%20Switch/Projects/ai-ticket-triage-demo/docs/architecture.md).

## Workflow Steps

1. A client sends a `POST` request to the n8n webhook with a message payload.
2. n8n forwards the message to OpenRouter for structured ticket triage.
3. The model returns JSON containing `intent`, `sentiment`, `urgency`, `summary`, and `escalation_required`.
4. A code node extracts and validates the JSON payload.
5. The workflow writes the structured ticket record to Supabase.

## Tech Stack

- n8n for orchestration and webhook handling
- OpenRouter for LLM inference
- Supabase REST API for persistence
- Azure Container Instances for deployment
- JSON-based workflow export for portability and review

## Sample Input / Output

Example request:

```json
{
  "message": "My invoice is wrong and I need this fixed before today ends."
}
```

Example structured output produced by the workflow:

```json
{
  "input_text": "My invoice is wrong and I need this fixed before today ends.",
  "intent": "billing_issue",
  "sentiment": "negative",
  "urgency": "high",
  "summary": "Customer reports an invoice issue that needs same-day attention.",
  "escalation_required": true,
  "status": "new"
}
```

More examples: see [docs/sample-requests.md](/mnt/hdd/Job%20Switch/Projects/ai-ticket-triage-demo/docs/sample-requests.md).

## Deployment Summary

- Workflow deployed as an n8n-based webhook service on Azure Container Instances
- LLM calls routed through OpenRouter
- Structured results persisted to a Supabase table
- Public repository includes a sanitized workflow export only

## Repository Notes

- `workflow.public.json` is the GitHub-safe export for review and sharing.
- `workflow.json` is kept as a local private copy and is gitignored.
- The original exported file name from n8n was preserved locally as `My workflow(1).json`.

## Screenshots

Add screenshots in the [screenshots/README.md](/mnt/hdd/Job%20Switch/Projects/ai-ticket-triage-demo/screenshots/README.md) locations for:

- n8n workflow canvas
- webhook test execution
- Supabase table view
- deployment or endpoint verification

## Demo

- Public demo endpoint: add a safe public webhook URL if you decide to expose one
- Short walkthrough video: add a Loom or screen recording link here

## Future Improvements

- Add schema validation and fallback handling for malformed model output
- Add retry and dead-letter handling for persistence failures
- Add confidence scoring and routing rules by ticket type
- Add Slack, email, or incident-management notifications for escalations
- Move secrets fully into n8n credentials or environment variables

## Suggested Repository Name

`n8n-ai-ticket-triage`
