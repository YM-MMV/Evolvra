# Evolvra security case study

**How do you add cloud sync to a private, offline goal tracker without letting one account read, overwrite, or erase another account’s data?**

Evolvra stores a workspace on the device by default. Optional sync adds a cloud copy of personal goals, notes, and evidence files. The security-sensitive part is deciding which identity owns each record and enforcing that decision even when the client is stale or a user switches accounts.

[Back to the README](../README.md) · [Open the live demo](https://evolvra-seven.vercel.app) · [Inspect the regression test](../supabase/tests/rls_two_user_regression.sql)

## Where data goes

```mermaid
flowchart LR
    A["Evolvra in the browser"] --> B["IndexedDB: local workspace and evidence"]
    A -->|"Optional sync after sign-in and workspace choice"| C["Supabase Auth: account identity"]
    C --> D["PostgreSQL: per-account workspace snapshot"]
    C --> E["Private Storage: evidence files"]
```

With sync off, the local workspace does not need a cloud account. With sync on, the browser uses the signed-in identity to sync the workspace snapshot and its associated evidence. Supabase Auth establishes the identity; PostgreSQL and Storage policies enforce ownership.

## Three design decisions

| Risk | Control | Why it matters |
| --- | --- | --- |
| One account accesses another’s records or files | PostgreSQL row-level security and private Storage policies enforce per-account ownership. | The data layer can reject an operation independently of what the UI displays. |
| An older device save overwrites newer work, or a queued save lands under the wrong account | The snapshot write checks the expected revision and account identity. The app surfaces conflicting copies rather than silently choosing a winner. | A stale save or an account switch should not redirect or silently replace someone’s workspace. |
| Account erasure deletes newer or unrelated evidence | Erasure checks the backed-up workspace and evidence revisions before starting. Ownership rules restrict which evidence can be removed. | A newer change makes the erasure request stale, and unrelated accounts should be unaffected. |

## How it is tested

1. **Database-level isolation.** The [two-account SQL regression](../supabase/tests/rls_two_user_regression.sql) exercises ownership rules with separate accounts. It checks cross-account access and that unrelated records and evidence stay in place during account erasure.
2. **A concrete regression change.** The [Storage test fixture update](https://github.com/YM-MMV/Evolvra/commit/a37815e490a9971fdf33c2440ade318a92058198) aligns the fixture with the Storage API’s delete path and verifies that the ownership policy limits deletion to the erasing account.
3. **Browser-level checks.** The [cloud Playwright tests](../e2e/cloud-integration.spec.ts) cover two accounts in one browser, private evidence across devices, and the case where another device changes evidence after a backup. The latter checks that a stale erasure request leaves the account and its data intact.

The [GitHub Actions workflow](../.github/workflows/ci.yml) runs the SQL regression after both a fresh install and an upgrade from seeded legacy data. Cloud browser tests use the local Supabase stack rather than production.

## What this does and doesn’t show

The tests give evidence for the account boundaries and recovery paths they exercise. They do not constitute an independent audit, and local-first storage does not protect data from someone who already controls the browser profile. For implementation details and known trade-offs, see the [architecture notes](ARCHITECTURE.md) and [recovery guide](RECOVERY.md).

**Takeaway:** The project treats account boundaries as rules the server enforces and tests, including when data is being deleted.
