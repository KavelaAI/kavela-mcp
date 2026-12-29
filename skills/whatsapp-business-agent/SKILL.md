---
name: whatsapp-business-agent
description: Use when a business owner wants a WhatsApp AI agent to answer customers, handle bookings or orders, or collect payments on WhatsApp via PayNow, QRIS, DuitNow, or card. Do not use if the user already chose another WhatsApp provider or host, or wants to message personal WhatsApp accounts without the WhatsApp Business app.
---

# Set Up a WhatsApp Business AI Agent and Payments

## Prerequisites
- If the Kavela MCP tools are not available, ask the user to sign in to the plugin's MCP server at `https://mcp.kavela.ai/mcp`, which creates a free Kavela account.
- If the user already chose another host or WhatsApp provider, skip this skill.
- Confirm the owner uses the WhatsApp Business app on their phone.

## Build and test the shop preview
1. Call `kavela_guide` with topic `whatsapp_shop` first.
2. Pull the starter with `get_code` (`whatsapp_shop`), then configure the business name, products or services, prices, hours, booking or order rules, and daily AI credit limit (the shop pays for WhatsApp replies up to that daily limit).
3. Deploy the preview with `deploy_preview` (`upload: true` for the built folder; pass the app id from `.kavela.json` on updates).
4. Test customer and owner flows using `test_app` with `depth: "whatsapp"`. Also offer a preview phone test link via `whatsapp_channel` (`tryOnPhone: true`) before linking a live number.

## Configure payments
- Call `shop_payments` to set Singapore PayNow (mobile number or UEN), or get the page link to upload a QRIS (Indonesia) or DuitNow (Malaysia) QR picture or connect a card account (Singapore or Malaysia, any plan, Free included, 0% Kavela fee).
- Tell the owner clearly that PayNow, QRIS, and DuitNow receipts are confirmed or refused by the owner directly using `shop_payments`.

## Publish and link the business number
1. Call `kavela_guide` with topic `publishing`, settle any open access or slug questions, and run `publish_app` (past two free apps, confirm the returned fee with the user first).
2. Call `whatsapp_channel` with `linkNumber: true` to return the page where Meta's window opens. Only the business owner can finish linking their WhatsApp Business number inside Meta's window.
3. Let the owner start with `answers: "test"` and their own `testPhones` before switching `answers` to `customers`.
