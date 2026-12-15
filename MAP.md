# portfolio map

Last session: 2026-12-15, homepage and resume page (ONR capstone, AI research and independent projects added).

Legend: green = done.

```mermaid
flowchart TD
  visitor([Recruiter in browser])

  subgraph pages [Pages: src/app]
    home["/ homepage<br/>hero, Now cards, log, contact"]
    projects["/projects index<br/>TagFilter"]
    detail["/projects/[slug] and [sub]<br/>case studies"]
    resume["/resume<br/>hand-coded TSX"]
  end

  subgraph ui [Components]
    shared[Header, Footer, ProjectRow,<br/>StatusBadge, motion]
    mdxui[mdxComponents registry<br/>diagrams, cards]
    remotion[Remotion players<br/>lazy, client only]
  end

  subgraph content [Content]
    loader[lib/content.ts<br/>gray-matter]
    renderer[lib/mdx.ts<br/>compileMDX + shiki]
    files[(content/projects/*.mdx)]
  end

  pdf[(public/documents/resume.pdf)]
  vercel[Vercel]

  visitor --> home & projects & resume
  home & projects --> detail
  home -->|featured projects| loader
  projects -->|all projects| loader
  detail -->|project by slug| loader
  loader -->|frontmatter + body| files
  detail -->|MDX source| renderer
  renderer -->|custom elements| mdxui
  mdxui --> remotion
  home & projects --> shared
  home & resume -->|download| pdf
  vercel -.->|auto-deploys main| home

  classDef done fill:#d7f0dd,stroke:#2f7d46,color:#12301c
  class home,projects,detail,resume,shared,mdxui,remotion,loader,renderer,files,pdf,vercel done
```
