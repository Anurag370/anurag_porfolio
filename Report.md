# Project Report — Anurag.dev Portfolio

A personal developer portfolio site. This report covers what the project uses, why each piece is chosen, how data and rendering flow through the system, and where each part runs.

---

## 1. What the project is

A fully static, content-driven portfolio website for a full-stack / aspiring AI engineer. It presents identity, skills, projects, achievements, experience, open-source work, blog posts, and a contact form.

**Core design principle:** every word, project, skill, and link on the site comes from typed configuration files (`src/config/*`) or MDX files (`src/content/blog/*`). React components never hardcode personal copy — personalising the site never means editing a component.

**Honesty principle:** achievements/experience ship empty with designed empty states, project drafts are marked as drafts, social links are hidden until real URLs exist, and the contact form never fakes a "sent" state.

---

## 2. Tech stack and why

| Technology | Role | Why it was chosen |
|---|---|---|
| **Next.js 16 (App Router)** | Framework, routing, SSR/SSG, metadata, API routes | File-system routing, static prerendering via `generateStaticParams`, built-in SEO metadata/OG/sitemap, and a server-side API route for contact — all without a separate backend. |
| **React 19** | UI rendering | Current stable React; pairs with Next.js App Router and server components. |
| **TypeScript (strict)** | Type safety | Typed content models in `src/types` keep config files honest — a typo in a project entry or skill level fails the build, not at runtime. |
| **Tailwind CSS v4** | Styling | Utility-first styling with design tokens as CSS variables; v4's `@theme` maps tokens to classes (`bg-bg`, `text-ink`, `text-accent`…). Loaded via `@tailwindcss/turbopack`. |
| **Motion (Motion for React)** | Animations | Scroll reveals, filter transitions, animated nav indicator. Respects `prefers-reduced-motion`. |
| **next-themes** | Light/dark theme | Class-based theme switching with no flash on load; `suppressHydrationWarning` on `<html>`. |
| **next-mdx-remote** | Blog rendering | Compile MDX files at request/build time (`compileMDX` from `next-mdx-remote/rsc`) — one file = one post, no CMS. |
| **gray-matter** | Frontmatter parsing | Extracts YAML frontmatter (`title`, `date`, `tags`, `draft`…) from `.mdx` files. |
| **Lucide React** | Icons | Tree-shakeable icon set used across sections, buttons, badges. |
| **clsx + tailwind-merge** | Class utilities | `cn()` helper merges conditional Tailwind classes without conflicts. |
| **sharp** (dev) | Image processing | Used by `scripts/generate-icons.mjs` to regenerate favicon/manifest PNGs from the SVG logo. |
| **pnpm** | Package manager | Fast, disk-efficient installs; `pnpm-lock.yaml` pins the tree. |
| **ESLint 9 + eslint-config-next** | Linting | Enforces Next.js and TypeScript rules (`pnpm lint`). |

**Deliberately absent:** no database, no CMS, no API keys in the browser. The only external network calls are the optional GitHub public API (server-side) and the optional contact endpoint (server-side).

---

## 3. Project structure (high level)

```
src/
├─ app/                  # App Router: pages, layout, metadata, API, SEO files
│  ├─ layout.tsx         # Root layout: fonts, theme, header/footer, JSON-LD
│  ├─ page.tsx           # Home — assembles sections from config
│  ├─ blog/              # Blog index + [slug] article pages
│  ├─ projects/[slug]/   # Project case-study pages
│  ├─ api/contact/       # Server-side contact endpoint
│  ├─ sitemap.ts, robots.ts, opengraph-image.tsx, manifest.ts
│  └─ loading.tsx, not-found.tsx
├─ components/
│  ├─ layout/            # SiteHeader, SiteFooter, ThemeToggle, BackToTop
│  ├─ sections/          # Hero, About, Skills, Projects, OpenSource, Contact…
│  ├─ projects/, blog/, contact/, ui/, brand/, skills/
├─ config/               # ← ALL personal content (typed, single source of truth)
├─ content/blog/*.mdx    # Blog posts (one file per post)
├─ lib/                  # blog, github, validation, format, file, utils
└─ types/                # Shared TypeScript content models
```

---

## 4. Architecture and data flow

### 4.1 Content layer (build-time / request-time data)

```
src/types/content.ts          ← defines the shapes (SiteConfig, Project, Skill…)
        ↑ validated by
src/config/*.ts               ← actual content (site, about, skills, projects…)
        ↑ consumed by
src/components/**             ← render the content, never invent it
```

- **`src/types/content.ts`** is the contract. Every config file is typed against it.
- **`src/config/site.ts`** holds identity, availability pill, résumé path, theme default, and the **section list** (`{ id, enabled, order }`) that drives the home page.
- Other config files (`skills.ts`, `projects.ts`, `achievements.ts`, `experience.ts`, `learning.ts`, `open-source.ts`, `social-links.ts`, `navigation.ts`, `about.ts`) each own one domain.
- Empty arrays / empty strings degrade gracefully: empty social links never render, empty timelines show `EmptyState`, missing résumé PDF hides the download button.

### 4.2 Home page flow (`src/app/page.tsx`)

```
site.sections (config)
  → filter(enabled)
  → sort by order
  → renderSection(id, index)  // switch over SectionId
  → <Hero /> always first, then ordered sections
```

1. `page.tsx` reads `site.sections`, filters enabled entries, sorts by `order`.
2. A `switch` maps each `SectionId` to its component (`About`, `Skills`, `Projects`, …).
3. The `index` prop drives automatic heading numbering (`01 — About`, `02 — Skills`…).
4. Reordering or hiding a section is a one-line config change — no component edits.

**Section render path (example: Open Source):**

```
OpenSource.tsx (async server component)
  → fetchGithubData()          // src/lib/github.ts — public API, 24h cache, 6s timeout
  → null on any failure
  → render live repos  OR  config highlights  OR  EmptyState
```

### 4.3 Blog flow (file-based MDX)

```
src/content/blog/*.mdx
  → lib/blog.ts: listMarkdownFiles() + gray-matter (parse frontmatter)
  → getAllPosts()  →  /blog index (BlogExplorer: search + tag filter)
  → getPostBySlug(slug)
       → gray-matter strips frontmatter
       → next-mdx-remote/rsc compileMDX() compiles body to React
       → custom <a> component forces target="_blank"
  → /blog/[slug] page (generateStaticParams + generateMetadata)
```

- **Drafts** (`draft: true`) are excluded from lists, search, and sitemap, but still build so they can be previewed by direct URL.
- Reading time is estimated from raw source (`estimateReadingTime`).
- Sitemap (`src/app/sitemap.ts`) includes home, blog index, visible projects, and published posts only.

### 4.4 Project detail flow

```
src/config/projects.ts
  → visibleProjects()
  → generateStaticParams()  // one route per enabled project
  → dynamicParams = false   // unknown slugs → 404
  → ProjectPage reads project by slug
  → renders problem/solution/contribution/features/challenges/caseStudy/metrics
     + ProjectVisual (screenshot or generated brand visual from accent hue)
```

### 4.5 Contact form flow (client → API → optional external endpoint)

```
ContactForm.tsx ("use client")
  → client-side validateContact()  // instant inline errors
  → POST /api/contact  { name, email, message, company(honeypot) }
       │
       ├─ honeypot filled        → fake { ok: true } (spam bots get nowhere)
       ├─ invalid payload        → 400 + field errors
       ├─ CONTACT_ENDPOINT set   → forward JSON to Formspree/Resend/etc.
       │                            (+ optional Bearer token), 10s timeout
       └─ no endpoint            → { ok: true, mailto: "..." } pre-filled draft
                                    → form opens visitor's email client
```

- **Why:** works with zero configuration (mailto fallback), and upgrades to real delivery by setting server-only env vars — never `NEXT_PUBLIC_*`.
- Validation lives in `src/lib/validation.ts` and runs **twice**: client for UX, server for security.

### 4.6 Theme flow

```
site.theme.default (config)
  → ThemeProvider (next-themes, attribute="class")
  → <html suppressHydrationWarning>
  → .dark class toggled by ThemeToggle
  → CSS variables in globals.css (:root light / .dark dark)
  → @theme inline maps them to Tailwind utilities
```

### 4.7 Header / navigation flow

- `SiteHeader` is a client component: scroll-spy via `IntersectionObserver` highlights the active section; hash links resolve to `/#section` on sub-pages; mobile menu with focus handling and Escape-to-close.
- Nav items come from `navigation.ts`; hash items auto-hide when their section is disabled in `site.ts`.

---

## 5. Where each part runs

| Part | Runtime | File(s) |
|---|---|---|
| Root layout, fonts, metadata, JSON-LD | **Server** (RSC) | `src/app/layout.tsx` |
| Home page section assembly | **Server** | `src/app/page.tsx` |
| Most sections (About, Skills, Projects, OpenSource…) | **Server** (async RSC where they fetch) | `src/components/sections/*` |
| Header, mobile menu, theme toggle, scroll spy | **Client** (`"use client"`) | `src/components/layout/*` |
| Contact form (state, validation UX) | **Client** | `src/components/contact/ContactForm.tsx` |
| Contact API (validation, forwarding, mailto fallback) | **Server** (Route Handler) | `src/app/api/contact/route.ts` |
| Blog listing + MDX compile | **Server** | `src/app/blog/*`, `src/lib/blog.ts` |
| Project case-study pages | **Server** (static prerender) | `src/app/projects/[slug]/page.tsx` |
| GitHub stats fetch | **Server** (RSC, cached 24h) | `src/lib/github.ts` |
| SEO files (sitemap, robots, OG image, manifest) | **Server** (build/request) | `src/app/sitemap.ts`, `robots.ts`, `opengraph-image.tsx`, `manifest.ts` |
| Design tokens / global styles | **CSS** | `src/app/globals.css` |
| Icon regeneration script | **Node (build tooling)** | `scripts/generate-icons.mjs` (`pnpm icons`) |

**Rendering mode:** the portfolio is a fully static site. `next.config.ts` keeps `cacheComponents: false` and relies on `generateStaticParams` + `dynamicParams = false` for project/blog routes. The only dynamic server piece is the contact API route (and optionally the GitHub fetch, which is revalidated every 24 hours).

---

## 6. Build, scripts, and quality gates

| Command | Purpose |
|---|---|
| `pnpm dev` | Dev server with hot reload (Turbopack) |
| `pnpm build` | Production build (includes TypeScript checks) |
| `pnpm start` | Serve production build |
| `pnpm lint` / `lint:fix` | ESLint (Next + TS rules) |
| `pnpm typecheck` | `next typegen && tsc --noEmit` |
| `pnpm icons` | Regenerate favicon/manifest PNGs from the SVG logo |

**Configuration:** `next.config.ts` wires `@tailwindcss/turbopack` for CSS and disables PPR-style caching. Env vars are documented in `.env.example` (`CONTACT_ENDPOINT`, `CONTACT_API_KEY` — server-only).

---

## 7. SEO, accessibility, and performance notes

- **SEO:** per-page `generateMetadata` with canonical URLs, auto-generated Open Graph image (local TTF fonts — no external font fetch at build), `sitemap.xml`, `robots.txt`, web manifest, and `Person` / `BlogPosting` JSON-LD.
- **Accessibility:** skip-to-content link, semantic landmarks, one `h1` per page, visible focus states, `aria-current` nav, `role="alert"` form errors, descriptive alt text.
- **Performance:** static HTML for all content pages, `next/font` for Poppins/JetBrains Mono (no layout shift), images via `sharp` tooling, Motion animations gated by `prefers-reduced-motion`.
- **Resilience:** GitHub API failures never break the build (null → fallback → empty state); contact form never claims success it didn't achieve.

---

## 8. Content lifecycle (how to change what)

| Goal | Edit |
|---|---|
| Name, tagline, email, section order/hide | `src/config/site.ts` |
| Biography | `src/config/about.ts` |
| Skills + levels | `src/config/skills.ts` |
| Projects (add = copy entry, change slug) | `src/config/projects.ts` |
| Achievements / experience timelines | `src/config/achievements.ts`, `experience.ts` |
| "Now" section | `src/config/learning.ts` |
| GitHub live stats + highlights | `src/config/open-source.ts` |
| Social links (empty href = hidden) | `src/config/social-links.ts` |
| Header/footer nav | `src/config/navigation.ts` |
| Publish a blog post | Drop `src/content/blog/my-post.mdx` |
| Contact delivery | Set `CONTACT_ENDPOINT` in `.env.local` |
| Theme default | `site.theme` in `site.ts` + tokens in `globals.css` |

---

## 9. Summary

**What it uses:** Next.js 16 App Router + React 19 + TypeScript + Tailwind v4 + Motion + next-themes + next-mdx-remote, with all personal content in typed `src/config` files and MDX blog posts.

**Why:** a zero-CMS, zero-database portfolio that is fully static, SEO-ready, accessible, and safe to personalise — content is data, components are dumb renderers, and every external dependency (GitHub API, contact endpoint) fails soft.

**Flow:** config/types → server components render sections → client islands handle interactivity (header, form, theme) → one server API route handles contact → static HTML ships for everything else.

**Where it runs:** almost entirely at build time as static pages; client-side only for navigation/theme/form UX; server-side only for the contact route and optional GitHub fetch.
