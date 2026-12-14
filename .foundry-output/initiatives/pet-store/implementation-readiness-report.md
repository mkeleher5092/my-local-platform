# Implementation Readiness Assessment Report

**Date:** 2026-12-11
**Initiative:** Pet Store
**Project:** mkeleher5092/my-local-platform
**Assessed by:** Prime (Foundry Teammate), Fast pace

## Document Inventory

- **PRD**: "PRD" (prd, 1 version, 2026-12-01)
- **Architecture**: "Architecture note" (architecture, 1 version, 2026-12-01)
- **Epics**: "Epics and coverage" (epics, 1 version, 2026-12-01)
- **UX**: none
- **Records**: 3 epics, 8 Stories (8 not on the Board, so in backlog; 0 ready; 0 with a Run; 0 done)

No duplicates. Size: Feature (PRD + architecture note + Stories).

## PRD Analysis

### Functional Requirements

- FR-1 (browse and search the catalog): browse Products by Category, search by keyword; filter by Category and species.
- FR-2 (product detail and variant selection): detail page lists all Variants with prices; a Variant must be selected before Add to Cart; out-of-stock Variants cannot be added.
- FR-3 (manage the cart): add, update quantity and remove lines; adding the same Variant again increases its quantity; the total reflects quantities and prices.
- FR-4 (checkout and payment): an Order requires a valid shipping address and successful payment, as a guest or Account holder; success creates the Order and empties the Cart; failed payment keeps the Cart and shows an error.
- FR-5 (create an account and sign in): register with a unique email and a password; a signed-in shopper's Cart and checkout details are pre-filled where known.
- FR-6 (order history): Orders listed newest-first with date, items and total; Order detail shows Variants and quantities.

Total FRs: 6

### Non-Functional Requirements

- NFR-1 (baseline web practice): no explicit NFRs. Hashed passwords, HTTPS and basic input validation are assumed.

Total NFRs: 1

### Additional Requirements

- The app is scaffolded as an E11 V2 platform app via `e11-scaffold` (Story 1.1).
- A sandbox/test-mode payment provider is needed for FR-4; none has been chosen.
- Data model: Product, Category, Variant, Cart, Order, Account (architecture §2).
- Web-only for v1 (assumption).

### PRD Completeness Assessment

The PRD is lean but clear. Every FR has testable consequences. Four open questions (audience, learning goal, references, web vs mobile) don't block implementation.

## Epic Coverage Validation

### Coverage Matrix

| FR | Requirement | Coverage | Status |
| --- | --- | --- | --- |
| FR-1 | Browse and search the catalog | Epic 1, Story 1.2 | Covered |
| FR-2 | Product detail and variant selection | Epic 1, Story 1.3 | Covered |
| FR-3 | Manage the cart | Epic 2, Story 2.1 | Covered |
| FR-4 | Checkout and payment | Epic 2, Story 2.2 (guest); Epic 3, Story 3.2 (account) | Covered |
| FR-5 | Create an account and sign in | Epic 3, Story 3.1 | Covered |
| FR-6 | Order history | Epic 3, Story 3.3 | Covered |

| Other | Requirement | Coverage | Status |
| --- | --- | --- | --- |
| NFR-1 | Baseline web practice | Story 3.1 notes (hashed passwords) | Partly named; carried as a baseline |

### Missing Requirements

None.

### Broken Traces

None. Every Story begins with a `Covers:` line (1.1 says `Covers: none`, which is right for scaffolding), and every id exists in the PRD.

### Coverage Statistics

- Total PRD FRs: 6
- FRs covered: 6
- Coverage: 100%

## UX Alignment Assessment

### UX Document Status

Not found.

### Alignment Issues

None to check without a UX Document.

### Warnings

- **The PRD implies a UI (catalog, detail, cart, checkout, account and history pages), but there is no UX Document**, and no pet store screens exist in the repository yet (Story 1.1 creates the app). Each Run will design its own screens. For a hobby-scope project that's acceptable, but the screens may look inconsistent across Stories. A UX pass before Epic 2 would close this.

## Epic Quality Review

### Critical Violations

None.

### Major Issues

1. **Story 2.2 (Guest checkout with payment): no payment provider has been chosen.** The Run will have to pick one or ask. *Remedy:* add to the notes "use a sandbox/mock payment adapter behind an interface; no real provider", or choose a provider (architecture open question 1).
2. **Story 3.2 (Checkout as a signed-in account): "saved shipping/payment details" are never saved by any Story.** Story 3.1 stores only email and password, so pre-fill has no source. FR-5 also expects the signed-in *Cart* to be pre-filled, which no criterion covers. *Remedy:* make it explicit that pre-fill comes from the account's last order's shipping address (store no payment card), and add a criterion that a guest cart carries over on sign-in, or drop that from scope.
3. **Story 1.2 (Browse and search the catalog): no Story says where the catalog data comes from.** There is no admin and no seed. *Remedy:* add to the notes "seed a fixture catalog (several categories, species and variants, one out of stock) as part of this Story".

### Minor Concerns

- Story 2.2: no criterion for an invalid or missing shipping address (FR-4 requires a valid one).
- Story 3.1: no criterion for sign-in with a wrong password.
- Story 1.2: no empty state for a search with no results.
- Stories 2.1 and 2.2: stock is never decremented on order, and a Variant that goes out of stock while in the cart isn't handled (acceptable for hobby scope).
- The "Epics and coverage" Document says Stories 2.1 and 3.1 depend on nothing; the records correctly make them depend on 1.3 and 1.1. The Document is stale, the records are right.
- Epic 1 starts with a developer Story (1.1 scaffold). That's correct, because the architecture names a starter template.

### Best Practices Compliance

| Check | Epic 1 | Epic 2 | Epic 3 |
| --- | --- | --- | --- |
| Delivers user value | ✓ | ✓ | ✓ |
| Functions independently of later epics | ✓ | ✓ | ✓ |
| Stories sized for one Run (no sizeWarning) | ✓ | ✓ | ✓ |
| No forward dependencies | ✓ | ✓ | ✓ |
| Tables created when first needed | ✓ | ✓ | ✓ |
| Clear acceptance criteria | ✓ | ✓ (2.2 provider open) | ✓ (3.2 pre-fill source open) |
| Traceability to FRs | ✓ | ✓ | ✓ |

Dependency chain (records): 1.1 → 1.2 → 1.3 → 2.1 → 2.2 → 3.2 → 3.3; 1.1 → 3.1 → 3.2.

## Project Readiness (outside the plan)

- **The Project's `test` check cannot pass on this Mac.** `make test` runs `go test` across the repo's Go modules, and Go is not installed (`go: command not found`). It failed the same way when the commands were confirmed on 2026-12-01. Every Run will fail its checks until Go is installed, or until the Project's checks are changed to ones that fit the scaffolded pet store app.

E11 SDK Composition Verification and the Alloy Citation Audit were skipped: there is no `@engineering11/*` surface yet (no Capability Map, no SDK Composition table, no `@engineering11/*` dependencies). Story 1.1 will introduce it, so rerun this check after it merges.

## Summary and Recommendations

### Overall Readiness Status

**READY.** All 6 FRs are covered, there are no Critical Violations, and no Story depends on a later one.

### Critical Issues Requiring Immediate Action

- Install Go on this Mac, or change the Project's checks. Otherwise every Run will fail its `test` check.

### Recommended Next Steps

1. Fix the `test` check (install Go, or change the checks).
2. Before Epic 2: settle the payment approach in Story 2.2's notes (sandbox/mock adapter).
3. Before Epic 3: clarify where Story 3.2's pre-filled details come from.
4. Add the seed-catalog note to Story 1.2.
5. Rerun this check after Story 1.1 merges to audit the E11 SDK surface it introduces.

### Final Note

This assessment found 10 issues across 4 categories (1 Project, 3 major, 5 minor, 1 UX warning). None blocks starting Epic 1. The Story-level ones can be fixed before their epics start, or you can proceed as-is.
