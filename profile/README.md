<div align="center">

# BaniHub

**White-Label Transactional Email API, SMTP Relay & Marketing Automation Platform**

[![Website](https://img.shields.io/badge/Website-banihub.com-006D52?style=for-the-badge)](https://banihub.com)
[![API Docs](https://img.shields.io/badge/API_Reference-Developers-06281E?style=for-the-badge)](https://banihub.com/developers)
[![Dashboard](https://img.shields.io/badge/App-Sign_Up_Free-2563EB?style=for-the-badge)](https://app.banihub.com/register)

</div>

---

### What is BaniHub?

**BaniHub** (`https://banihub.com`) is a developer-first email delivery and marketing automation platform engineered for high inbox placement, isolated tenant reputation, and predictable pricing.

- **Sub-Second Transactional Priority Queue:** OTP codes, password resets, and order receipts route through dedicated workers so critical mail never waits behind bulk campaigns.
- **100% White-Label Domain Authentication:** 2048-bit RSA DKIM, branded SPF, custom Return-Path (`MAIL FROM`) MX, and DMARC alignment.
- **REST API v1 (`api.banihub.com`):** Bearer API key authentication, `Idempotency-Key` replay protection, per-recipient template substitutions, and scheduled sends (`send_at`).
- **Signed Outbound Webhooks:** Real-time `delivered`, `opened`, `clicked`, `bounced`, `complained`, and `unsubscribed` events signed with timestamped HMAC-SHA256 (`X-BaniHub-Signature-V2`).
- **RFC 8058 One-Click Unsubscribe & Hygiene:** Automated bounce/complaint suppression and pre-send mailbox hygiene.

---

### Official Repositories & Developer Resources

| Resource | Description | Link |
| :--- | :--- | :--- |
| **`banihub-sdk`** | Official PHP, Node.js, Python & cURL SDK examples, Webhook verifiers, OpenAPI 3.1 & Postman Collection | [github.com/banihub/banihub-sdk](https://github.com/banihub/banihub-sdk) |
| **Developer Portal** | Interactive API reference & guides | [banihub.com/developers](https://banihub.com/developers) |
| **OpenAPI 3.1 Spec** | Machine-readable REST API v1 schema | [banihub.com/developers/openapi.json](https://banihub.com/developers/openapi.json) |
| **Postman Collection** | 1-click importable API collection | [banihub.com/developers/postman.json](https://banihub.com/developers/postman.json) |
| **Security & Compliance** | Trust, Privacy, DPA & Acceptable Use | [banihub.com/security](https://banihub.com/security) |

---

### Support & Contact

- **Developer Contact:** [dev@banihub.com](mailto:dev@banihub.com)
- **Customer Support:** [banihub.com/contact](https://banihub.com/contact)
- **Abuse Reporting:** [banihub.com/report-abuse](https://banihub.com/report-abuse)
