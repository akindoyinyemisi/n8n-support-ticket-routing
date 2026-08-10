# n8n Support Ticket Routing Workflow

This project demonstrates a support ticket routing workflow built with n8n.

## Purpose

The workflow automatically routes incoming support tickets based on their priority and category.

## Workflow Logic

### IF Node
The IF node checks the ticket priority:

- Urgent → On-Call Agent
- Normal → Normal Queue

### Switch Node
The Switch node routes tickets according to their category:

- Billing → Billing Team
- Tech Support → Tech Support Team
- General → General Support Team
- HR → HR Team
- Partnerships → Partnerships Team
- Fallback → Manual Review

## Key Concepts Demonstrated

- IF Nodes
- Switch Nodes
- AND/OR conditional logic
- Fallback routing
- Workflow testing and debugging

## Tool Used

n8n
