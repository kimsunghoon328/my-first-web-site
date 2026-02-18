# CLAUDE.md

This file provides guidance for AI assistants (e.g., Claude Code) working with this repository.

---

## Project Overview

**WEB1** is a minimal educational static website built with plain HTML. It was created to practice the fundamentals of HTML structure, internal navigation, and basic content markup. There is no build system, no package manager, no CSS framework, and no JavaScript.

---

## Repository Structure

```
my-first-web-site/
├── index.html      # Landing / home page ("WEB1 - Welcome")
├── 1.html          # Topic page: HTML
├── 2.html          # Topic page: CSS  (placeholder content)
├── 3.html          # Topic page: JavaScript  (placeholder content)
└── coding.jpg      # Full-width hero image used on every page
```

There are **no** configuration files, dependency manifests, or tooling of any kind.

---

## Page Structure & Conventions

Every page follows the same template:

```html
<!doctype html>
<html>
<head>
  <title>WEB1 - <PageName></title>
  <meta charset="utf-8">
</head>
<body>
  <h1><a href="index.html">WEB</a></h1>   <!-- site-wide heading, links home -->
  <ol>
    <li><a href="1.html">HTML</a></li>
    <li><a href="2.html">CSS</a></li>
    <li><a href="3.html">JavaScript</a></li>
  </ol>
  <h2><SectionTitle></h2>
  <p>…body content…</p>
  <img src="coding.jpg" width="100%">
  <p>…body content…</p>
</body>
</html>
```

Key conventions:
- `<!doctype html>` (HTML5, lowercase) on every page.
- `<meta charset="utf-8">` declared in `<head>`.
- The `<h1>` is always the site name "WEB" and always links back to `index.html`.
- Navigation is an `<ol>` (ordered list) with relative links.
- External links use `target="_blank"` and a descriptive `title` attribute.
- `coding.jpg` is embedded on every page at `width="100%"`.
- No inline styles, no `<style>` blocks, no external stylesheets, no `<script>` tags.

---

## Current Content State

| File        | `<h2>` heading | Body content                          |
|-------------|----------------|---------------------------------------|
| index.html  | WEB            | HTML intro paragraph + image          |
| 1.html      | HTML           | HTML intro paragraph + image          |
| 2.html      | CSS            | Placeholder (same text as 1.html)     |
| 3.html      | JavaScript     | Placeholder (same text as 1.html)     |

`2.html` and `3.html` contain placeholder content — only the `<title>` and `<h2>` differ from `1.html`. Their body text has not been updated with CSS- or JavaScript-specific content yet.

---

## Development Workflow

### Prerequisites

None. This is a zero-dependency project.

### Running Locally

Open any `.html` file directly in a browser, or serve the directory with any static file server, for example:

```bash
# Python 3
python3 -m http.server 8080

# Node (npx)
npx serve .
```

Then visit `http://localhost:8080`.

### Making Changes

1. Edit the relevant `.html` file(s) directly.
2. Reload the browser to verify changes.
3. Commit with a clear message describing what changed.

### Adding a New Topic Page

Follow the existing template:
1. Create `<n>.html` (next number in sequence).
2. Copy the full template from an existing page.
3. Update `<title>`, `<h2>`, and body content.
4. Add a `<li><a href="<n>.html">TopicName</a></li>` to the `<ol>` nav in **every** existing page (including `index.html`).

---

## Testing & Linting

There is no automated test suite or linter configured. Manual checks to perform before committing:

- Open each page in a browser and verify navigation links work.
- Confirm `coding.jpg` renders on each page.
- Validate HTML at https://validator.w3.org/ if desired.
- Check that `<meta charset="utf-8">` is present on any new page.

---

## Git History

| Commit   | Author           | Date        | Message              |
|----------|------------------|-------------|----------------------|
| e538c69  | kimsunghoon328   | Feb 7, 2022 | 웹사이트 완성 (Website complete) |

Default branch: `master`

---

## What AI Assistants Should Know

- **No build step required.** Never suggest running `npm install`, `yarn`, or any build command — there is nothing to install or build.
- **No linter/formatter.** Do not add or reference ESLint, Prettier, or similar tools unless the user explicitly requests them.
- **Preserve the shared template.** Any new page must include the full `<h1>` + `<ol>` navigation block so all pages stay in sync.
- **Navigation must be updated everywhere.** Adding a new page requires updating the `<ol>` nav in all existing `.html` files.
- **Placeholder pages exist.** `2.html` and `3.html` have placeholder body text. Do not treat their content as canonical descriptions of CSS or JavaScript.
- **Encoding.** The repository uses UTF-8. The original commit message is in Korean (웹사이트 완성). Preserve UTF-8 compatibility when editing.
- **No external dependencies.** Do not introduce `<link>` stylesheets, `<script src="...">` tags, or any CDN references unless the user explicitly requests them.
