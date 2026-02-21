# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file static personal portfolio website (`index.html`). No build tools, frameworks, or package managers are used — the file is ready to open directly in a browser or serve via any static host.

## Serving Locally

```bash
python -m http.server 8000
# or
npx http-server .
```

## Architecture

Everything lives in `index.html`:
- **Embedded CSS** at the top using CSS custom properties (variables) for the green color palette
- **Semantic HTML sections**: nav → hero → about → experience → volunteer → publications → education → recognition → contact → footer
- **No JavaScript**

### Responsive Design
- Mobile breakpoint at 600px
- Layout uses CSS Grid and Flexbox
- Fixed navigation header with smooth scrolling to anchor sections

### Theming
Colors are defined as CSS variables at the `:root` level — change them there to retheme the whole site.
