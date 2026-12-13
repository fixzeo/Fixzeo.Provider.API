# Fixzeo.Provider.API: provider API

Server code that only the **provider app (Fixzeo.Provider.UI)** calls: Supabase Edge Functions (Deno, TypeScript).
Today this folder holds no functions. Everything the provider app uses on the server is still a Postgres
function in the database (`api/supabase/migrations/` in the Fixzeo.API repo), e.g. `accept_offer`, `advance_job`, `submit_quote`, `submit_identity`, `crew_request`.

## What goes here, and what does not

| Here (Edge Functions) | In the database (Fixzeo.API repo) |
|---|---|
| Calls to outside services that need a secret key: ID and background checks (KYC provider), payouts to pros, masked calls, photo checks | Prices, commission, matching, OTP checks, status changes, access rules |
| Webhooks from those services (signature checked first) | Every table, with Row Level Security and a test |

The rule from `AGENTS.md` stays: the app only asks, the server decides. A function here never trusts
amounts or roles sent by the app; it reads them from the database.

## Planned layout

```
api/
  functions/<name>/index.ts   one folder per function, e.g. `kyc-check`, `create-payout`, `masked-call`, `verify-photo`
  _shared/middleware/         auth (verify the caller's Supabase JWT), CORS, zod input checks,
                              rate limit, one error format, structured logging
  _shared/clients/            one small client per outside service; keys only from function secrets
  tests/                      Deno tests for each function
  deno.json                   imports and tasks
  .env.example                names of the secrets (never values)
```

Before the first function: confirm how the Supabase CLI deploys functions from a repo that does
not hold the database (a `supabase/` folder here with only `functions/`, linked to the same project).
Nothing depends on it yet.

## Secrets

Set with `npx supabase secrets set NAME=value` (from the Fixzeo.API repo's `api` folder) or in the Supabase
dashboard. Never in this folder, never in an app, never in chat.
