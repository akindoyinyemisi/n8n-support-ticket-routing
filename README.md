# n8n Support Ticket Routing Automation

An automated support ticket routing workflow built with n8n to classify and route incoming tickets based on priority and category.

## Project Overview

This project demonstrates how support tickets can be automatically routed to the appropriate team using conditional and multi-path workflow logic.

The workflow evaluates ticket priority using an IF node and ticket category using a Switch node. A fallback route ensures that unmatched tickets are sent for manual review.

## Workflow Logic

### 1. Ticket Data
The workflow receives ticket information including priority and category.

### 2. Priority Routing — IF Node
The IF node evaluates the ticket priority:

- Urgent → On-Call Agent
- Other tickets → Normal Queue

### 3. Category Routing — Switch Node
The Switch node routes tickets according to category:

- Billing → Billing Team
- Tech Support → Tech Support Team
- General → General Support Team
- HR → HR Team
- Partnerships → Partnerships Team
- Fallback → Manual Review

### 4. Fallback Handling
Tickets that do not match any defined category are automatically routed to Manual Review, preventing tickets from being lost or left unhandled.

## Tools Used

- n8n
- IF Node
- Switch Node
- Conditional Logic
- Workflow Automation

## Skills Demonstrated

- Support process automation
- Conditional workflow logic
- Multi-path routing
- IF and Switch node configuration
- Fallback routing
- Workflow testing and debugging
- n8n workflow design

## Repository Contents

- `Support Ticket Routing.json` — Exported n8n workflow that can be imported into n8n.

## Example Use Case

An urgent support ticket is routed to the On-Call Agent based on its priority. Tickets are also classified by category and directed to the appropriate support team, while unmatched categories are sent to Manual Review.

## Author

Yemisi Blessing Akindoyin
