# Vivek Jangid

I build interfaces for numbers people have to act on — which mostly means caring
about the half of the job that starts *after* the number renders correctly.

At **[Sense](https://www.sensehq.com)** that's a React + TypeScript app
server-rendered out of Express. I work on the analytics side: a builder where
users assemble their own dashboards and reports, plus the charting, filtering,
scheduling and drill-down underneath it.

### Projects

| | |
| --- | --- |
| **[tracepaper](https://github.com/VivekJangid/tracepaper)** | Reads invoices, checks their arithmetic, and shows you the sentence behind every number it extracted — because a model will cheerfully invent a total that was never on the page.<br>`Next.js` `TypeScript` `Drizzle` `PGlite` `Vitest` |
| **[socialapp](https://github.com/VivekJangid/socialapp)** | Full-stack social network. Express + MongoDB API, React/Redux client, JWT auth, profiles with experience and education as subdocuments.<br>`Node` `Express` `MongoDB` `React` `Redux` |
| **[djevents](https://github.com/VivekJangid/djevents)** | Event listing and management — SSR pages, protected routes, image upload, pagination.<br>`Next.js` `React` `Strapi` |
| **[comment-assignment](https://github.com/VivekJangid/comment-assignment)** | Nested comment threads — recursive rendering, reply and collapse state, local persistence.<br>`React` |

### The part that's actually the job

A KPI tile rendered at half height in Safari and nowhere else. The cause was a
`max-height` with no `height`: that leaves the flex container's main size
indefinite, so a percentage `flex-basis` resolves differently in WebKit than it
does in Blink. A day to find, one line to fix.

Most of the work that matters looks like that. The feature was "done" weeks
earlier.

### Stack

`TypeScript` · `React` · `Redux` · `Next.js` · `Node` · `Express` · `Postgres`
· `MongoDB` · `Rspack` · `Highcharts` · `Jest` / `Vitest`

---

<a href="mailto:vivekjangid608@gmail.com">vivekjangid608@gmail.com</a>
