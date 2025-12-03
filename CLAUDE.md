# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository contains HTML presentations built with Reveal.js (loaded via CDN). No build tools or package managers are required.

## Development

Open any `.html` file directly in a browser to view the presentation. Use any local HTTP server for development if needed:

```bash
python -m http.server 8000
```

## Presentation Structure

Presentations use Reveal.js 5.x with:
- CDN-hosted CSS and JS (no local dependencies)
- Custom CSS variables for theming (`--primary`, `--accent`)
- Fragment-based animations for progressive reveals
- Various slide transitions (zoom, fade, convex, concave, slide)

Each presentation should have an accompanying `[name]_notes.md` file containing speaker notes and talking points for each slide.
