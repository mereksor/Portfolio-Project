# mereksoriano.com

Source for my portfolio site: [mereksoriano.com](https://mereksoriano.com).

The site has my resume and write-ups of three projects:

- [ALICE](https://mereksoriano.com/projects/alice-edge-agent-governance): Best Design at DN Hacks 2026. A Raspberry Pi system that governs AI agent actions when a site loses its network connection.
- [American Electric Power internship](https://mereksoriano.com/projects/aep-internship): LLM tooling, document pipelines, and a robotics investment study from Summer 2026.
- [PCCW mentor matching](https://mereksoriano.com/projects/pccw-mentor-matching): matching algorithm and admin web app for the President's Council of Cornell Women.

This repo holds the site, not the project code. Most of that code is in private or employer-owned repos.

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind v4, MDX for project pages, Remotion for the animated explainers. Deployed on Vercel.

I built the site with LLM coding agents. `CLAUDE.md` and `docs/superpowers/` are the context and design notes from that work.

## Layout

```
content/projects/        project write-ups in MDX, with deep-dive sub-pages
src/app/                 routes: home, /projects, /resume
src/components/          UI components
src/components/mdx/      visuals embedded in the write-ups
src/lib/                 content loader and MDX rendering
public/documents/        downloadable resume PDF
```

## Run locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

```bash
npm run build
npm run lint
```

`npm run build` also runs the TypeScript check. There are no tests.

To set the canonical URL for a deploy, copy `.env.example` to `.env.local` and set `NEXT_PUBLIC_SITE_URL`.

## Adding a project

Add an `.mdx` file to `content/projects/` with `title`, `slug`, `description`, `date`, `tags`, `featured`, and `status` in the frontmatter. It appears on `/projects`, and on the homepage if `featured` is true.

## Contact

[mks258@cornell.edu](mailto:mks258@cornell.edu) or [LinkedIn](https://www.linkedin.com/in/merek-soriano).
