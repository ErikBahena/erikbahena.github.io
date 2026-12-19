# Herd-management web app

Erik Bahena built and operates a bilingual herd-management web app (React, TypeScript, Supabase with row-level security) in daily production use at a working dairy, replacing a failed desktop system. It is an independent project.

- Role: Built and operates it (independent project)
- Dates: February 2026 to present
- Stack: React, TypeScript, Supabase (PostgreSQL with row-level security), Playwright
- Status: In daily production use at one dairy
- Proof: [herdlife.vercel.app](https://herdlife.vercel.app) (product page); private code

## The problem

A dairy keeps a record for every animal: identity, breeding, calving, treatments, and the reports inspectors ask for. This dairy's desktop system had failed. The replacement had to work in English and Spanish and keep each farm's records visible only to the people allowed to see them.

## What Erik built

HerdLife is a bilingual (English and Spanish) herd-management web app built with React, TypeScript and Supabase, with PostgreSQL row-level security deciding who can read and change each record. It is in daily production use at a working dairy, where it replaced the failed desktop system.

- **Reading paper records:** he shipped a human-in-the-loop document-AI feature: two vision models read the same photographed vet list, every disagreement goes to human review, and access is role-checked and rate-limited.
- **Quality pass:** he ran a whole-app quality pass on the production app: halved the entry bundle to 48 kB, fixed data-isolation and timezone bugs, removed a 1,000-row pagination ceiling, and grew the suite to 195 unit tests plus Playwright end-to-end tests.

## Results

- A dashboard query from 10.5 ms to 4.5 ms, and 2.2M sequential scans removed, by rewriting 65 Postgres row-level-security policies to evaluate membership once per statement.
- Entry bundle halved to 48 kB.
- 195 unit tests plus Playwright end-to-end tests.

## Hard parts and decisions

### Changing every permission rule without changing a permission

The row-level-security policies checked membership row by row. Rewriting all 65 to evaluate membership once per statement made the query faster and removed 2.2M sequential scans, and a 126-result before/after matrix proved the permissions were identical.

### Two models, then a person

Vision models can misread a photographed page. Two models read the same vet list, and every place they disagree goes to a person for review.

## Links

- [HerdLife product page](https://herdlife.vercel.app)

## Related work

- [Embeddable HLS video player](https://erikbahena.github.io/work/accessible-hls-player)

Canonical URL: https://erikbahena.github.io/work/herd-management-app
Last updated: 2026-12-18
