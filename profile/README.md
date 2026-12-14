# WA Lookup

WA Lookup supports WhatsApp registration, avatar availability, avatar analysis, activity and Business account checks. Each service accepts a single number, a synchronous list or a file.

[**Website**](https://walookup.com) · [**API documentation**](https://walookup.com/api-docs) · [**Pricing**](https://walookup.com/pricing) · [**Get an API key**](https://walookup.com/register?utm_source=github&utm_medium=referral&utm_campaign=walookup_profile)

## Official example repositories

Each repository has an OpenAPI contract, `product.json`, `llms.txt` and runnable clients in Python, Node.js, Go, Java, C#, PHP and Shell.

| Service | Single or list (1–100) | File (1–500,000) | Result guide |
| --- | --- | --- | --- |
| Registration | [`ws`](https://github.com/walookup/whatsapp-number-checker-api) | [`ws_batch`](https://github.com/walookup/whatsapp-bulk-registration-api) | Read `registered` for account presence. |
| Avatar | [`ws_avatar`](https://github.com/walookup/whatsapp-avatar-checker-api) | [`ws_avatar_batch`](https://github.com/walookup/whatsapp-avatar-checker-api) | `avatar_url` can be empty even when `avatar` is true. |
| Avatar analysis | [`ws_profile`](https://github.com/walookup/whatsapp-bulk-profile-api) | [`ws_profile_batch`](https://github.com/walookup/whatsapp-bulk-profile-api) | Image estimates can be unavailable and cannot verify identity. |
| Activity | [`ws_active`](https://github.com/walookup/whatsapp-bulk-activity-api) | [`ws_active_batch`](https://github.com/walookup/whatsapp-bulk-activity-api) | `activedays: 0` means today. Preserve missing values as unknown. |
| Business account | [`ws_business`](https://github.com/walookup/whatsapp-business-checker-api) | [`ws_business_batch`](https://github.com/walookup/whatsapp-bulk-business-api) | Read `business` alongside `registered`. |

## Choosing a request

Use `https://api.walookup.com` with the `X-API-Key` header. Only check numbers you are authorized to process. Registration does not establish ownership or permission to contact someone.

- For one E.164 number, use `POST /api/v1/check`. Check the response code before reading `data`.
- For an ordered list, use `POST /api/v1/batch-check`. Read the result fields only when the item has `exists: true`. A false `exists` means the result is unresolved.
- For a file, use `POST /api/v1/bulk-tasks`. Submit one country per task, send `country` before `file` and include the country code in every number. The default file size limit is 20 MB.
- Poll `GET /api/v1/bulk-tasks/{id}` at intervals of at least 30 seconds. Download `data.result_url` when `data.status` is `success`.

All five file services accept uploads starting at one entry. If a task has billable results, the charge covers at least 500 entries. A task with no billable results is refunded in full.

[Guides and discussions](https://github.com/walookup/walookup-resources) · [Pricing](https://walookup.com/pricing)

*Last reviewed: 2026-12-14.*
