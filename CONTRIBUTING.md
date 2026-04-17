# Contributing to Soluturn

## What belongs here

This repository is for public design-system artifacts:

- foundation docs
- machine-readable tokens
- component specifications
- Figma references
- examples that explain usage

Implementation-specific code should stay in the implementation repository and only be referenced here when needed.

## Contribution Rules

- Keep the primary docs framework-agnostic.
- Update token exports when a foundation value changes.
- Update component specs when a component changes in meaning, anatomy, or states.
- Keep Figma references current when shared nodes move or are renamed.
- Do not add page-builder or one-off page layouts as first-class components.

## Pull Request Checklist

- Does the change improve or clarify the shared system?
- Are token changes reflected in `tokens/`?
- Are affected component specs updated?
- Are docs links still valid?
- Are WordPress-specific details kept inside `references/` rather than primary docs?

## Release Notes

Document outward-facing changes in [docs/changelog.md](./docs/changelog.md).
