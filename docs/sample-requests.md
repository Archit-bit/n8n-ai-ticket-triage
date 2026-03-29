# Sample Requests

## Webhook Request Example

Replace the placeholder URL with your deployed public webhook endpoint.

```bash
curl -X POST "https://YOUR_N8N_PUBLIC_WEBHOOK_URL/webhook/ticket-intake" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "The customer portal is down for multiple users and support needs an update."
  }'
```

## Example Ticket Messages

### Billing

Input:

```json
{
  "message": "I was charged twice for my subscription and need a refund."
}
```

Example structured record:

```json
{
  "input_text": "I was charged twice for my subscription and need a refund.",
  "intent": "billing_issue",
  "sentiment": "negative",
  "urgency": "medium",
  "summary": "Customer reports a duplicate subscription charge and requests a refund.",
  "escalation_required": false,
  "status": "new"
}
```

### Access Issue

Input:

```json
{
  "message": "I cannot log in after resetting my password and I need access before the meeting."
}
```

Example structured record:

```json
{
  "input_text": "I cannot log in after resetting my password and I need access before the meeting.",
  "intent": "access_issue",
  "sentiment": "negative",
  "urgency": "high",
  "summary": "User cannot regain account access and needs urgent support before a meeting.",
  "escalation_required": true,
  "status": "new"
}
```

### General Product Question

Input:

```json
{
  "message": "Can someone explain how to export my reports to CSV?"
}
```

Example structured record:

```json
{
  "input_text": "Can someone explain how to export my reports to CSV?",
  "intent": "product_question",
  "sentiment": "neutral",
  "urgency": "low",
  "summary": "User asks how to export reports in CSV format.",
  "escalation_required": false,
  "status": "new"
}
```
