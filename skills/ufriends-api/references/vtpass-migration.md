# Migrating from VTPass / ClubKonnect to Ufriends Developer API v1

| Legacy Concept (VTPass / ClubKonnect) | Ufriends API v1 Equivalent |
|---|---|
| `api-key` + `secret-key` / `UserID` + `APIKey` query params | Single header `Authorization: Bearer $UFRIENDS_API_KEY` (supports Sandbox `sk_test_`, Scoped Live `sk_live_sc_`, Primary `sk_live_`) |
| Separate URLs per biller / hardcoded variation codes | Unified `GET /api/v1/services/{type}` returning live `serviceId` and wholesale pricing |
| `merchant-verify` | `POST /api/v1/services/verify` |
| `pay` / `APIAirtimeV1.asp` / `APIDatabundleV1.asp` | Unified `POST /api/v1/services/purchase` with UUID `idempotencyKey` |
| `requery` | `GET /api/v1/wallet/transactions/{reference}` |
| Unsigned callback URLs | Signed `X-Ufriends-Signature` HMAC-SHA256 webhooks (`transaction.success`, `transaction.failed`, etc.) |
| No identity slip API | Native `POST /api/v1/identity/nin`, `POST /api/v1/identity/bvn`, and PDF slip download endpoints |
