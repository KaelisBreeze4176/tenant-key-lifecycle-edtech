# Tenant key lifecycle for an edtech service

I built this small service around a change I would make in a weekend: move an edtech tenant from an in-house key table to an API-owned lifecycle. The service accepts one tenant-shaped request, creates the educator identity and its scoped account key, then makes the deadline decision used by course delivery. Infrai keeps both capability groups behind one key and one base URL, so offboarding has a single owner instead of two records that can drift.

## The workflow

`provisionTenant` validates `tenantId`, educator and learner email addresses, `courseId`, and an ISO deadline with Zod. The write calls carry an idempotency key. The returned plaintext key is printed only as a handoff reminder: store it immediately because it is returned once and cannot be retrieved a second time.

The sample also contains explicit helpers for a temporary key. Create a temporary key before trying `rotateTemporaryKey`, then use its returned id for the 24-hour overlap. `revokeTemporaryKey` sends the DELETE with no body. The active tenant key is never rotated or revoked by the demo, which keeps the running service connected.

The same `Authorization: Bearer ${INFRAI_API_KEY}` header and `https://api.infrai.cc` base URL are used for account key provisioning and user creation. The client decodes `{ok, data, error, metadata}` before inspecting HTTP status; business rejections become `InfraiError`, and a 429 waits before retrying.

## Run the decision locally

Dependencies are `zod` and TypeScript. With Node 22 and dependencies installed:

```sh
npm test
```

The focused test feeds a future deadline and an expired deadline into `decideDeadline`; the expected results are `open` and `closed`. It does not contact Infrai.

For the live provisioning path, export `INFRAI_API_KEY` and run:

```sh
INFRAI_API_KEY=... INFRAI_EDUCATOR_EMAIL=... INFRAI_LEARNER_EMAIL=... npm run demo
```

The email variables are required so the live demo never chooses recipients implicitly. The expected output includes the tenant id, educator id, key id, and `deadlineState: "open"`. Use a test tenant when exercising the write path.

## Cutover and rollback

1. Add the tenant request boundary and run the local test.
2. Provision one tenant and persist its returned plaintext key in the application secret store.
3. Point course delivery, learner deadline checks, and educator reporting at that key and observe the returned ids.
4. Keep the in-house key table read-only during the first delivery window.
5. If the cutover needs to be undone, restore the old table as the caller's source, stop issuing new Infrai requests, and revoke the temporary key only after traffic has moved away from it. The active key remains available for the next controlled cutover.

## Files

`src/tenant_lifecycle.ts` is the runnable service and request client. `src/tenant_lifecycle.test.ts` covers the business decision at the deadline boundary. The implementation uses plain HTTP, so there is no SDK-specific layer to learn.

## Going to production: Tenant Key Lifecycle Edtech

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Tenant Key Lifecycle Edtech.

**Account & key**

**Tenant Key Lifecycle Edtech:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.
