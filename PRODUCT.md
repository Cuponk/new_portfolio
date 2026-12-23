# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS/JS, no framework or build step. Deploy target: GitHub Pages (current portfolio lives at cuponk.github.io/portfolio).

## Users

Primary: recruiters and engineers screening candidates for AI/ML internships (Summer 2027 is the main target; availability from August 2026). They arrive from a résumé, LinkedIn, or an application link, usually on a laptop, and spend a minute or two deciding whether Justin is worth an interview. Secondary: Justin himself, as a record of what he has built.

## Product Purpose

Justin Aitken's personal portfolio. It must convince an ML hiring screen that Justin is a credible ML intern candidate: a practitioner who has already shipped full-stack software and is now building ML systems on top of a real CS and math foundation. Success: the visitor understands his path in seconds, opens a project, and reaches GitHub, LinkedIn, or email.

## Positioning

Practitioner-first: App Academy bootcamp (finished Sept 2023) → shipped full-stack apps → returned to community college (College of the Canyons) for the math → transferring to UC Santa Cruz, Fall 2026, CS B.A. with an Applied Math minor. Most ML-intern candidates have theory without shipped products, or shipped products without the math; Justin's story is both, in that order.

## Operating Context

Visitors come from job applications, LinkedIn, and GitHub. Read closely on a laptop; checked quickly on a phone.

## Capabilities and Constraints

- Featured projects (confirmed):
  - **Snapcount** — NFL fantasy projections ML project. Python, LightGBM, Polars, Postgres, FastAPI, SvelteKit. Live at https://snapcount-indol.vercel.app/ (started Nov 2026; weekly job live since 2026 Week 11). Projects weekly PPR points with an 80% range; game outcome predictions may come later. Main goal: show the model can be trusted.
  - **Comparator** — MLB stats comparison app for two active players (hitters and pitchers): career, season-by-season, and date-range stats, Standard/Advanced toggle. Next.js App Router, calls the MLB Stats API directly. Live at https://new-comparator.vercel.app/. ML phase (predicting next-season OBP) deferred.
  - **Well Played** — App Academy team project; Justin led a three-person SCRUM team.
- Experience: IT Administrator, Bella Baby Photography (remote, since July 2026) — Professional Development Hub/LMS features in JavaScript, HTML/CSS, Supabase. Student Intern, Office of the Vice Chancellor and Chief of Staff, Student Affairs, UC Santa Cruz (since Oct 2026). Server, Chili's, Valencia CA (Oct 2020 – Sep 2026).
- Undecided: headshot.

## Brand Commitments

Name: Justin Aitken. Links: github.com/Cuponk, linkedin.com/in/justinaitken, cuponk.github.io/portfolio.

Standing preference (chosen Nov 2026): the conventional developer-portfolio form, executed straight with no novelty concept. Craft bar: brittanychiang.com and leerob.com. Avoid: overhyped AI aesthetics (neon, glowing networks, buzzwords), gimmicks, and the generic hero + skills grid + card-row template.

## Evidence on Hand

Real: Snapcount held-out backtest metrics (source: `pipeline/reports/backtest_summary.json` in the Snapcount repo) and its public track record at /model, project names, stacks, scopes, Comparator live URL, education timeline, internships. Absent and must not be fabricated: per-projection factor breakdowns for Snapcount (the app has none), user counts, GPA, awards, testimonials. Any demonstration data shown (e.g. an example projection) must be labeled illustrative.

## Product Principles

1. Show the path, not a list: the bootcamp → math → UCSC → ML sequence is the argument.
2. Honest status over polish: in-progress work is labeled in progress; no invented numbers.
3. Every project says what it does, how it's built, and where to see it.
4. A screener should reach contact links within one scroll from anywhere.

## Accessibility & Inclusion

WCAG 2.2 AA; keyboard navigable; respects reduced motion.
