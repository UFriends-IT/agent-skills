# Ufriends API v1 — 33-Endpoint & Scope Cheat Sheet

Base URL: `https://www.ufriends.com.ng/api/v1`

| Method | Path | Scope | Purpose |
|---|---|---|---|
| `GET` | `/api/v1` | Public | API discovery & AI resources |
| `GET` | `/api/v1/services/{type}` | `read:catalog` | List plans (`airtime`, `data`, `cable`, `electricity`, `exam`, `data_pin`, `recharge_card`) |
| `POST` | `/api/v1/services/verify` | `read:catalog` | Validate electricity meter or Cable TV smartcard/IUC |
| `POST` | `/api/v1/services/purchase` | `write:vtu` | Purchase data, airtime, electricity, cable, exam |
| `GET` | `/api/v1/identity/pricing` | `read:catalog` | NIN & BVN slip pricing |
| `POST` | `/api/v1/identity/bvn` | `write:identity` | Verify BVN & generate slip |
| `POST` | `/api/v1/identity/nin` | `write:identity` | Verify NIN (by NIN or phone) & generate slip |
| `GET` | `/api/v1/identity/reports` | `read:identity` | List past NIN/BVN verification reports |
| `GET` | `/api/v1/identity/reports/{type}/{id}` | `read:identity` | Get single verification report |
| `GET` | `/api/v1/identity/slips/{type}/{reportId}/download` | `read:identity` | Download official PDF slip |
| `GET` | `/api/v1/identity/slips/by-ref/{reference}/download` | `read:identity` | Download official PDF slip by reference |
| `GET` | `/api/v1/manual-services/pricing` | `read:catalog` | Manual NIN/BVN modification & retrieval pricing |
| `POST` | `/api/v1/manual-services/upload-id` | `write:manual` | Upload ID document (`multipart/form-data`) |
| `POST` | `/api/v1/manual-services/submit` | `write:manual` | Submit manual identity service request |
| `GET` | `/api/v1/manual-services/history` | `read:manual` | List manual service requests |
| `GET` | `/api/v1/manual-services/{id}` | `read:manual` | Get single manual service request |
| `GET` | `/api/v1/manual-services/{id}/proof` | `read:manual` | Get completion proof document |
| `GET` | `/api/v1/pins/available/{serviceId}` | `read:catalog` | Check exam PIN stock availability |
| `POST` | `/api/v1/pins/purchase` | `write:vtu` | Purchase exam PINs |
| `POST` | `/api/v1/pins/recharge-cards/purchase` | `write:vtu` | Purchase printable recharge card PINs |
| `GET` | `/api/v1/wallet/balance` | `read:wallet` | Fetch NGN wallet balance |
| `GET` | `/api/v1/wallet/transactions` | `read:wallet` | List paginated wallet transactions |
| `GET` | `/api/v1/wallet/transactions/{reference}` | `read:wallet` | Query single transaction status |
| `GET` | `/api/v1/wallet/virtual-accounts` | `read:wallet` | List dedicated funding virtual accounts |
| `POST` | `/api/v1/wallet/virtual-accounts` | `write:wallet` | Create a dedicated funding virtual account |
| `POST` | `/api/v1/bulk/jobs` | `write:bulk` | Create bulk VTU batch (JSON `items` or CSV `file`) |
| `GET` | `/api/v1/bulk/jobs/{jobId}` | `read:bulk` | Poll bulk job status |
| `GET` | `/api/v1/bulk/jobs/{jobId}/download` | `read:bulk` | Download bulk results CSV |
| `POST` | `/api/v1/webhook/configure` | `write:webhooks` | Set webhook endpoint URL |
| `GET` | `/api/v1/webhook/config` | `read:webhooks` | Read webhook config & secret |
| `POST` | `/api/v1/webhook/test` | `write:webhooks` | Send signed test webhook |
| `POST` | `/api/v1/webhook/regenerate-secret` | `write:webhooks` | Rotate webhook signing secret |
| `GET` | `/api/v1/webhook/logs` | `read:webhooks` | Fetch recent webhook delivery logs |
