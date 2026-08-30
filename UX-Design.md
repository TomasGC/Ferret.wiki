# UX Design

V1 has four screens. Visual mockups: [Ferret UX Mockups](https://claude.ai/code/artifact/36341092-1e1c-4123-b197-e2dac7c32999).

## Navigation flow

```mermaid
flowchart LR
    A[Login / Register] -->|authenticated| B[Companies]
    B <--> C[Offers]
    B <--> D[Criteria]
    C <--> D
```

Login/Register has no bottom navigation. Once authenticated, the app shows a Material 3 bottom navigation bar with three destinations: **Companies**, **Offers**, **Criteria** — the user moves freely between them, there's no fixed order.

## Screen 1 — Login / Register

**Purpose**: authenticate against `POST /auth/login` or `POST /auth/register`.

- Centered single-column form: email field, password field, primary filled button.
- A text link toggles the same form between login and register mode (register adds a confirm-password field; button label and link text update accordingly — no separate screen).
- States: idle, loading (disable the button, show a progress indicator on it), error (inline text or a Snackbar — "Invalid credentials" / "Email already registered").

## Screen 2 — Company Browser

**Purpose**: browse the shared company catalog, filter by domain, follow/unfollow.

- Top app bar: "Companies".
- Horizontally scrollable row of domain filter chips (multi-select) below the app bar.
- List of company cards: name, its domain tags, a follow/unfollow toggle (a filled vs. outlined icon button).
- Empty state: no companies match the selected filters.

## Screen 3 — Criteria Editor

**Purpose**: edit the current user's own filter rules.

- Three sections: **Job titles**, **Forbidden languages**, **Forbidden company domains**.
- Each section is a wrap of removable input chips plus an "Add" affordance at the end of the row.
- Forbidden company domains picks from the same shared domain catalog as the company browser — not free text.
- Save on each change (no separate Save button) with a brief confirmation, or a single Save action if that proves simpler to implement — either is fine, pick one and be consistent.

## Screen 4 — Offers Feed

**Purpose**: show current matching offers from followed companies.

- Top app bar: "Offers".
- List of offer cards: job title, company name + relative posted date, a button to open the original posting (external browser intent).
- Empty state: "No offers yet" + a short explanation ("Follow companies and check back after the next daily scrape") — no offers exist until you've followed at least one company and the next scrape has run.

## Out of scope for V1

- No save/bookmark separate from following (that's V5).
- No apply-through-app or application tracking (V6).
- No push notifications (V7) — the feed is pull-based, refreshed on open.
