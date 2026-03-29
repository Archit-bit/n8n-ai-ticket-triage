# Architecture

## Purpose

This workflow turns a free-form inbound support message into a structured ticket record that can be stored, reviewed, and routed.

## Components

- Webhook: accepts inbound `POST` requests from a client, form, or service
- OpenRouter request node: sends the message to an LLM with a strict JSON-output prompt
- Parse node: extracts the JSON object from the model response and normalizes fields
- Supabase request node: writes the final ticket payload into the `tickets` table
- Azure Container Instances: hosts the running n8n deployment

## Data Flow

```mermaid
flowchart TD
    A[Inbound POST request] --> B[Webhook node]
    B --> C[HTTP Request to OpenRouter]
    C --> D[Parse AI Output code node]
    D --> E[HTTP Request to Supabase]
    E --> F[(tickets table)]
```

## Request Shape

The workflow expects a request body containing:

```json
{
  "message": "string"
}
```

## Output Shape

The workflow constructs a record with:

```json
{
  "input_text": "string",
  "intent": "string | null",
  "sentiment": "positive | neutral | negative | null",
  "urgency": "low | medium | high | null",
  "summary": "string | null",
  "escalation_required": true,
  "status": "new"
}
```

## Security Considerations

- The original export included embedded secrets and must remain private.
- The public repo should only expose `workflow.public.json`.
- Public documentation should avoid internal editor URLs and private execution endpoints.
- Credentials should ideally be moved into n8n credentials or environment-backed configuration before reuse.
