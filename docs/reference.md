# N-Genius (Network International) integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `ngenius`
- Class: `Modules\PaymentGateways\Ngenius\NgeniusGateway`
- Installed path: `modules/payment-gateways/ngenius/NgeniusGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `api_key` (password), required — API Key. Service account API key from Settings > Integrations > Service Accounts.
- `outlet_ref` (text), required — Outlet Reference
- `action` (select) — Payment action
- `live_base` (text) — Live API base URL. Default https://api-gateway.ngenius-payments.com. Change it if your N-Genius region uses another API host.
- `webhook_header` (text) — Webhook header name. Optional custom header set on the N-Genius webhook, for example X-Webhook-Key.
- `webhook_value` (password) — Webhook header value. When set, webhooks without this header value are rejected.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
