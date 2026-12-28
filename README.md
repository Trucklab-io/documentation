# Affretio documentation

English and French product documentation for Affretio, built
with [Mintlify](https://mintlify.com).

The documentation is curated around customer workflows. It intentionally excludes
the private Trucklab API and internal operational procedures.

## Local development

Install the Mintlify CLI with Node.js 20 or later:

```bash
npm install --global mint
```

Start a local preview from the repository root:

```bash
mint dev
```

Validate configuration, navigation, links, and MDX:

```bash
mint validate
```

## Maintaining both languages

English pages keep their original URLs. Put each French counterpart under
`fr/` with the same relative path. Register both in `navigation.languages`
in `docs.json`. Use the labels shown in each app language and link to guides
in that language. Check the language switcher on the edited guide in both directions.

Check the latest frontend and backend `origin/main` before updating a workflow.
Verify the actual controls and role checks in addition to the translation files.
For Planning, check both shared dispatch and private draft review.

## Publishing

Changes are reviewed through pull requests. Merging to `main` triggers the
Mintlify production deployment through the connected GitHub App. The site at
[docs.affretio.com](https://docs.affretio.com) requires sign-in.

## Documentation scope

- Authentication, first-time setup, and workspace membership
- Company settings, Home, automations, Trucky, warehouses and tariff grids
- Clients, contacts, drivers, vehicles, trailers and fleet reminders
- Orders, inbox review, PDF imports and carrier instructions
- Daily planning, recurring trips, review, publication, and history
- Billing readiness, invoices, alerts, subcontracting, tracking shares, and route ETAs
- Driver conversations, incidents, eCMR and fleet positions
- HR, leave, prepay, profitability and CO₂ emissions
- Roles, permissions, troubleshooting, and terminology

## Screenshots

Use matching `-en.png` and `-fr.png` files for each screen. Screenshots belong under `images/` and must use fictional or empty-state data.
Before adding a screenshot, confirm it contains no customer names, personal data,
vehicle registrations, private links, invoice references, or planning details.

The API reference will be added separately when the API becomes public.
