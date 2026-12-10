# Three Roads: Choose Your Stack with AI
**Stack comparison and final decision — FlyRank AI Internship, Week 4**  
**Prepared by:** Md. Ikram Hossain  
**Portfolio direction:** Machine Learning / AI Engineering

## 1. My four constraints

- **Budget:** The complete build and hosting must be free. I will not depend on a paid domain, paid hosting, paid CMS, or paid database.
- **Current skill level:** I am a CSE student and an ML/AI learner. I can work with basic HTML and CSS, edit files, use Git/GitHub, and follow terminal instructions. I am still learning JavaScript and have not yet built a portfolio with a modern frontend framework, so I want to avoid unnecessary tooling.
- **Portfolio sitemap and content map:**

| Page | Sections in order | Case / proof and CTA |
|---|---|---|
| Home | One-line claim; short intro; featured project preview; skills/tools snapshot; contact strip. | Lead with Content Refresh / Review Priority Scoring. CTA: **Explore the content-review project.** |
| Projects | Project list; problem and decision; data and method; evaluation/limitations; links. | Featured content-page review prioritization case. CTA: **View project details.** |
| About | ML focus; working principles; tools and learning; current direction. | Explain problem framing, data checks, leakage prevention, and human-in-the-loop decisions. CTA: **Explore my work.** |
| Contact | Short invitation; public contact method; GitHub profile. | Invite project discussion or collaboration. CTA: **Get in touch.** |

- **Display needs:** The portfolio must show readable long-form case studies, real screenshots of notebook or analysis outputs, a simple workflow diagram, and links to the GitHub repository/notebooks. Charts and project screenshots can be embedded as ordinary images. The repository remains the source of code; a live interactive ML demo is not required. I must not use fabricated metrics or AI-generated images as evidence of my actual work.
- **Dynamic/backend need:** Not yet. The current portfolio only needs static pages, images, text, and external links. No server, login, database, or dynamic API is required.

## 2. Three stack options (simplest to most powerful)

| Option | Build method | Free hosting / backend | Real trade-off |
|---|---|---|---|
| **1. Plain static site (selected)** | HTML + CSS, with small vanilla JavaScript only if needed. Edit the existing `index.html` and `style.css`; add pages or sections and an assets folder. | GitHub Pages free URL. Static hosting; no server or database. | **Gain:** simplest workflow, direct control, fast loading, no build step. **Sacrifice:** more manual page structure and repeated markup as the site grows. |
| **2. Astro static site** | Astro components and layouts; Markdown/MDX for case studies; CSS for styling. Build static HTML output. | GitHub Pages or Cloudflare Pages free static hosting. No backend needed for this portfolio. | **Gain:** reusable layouts and easier content management for multiple case studies. **Sacrifice:** Node/npm setup, framework concepts, build configuration, and another layer to debug. |
| **3. Next.js application** | React + Next.js, reusable components, optional API routes and future CMS integration. | Vercel Hobby free tier for eligible personal/non-commercial use, subject to plan limits. Backend is optional now but available later. | **Gain:** strongest path to interactive features and future full-stack growth. **Sacrifice:** more concepts, dependencies, configuration, deployment constraints, and ongoing updates. Unnecessary for a static portfolio today. |

## 3. Pressure test and decision

**What becomes restrictive in the simplest option?**  
Plain HTML/CSS does not provide built-in reusable components or content collections. If I add many case studies, I will need to maintain navigation, repeated page structure, and links manually. This is manageable for the four-page sitemap and a small number of projects, but it could become repetitive if the portfolio grows substantially.

**What would I maintain with the most powerful option?**  
Next.js would add Node dependencies, package updates, framework conventions, build/deployment settings, and potentially API/security concerns if I later add server features. Those tasks do not improve the current static showcase enough to justify the overhead.

**Can I finish in two weeks?**  
Yes. The selected stack is already started and deployed as a minimal page. The current repository contains `index.html`, `style.css`, and `README.md`. The remaining work is to build the Home, Projects, About, and Contact content, add genuine project evidence, and check the result on desktop and mobile. This is a realistic two-week scope if I keep the site static.

**Does it show my work the way it needs to be shown?**  
Yes, for the current scope. Static pages can display the project narrative, real notebook screenshots, charts, a workflow diagram, and clickable GitHub/Colab links. Visitors can inspect the code in GitHub. An embedded live ML application is not necessary at this stage.

**Can I maintain this?**  
Yes. I can edit HTML/CSS, add image files, commit, and push changes with the Git workflow I already use. There is no framework upgrade cycle or server to operate.

**Does it show my work well?**  
Yes, once I add the planned case-study content and genuine evidence. The current live page is only a near-blank placeholder, so the full showcase is not complete yet. I will not claim the finished portfolio exists until those sections and evidence are published.

## 4. Final choice and rejected options

**I choose Option 1: plain HTML + CSS (with vanilla JavaScript only if needed), hosted on GitHub Pages.** It is free for this public static portfolio, matches my current skill level, and is already the stack used by my starter repository. I can build the four-page content map without a backend, database, paid service, or complex build process.

**Why I rejected Astro:** It would make repeated case-study layouts cleaner, but that benefit is not yet worth learning and maintaining a build system for a small portfolio.

**Why I rejected Next.js:** It is powerful and useful for future applications, but the current portfolio does not need server rendering, APIs, authentication, or database features. Choosing it now would add avoidable complexity.

**Backend decision: Not yet.** A static site fully covers my present needs. I will reconsider a backend only if I later need user accounts, a database, a private dashboard, or server-side functionality.

## 5. Current implementation and next checks

- **Starter repository:** https://github.com/ikram032/ikram-portfolio
- **Live placeholder:** https://ikram032.github.io/ikram-portfolio/

I checked the existing repository structure and source: it currently has `index.html`, `style.css`, and `README.md`, with no framework or package dependencies. The live placeholder proves the selected static deployment path is in place; it does not yet prove the completed portfolio showcase.

Before calling the portfolio complete, I will add the four mapped pages/sections; capture real notebook and repository screenshots; include only measured results after running the relevant notebook; verify every project link; and test desktop and mobile layouts.

**My decision in one sentence:** I choose plain HTML/CSS on GitHub Pages because it is free, already working, easy for me to maintain, and sufficient to present my current ML case study honestly; I do not need a backend yet.

---
*Prepared from my Week 3 portfolio content map and image plan, my current public portfolio repository, and the Week 4 assignment brief. This rationale records a stack decision; it does not claim that the full portfolio build is finished.*
