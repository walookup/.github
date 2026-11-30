# WA Lookup

Real-time WhatsApp registration, avatar, activity and Business-account checks.

[**Website**](https://walookup.com) · [**API documentation**](https://walookup.com/api-docs) · [**Pricing**](https://walookup.com/pricing) · [**Get an API key**](https://walookup.com/register?utm_source=github&utm_medium=referral&utm_campaign=walookup_profile)

## Official example repositories

Each repository has an OpenAPI contract, `product.json`, `llms.txt` and runnable clients in Python, Node.js, Go, Java, C#, PHP and Shell.

| Repository | Product code | How it runs | Input |
|---|---|---|---|
| **[WhatsApp Registration Check](https://github.com/walookup/whatsapp-number-checker-api)** | `ws` | Realtime (single or multi) | phone number (E.164) |
| **[WhatsApp Avatar Check](https://github.com/walookup/whatsapp-avatar-checker-api)** | `ws_avatar` | Realtime (single or multi) | phone number (E.164) |
| **[WhatsApp Bulk Avatar Check](https://github.com/walookup/whatsapp-avatar-checker-api)** | `ws_avatar_batch` | Bulk file task | phone number (E.164) |
| **[WhatsApp Avatar Analysis](https://github.com/walookup/whatsapp-bulk-profile-api)** | `ws_profile` | Realtime (single or multi) | phone number (E.164) |
| **[WhatsApp Bulk Avatar Analysis](https://github.com/walookup/whatsapp-bulk-profile-api)** | `ws_profile_batch` | Bulk file task | phone number (E.164) |
| **[WhatsApp Activity Check](https://github.com/walookup/whatsapp-bulk-activity-api)** | `ws_active` | Realtime (single or multi) | phone number (E.164) |
| **[WhatsApp Bulk Activity Check](https://github.com/walookup/whatsapp-bulk-activity-api)** | `ws_active_batch` | Bulk file task | phone number (E.164) |
| **[WhatsApp Business Account Check](https://github.com/walookup/whatsapp-business-checker-api)** | `ws_business` | Realtime (single or multi) | phone number (E.164) |
| **[WhatsApp Bulk Registration Check](https://github.com/walookup/whatsapp-bulk-registration-api)** | `ws_batch` | Bulk file task | phone number (E.164) |
| **[WhatsApp Bulk Business Check](https://github.com/walookup/whatsapp-bulk-business-api)** | `ws_business_batch` | Bulk file task | phone number (E.164) |
| [walookup-resources](https://github.com/walookup/walookup-resources) | — | — | Technical notes, guides and announcements |

## Which call to use

All endpoints share one API key (`X-API-Key`), one balance and the base URL `https://api.walookup.com`.

- **Realtime:** `POST /api/v1/check` for one identifier, or `POST /api/v1/batch-check` for up to 100. The answer comes back in the same response — use it in sign-up forms, CRMs and support tools.
- **Bulk:** `POST /api/v1/bulk-tasks` uploads a `.txt`/`.csv` file and returns a task id; poll `GET /api/v1/bulk-tasks/{id}` and download `result_url` when it succeeds.

Prices are on the [pricing page](https://walookup.com/pricing); the repositories do not hard-code them.

*Last reviewed: 2026-11-30.*
