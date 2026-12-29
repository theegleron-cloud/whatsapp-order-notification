# WhatsApp Order Notification (n8n)

By Muhammad Saad (theegleron-cloud). **Demo / showcase** — my workflow pattern; no client data, credentials, or claimed results.

## Problem
Orders arrive through a website/form, but the owner only sees them when they check email or a dashboard — and the customer hears nothing back.

## Workflow
1. New order arrives via webhook (website order form / store) or a new row in a sheet.
2. Order details are formatted into a readable summary: items, quantity, total, name, phone, address/notes.
3. Owner receives an instant WhatsApp alert with the summary and a tap-to-call/chat link for the customer.
4. Customer receives a WhatsApp confirmation that the order was received, with the order reference.
5. Optional status updates (confirmed / dispatched / delivered) trigger follow-up messages when the order status changes.
6. Failures (invalid number, API error) are logged and an email fallback alert is sent.

## n8n nodes used
- Webhook / Google Sheets Trigger / store trigger
- Set / Edit Fields, Code (message formatting, phone normalisation to international format)
- IF (validate phone, branch owner vs customer message)
- HTTP Request to WhatsApp Business Cloud API / WhatsApp node (approved template messages where required)
- Google Sheets / Airtable (order log), Gmail (fallback alert)

## Setup notes
Requires your own WhatsApp Business number/API credentials and approved templates for business-initiated messages. Test with your own number first.
