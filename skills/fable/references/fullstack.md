# Full-stack integration: the seam is where things break

Frontend works, backend works, the connection between them is broken — this is the most
common "but it works on my machine" failure. The seam is a contract, and both sides must
agree on it exactly. Most integration bugs are one side assuming something the other side
never promised.

## The contract checklist

For every endpoint the frontend calls, both sides must agree on:

- **Shape:** exact JSON structure of request and response. `user.name` vs `user.fullName`,
  `snake_case` vs `camelCase`, nested vs flat. One mismatch = silent `undefined` in the UI.
- **Types:** is `id` a string or number? Is `amount` cents-integer or dollars-float? Is a
  date an ISO string, epoch ms, or epoch seconds? Null vs absent vs empty string?
- **Status codes:** 200 vs 201 vs 204; which errors are 400 vs 401 vs 403 vs 404 vs 422 vs
  500. The frontend must branch on these correctly.
- **Error shape:** the *error* response has a schema too. `{error: string}` vs
  `{message, code}` vs `{errors: [...]}`. The UI's error handling must match the real shape,
  not an imagined one.
- **Pagination/filtering:** page vs cursor; is `limit` a query param or body field; what
  does the frontend send and what does the backend actually read?
- **Auth:** header name and format (`Authorization: Bearer <t>` vs cookie vs custom
  header). Does the client attach it to *every* protected call, including retries?

If types are shared (TypeScript monorepo, OpenAPI, tRPC, GraphQL codegen), the contract is
enforced by the compiler — prefer this. If not, the contract lives in your head, so write
it down in the plan and check both sides against it.

## Wiring failures to check explicitly

- **CORS:** does the backend allow the frontend's real origin (dev *and* prod), with
  credentials if cookies are used? CORS errors masquerade as network failures in the UI.
- **Base URL / proxy:** dev proxy vs prod absolute URL; trailing-slash redirects that drop
  POST bodies; http→https redirects that strip auth headers.
- **Env vars:** frontend build-time vars (must be present at build, prefixed correctly:
  `NEXT_PUBLIC_`, `VITE_`, etc.) vs backend runtime vars. A missing prefix = `undefined` in
  the bundle with no error.
- **Serialization edges:** dates, `BigInt`, `Decimal`, `null` vs `undefined`, empty arrays.
  These survive local testing and break on real data.
- **Timeouts & retries:** does a slow backend hang the UI forever, or is there a timeout +
  error state? Do retries duplicate non-idempotent writes?

## Data at scale and over time

These pass every local test and fail with real users:

- **Pagination is server-side.** An endpoint returning an unbounded array is a time bomb;
  the frontend paginating a fully-downloaded list is the same bomb with extra steps.
- **N+1 queries:** one query per row on a list endpoint. Check the ORM's actual generated
  SQL on the hottest list, not the ORM code.
- **Cache invalidation:** every cache layer (HTTP, CDN, server, SWR/React Query) needs an
  answer to "when X mutates, who tells Y?" Stale-list-after-create is the most common
  full-stack bug — mutations must invalidate or update the queries that display their data.
- **Double-submit:** disable the button on first click AND make the endpoint idempotent.
  UI guards alone don't survive network retries or impatient users; double-charged payments
  start here.
- **Migrations** deploy in an order that never strands running code: expand (add nullable
  column) → backfill → switch code → contract (drop the old column). Destructive migrations
  get a backup first, every time.
- **The classic value bugs:** money as floats (use integer minor units), timestamps not
  stored as UTC/ISO-8601, int64 IDs through `JSON.parse` (JS corrupts integers above 2^53 —
  treat IDs as opaque strings).

## Loading, error, and empty states are part of integration

Every async call has four states; the UI must handle all four or it lies to the user:
1. **Loading** — skeleton or spinner, never a frozen/blank screen.
2. **Success** — the happy path.
3. **Error** — network failed, 4xx, 5xx: a human message + retry, never a white screen or
   raw error object.
4. **Empty** — 200 with zero results is different from an error and from loading.

Optimistic updates must reconcile with (or roll back on) the server's real response.

## How to verify the seam (don't trust "it compiles")

1. **Run both sides together** and drive the real flow. If browser tools are available, use
   them: click through the flow, and watch the **network tab** (actual request/response
   shapes, status codes, headers) and the **console** (CORS errors, failed parses, unhandled
   rejections). This catches contract mismatches that unit tests mock away.
2. **Hit the boundary cases live:** submit an empty form, trigger a validation error, load a
   list with zero items, kill the network mid-request. Watch what the UI actually does.
3. **Verify auth end-to-end:** log in, confirm the token/cookie is attached to a subsequent
   protected call, confirm logout actually blocks the next call.
4. **Check the data round-trips:** create something in the UI, confirm it persisted in the
   backend/DB as the right shape, reload, confirm it renders back correctly. Create → read →
   update → delete, not just create.

Report integration status concretely: "logged in, created an order, it persisted with the
right shape and rendered on reload; the empty-cart and 500 states show correct UI" — not
"the frontend and backend are connected."
