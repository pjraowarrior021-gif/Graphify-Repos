<p align="center">
  <img src="docs/images/hero-banner.jpg" alt="Graphify Repos — cross-repo knowledge graph" width="100%" />
</p>

<h1 align="center">Graphify Repos</h1>

<p align="center">
  An interactive map showing how all my public repositories connect — built with Graphify and hosted on GitHub Pages.
</p>

<p align="center">
  <a href="https://pjraowarrior021-gif.github.io/graphify-repos/"><img alt="Live Graph" src="https://img.shields.io/badge/Live_Graph-Open_Map-C2410C?style=flat-square&logo=githubpages&logoColor=white" /></a>
  <img alt="Graphify 0.9.133" src="https://img.shields.io/badge/Graphify-0.9.133-334155?style=flat-square" />
  <img alt="Nodes" src="https://img.shields.io/badge/Nodes-7,998-4D7C0F?style=flat-square" />
  <img alt="Edges" src="https://img.shields.io/badge/Edges-20,470-18181B?style=flat-square" />
</p>

<p align="center">
  <a href="https://pjraowarrior021-gif.github.io/graphify-repos/">Open Live Graph</a> ·
  <a href="GRAPH_REPORT.md">Full Audit Report</a> ·
  <a href="#whats-mapped">What's mapped</a> ·
  <a href="#view-locally">Run locally</a>
</p>

---

## Why this exists

When you juggle several side projects in different languages, it gets hard to remember which parts share ideas, packages, or structure. This repo bundles a single [Graphify](https://github.com/Graphify-Labs/graphify) (`0.9.133`) knowledge graph spanning all 6 of my public code repositories so you can browse everything in one place.

Because the full merged graph goes past 5,000 nodes, [`index.html`](index.html) shows the zoomed-out community view (**290 community nodes** and **894 cross-community edges**). For the full breakdown, open [`GRAPH_REPORT.md`](GRAPH_REPORT.md).

## What's mapped

| Repository | Nodes | Edges | Communities |
| :--- | ---: | ---: | ---: |
| [`AI-Resume-Builder`](https://github.com/pjraowarrior021-gif/AI-resume-builder) | 3,447 | 8,362 | 173 |
| [`Mirrora`](https://github.com/pjraowarrior021-gif/mirrora) | 1,925 | 5,641 | 74 |
| [`WhatsApp-AI-Assistant`](https://github.com/pjraowarrior021-gif/whatsapp-ai-assistant) | 1,850 | 4,840 | 87 |
| [`My-Portfolio-Website`](https://github.com/pjraowarrior021-gif/my-portfolio-website) | 786 | 1,595 | 40 |
| [`My-Repo`](https://github.com/pjraowarrior021-gif/My-repo) | 25 | 27 | 5 |
| [`My-First-Website`](https://github.com/pjraowarrior021-gif/My-First-Website) | 6 | 5 | 1 |

**Merged total:** 7,998 nodes · 20,470 edges · 290 communities (41 shared external nodes unified).

## View locally

It's a plain static site with no build step.

1. **Clone the repo**

   ```bash
   git clone https://github.com/pjraowarrior021-gif/graphify-repos.git
   cd graphify-repos
   ```

2. **Open it in a browser**

   Double-click `index.html`, or run a quick local server:

   ```bash
   npx serve .
   ```

## Files

- `index.html` — Interactive Cytoscape.js community graph viewer
- `cytoscape.min.js` — Bundled Cytoscape library so it works standalone
- `GRAPH_REPORT.md` — Generated Graphify audit report
- `.nojekyll` — Tells GitHub Pages to serve files directly
