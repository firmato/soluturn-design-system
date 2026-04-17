# Soluturn Design System

Soluturn is a framework-agnostic design system for commerce, editorial, and portfolio experiences.

This repository packages the current Soluturn visual language into portable documentation, machine-readable tokens, and component specifications. It is intended to be the public-facing design-system reference, while implementation details in the WordPress theme remain secondary source material.

## What is in this repo

- `docs/`: foundations, accessibility, contribution guidance, and changelog process
- `tokens/`: machine-readable design tokens split by family
- `components/`: individual component specifications
- `references/`: Figma links and source mapping back to implementation systems
- `examples/`: lightweight examples and preview guidance

## Quick Links

- [Foundations](./docs/foundations.md)
- [Component Index](./docs/components.md)
- [Accessibility](./docs/accessibility.md)
- [Contributing](./docs/contributing.md)
- [Figma Reference](./references/figma.md)
- [Source Mapping](./references/source-mapping.md)

## Design Principles

- Soft borders, hard edges: use crisp layout structure with restrained rounding.
- Utility without clutter: interfaces should feel calm, direct, and easy to scan.
- Editorial clarity: typography and spacing should support reading as much as browsing.
- Commerce confidence: interactive states should be obvious, stable, and accessible.
- System over one-offs: reusable patterns matter more than page-specific styling tricks.

## System Shape

The system currently documents:

- Foundations: color, typography, spacing, layout, and radius
- Shell: header, footer, site notice
- Components: button, accordion, input, banner, rating
- Marketing: masthead
- Commerce: product grid, product card, cart layout, cart summary
- Content: post meta

## Token Overview

The token source is split by family for easier consumption:

- [colors](./tokens/colors.json)
- [spacing](./tokens/spacing.json)
- [typography](./tokens/typography.json)
- [layout](./tokens/layout.json)
- [radius](./tokens/radius.json)
- [combined index](./tokens/index.json)

## Component Overview

Each component spec includes:

- purpose
- anatomy
- tokens used
- states and variants
- spacing and sizing guidance
- content rules
- accessibility expectations
- Figma references

See the full list in [docs/components.md](./docs/components.md).

## Figma

The active reference library is documented in [references/figma.md](./references/figma.md).

## Publishing Notes

This repository is designed to be public and README-first. If it is assembled locally before GitHub access is available, it can be published later with:

```bash
git init -b main
git add .
git commit -m "Initial Soluturn design system"
gh repo create soluturn-design-system --public --source=. --remote=origin --push
```

If `gh` is unavailable, create the repository in GitHub first and then push manually.
