# N-Genius (Network International) for MyBill

Card, Apple Pay and Google Pay payments in the UAE, Saudi Arabia and the wider region through the N-Genius hosted payment page.

This is the official N-Genius (Network International) payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- N-Genius (Network International) website: https://www.network.ae
- N-Genius (Network International) API documentation: https://docs.ngenius-payments.com

## What it does

- Signed webhook notifications

## Supported currencies

AED, USD, SAR, EUR, GBP, QAR and EGP

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **N-Genius (Network International)** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the N-Genius (Network International) credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Outlet Reference | text | Yes |
| Payment action | select | No |
| Live API base URL | text | No |
| Webhook header name | text | No |
| Webhook header value | password | No |

- **API Key** — Service account API key from Settings > Integrations > Service Accounts.
- **Live API base URL** — Default https://api-gateway.ngenius-payments.com. Change it if your N-Genius region uses another API host.
- **Webhook header name** — Optional custom header set on the N-Genius webhook, for example X-Webhook-Key.
- **Webhook header value** — When set, webhooks without this header value are rejected.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-ngenius/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
