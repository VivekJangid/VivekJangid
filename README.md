# Vivek Jangid

Frontend engineer at [Sense](https://www.sensehq.com), working on a React +
TypeScript application that server-renders out of Express. Most of my time goes
to the analytics side of it: a builder where users assemble their own
dashboards and reports, and the charting, filtering, scheduling and drill-down
that has to hold up underneath.

The problems I find interesting there are rarely the feature itself. They're
the ones that only show up once it ships — a KPI tile that collapses in Safari
but not Chrome because a `max-height` without a `height` leaves a flex
container indefinite; a preview that fires its request before the required
filter defaults have landed and 400s silently; chart axis labels clipped
because a design-system container hard-codes a min-width that a narrow tile
can't honour. Shipping is the easy half.

## Tracepaper

**[tracepaper](https://github.com/VivekJangid/tracepaper)** — an
accounts-payable reviewer that reads invoices, checks their arithmetic, and
shows you the sentence behind every number it extracted.

Any current model will read an invoice and hand back tidy JSON. It will also
cheerfully fill in a plausible number that was never on the page, and a
reviewer looking at `Total: £4,270.00` can't tell that apart from a correct one
without opening the PDF. So Tracepaper adds two deterministic checks on top of
the model call — the invoice against itself (lines, subtotal, tax, total), and
the model against the document (every field carries a verbatim quote that has
to be findable in the source text, or the field is flagged as possibly
invented).

The part worth reading the code for is `src/lib/audit/`, and the decision it
lives or dies on is rounding tolerance: demand exact equality and you flag a
large share of honest invoices until people stop reading the warnings; allow a
flat penny of slack and you miss real errors on a long invoice. The tolerance
scales with how many rounded inputs fed each check, and every finding reports
the slack it allowed.

Next.js, TypeScript, Drizzle, embedded Postgres via PGlite, Vitest. It runs
with `npm install && npm run dev` — no Docker, no API key, no `.env`, and
thirteen seeded invoices so every screen is populated on first load.

## Working with

TypeScript · React · Redux · Node · Express (SSR) · Rspack · Highcharts ·
CSS Modules · Jest / Vitest · Postgres

## Elsewhere

[vivekjangid608@gmail.com](mailto:vivekjangid608@gmail.com)
