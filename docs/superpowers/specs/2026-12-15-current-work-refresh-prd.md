# PRD: Current work refresh

Date: 2026-12-15. Status: approved.

## Problem

The site's current work section was out of date: it listed the M.Eng. project topic as "to be announced" although the work has started. Recruiters hiring for Summer 2027 should see what Merek is doing now and next.

## Requirements

1. The current work section reflects academic and personal work only.
2. The homepage and resume page show three items: the M.Eng. capstone, applied AI research, and independent projects.
3. The capstone is described as student work, Dec 2026 to May 2027, by area only.
4. No new project pages and no course list.

## Content

| Item | Timing | What the site says |
|---|---|---|
| AI Capstone Project | Dec 2026 - May 2027 | Student project under Cornell's contract with the Office of Naval Research (ONR): AI evaluation tools and simulations supporting operations and logistics tooling. Areas: LLM evaluation, harness evaluation, simulation, GitHub Actions, logistics. |
| Applied AI Research | Ongoing | Student research with Professor Manzoor on AI agents and digital twins. Now in early design, culminating in a longer simulation and evaluation, with a long-form blog post coming next semester. |
| Independent Projects | In the pipeline | Several applied AI projects, not named yet. |

## Decisions

- The contact section speaks to hiring only. The email button stays.
- The homepage cards use three columns on desktop and stack below the `lg` breakpoint.
- In-progress work is described at a high level.

## Out of scope

The capstone write-up and the research blog post (next semester at the earliest), a coursework section, and the resume PDF.

## Acceptance criteria

- `npm run lint` and `npm run build` pass.
- `src/` contains no outdated current work copy.
- `/` and `/resume` have no horizontal overflow at phone, tablet and desktop widths.
