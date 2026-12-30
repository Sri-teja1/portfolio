# Developer Portfolio

**Responsive single-page engineering portfolio**

`HTML` · `CSS` · `JavaScript` · `GitHub Pages`

[View live portfolio](https://sri-teja1.github.io/portfolio/) · [Overview](#overview) · [Architecture](#architecture) · [Local setup](#local-setup) · [Verification](#verification)

## Overview

A single-page portfolio that showcases my software engineering experience, selected projects, technical toolkit and education. It uses native web technologies without requiring a framework or build pipeline.

**Status:** Published through GitHub Pages.

## Features

- Responsive layouts with interactive project cards
- Organized experience, skills, education and certifications
- Project descriptions and technology tags
- Section navigation and professional contact shortcuts
- Lightweight static implementation

## Tech stack

| Layer | Technology |
| :--- | :--- |
| Structure | HTML5 |
| Styling | CSS, responsive layout |
| Interactivity | Vanilla JavaScript |
| Typography | Inter, JetBrains Mono |
| Hosting | GitHub Pages |

## Architecture

```mermaid
flowchart LR
    A[Browser] --> B[index.html]
    B --> C[HTML content]
    B --> D[CSS layout and styling]
    B --> E[JavaScript interactions]
```

## Repository structure

```text
portfolio/
├── index.html  # Page content, styling and interactions
└── README.md   # Documentation
```

## Local setup

```bash
git clone https://github.com/Sri-teja1/portfolio.git
cd portfolio
open index.html
```

The last command is for macOS. On other operating systems, open `index.html` in a modern browser.

## Configuration

Content and styling are defined in `index.html`. No environment variables, API keys or frontend dependencies are required.

## Verification

Check desktop and mobile layouts, project-card interactions, navigation, contact links and repository links. View the [GitHub Pages deployment history](https://github.com/Sri-teja1/portfolio/actions).

## Deployment

Hosted via GitHub Pages: [sri-teja1.github.io/portfolio](https://sri-teja1.github.io/portfolio/).

## Limitations

The site is a static portfolio, not a backend application. Separate project repositories document their own runtime and deployment requirements.

---

**Developed by Sri Teja Kale** · [GitHub profile](https://github.com/Sri-teja1) · [LinkedIn](https://www.linkedin.com/in/sritejakale/)
