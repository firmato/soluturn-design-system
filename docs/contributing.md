# Working on the System

## Source of Truth

This repository is the public design-system reference.

Behind the scenes, the current implementation source lives in the Soluturn theme and Figma library. Changes should be reflected here once they are stable enough to document publicly.

## Update Flow

1. Confirm the design decision in implementation and Figma.
2. Update token exports if foundation values changed.
3. Update component specs if anatomy, states, or guidance changed.
4. Update references if source paths or Figma nodes changed.
5. Document outward-facing changes in the changelog.

## Writing Guidance

- keep docs direct and portable
- avoid framework-specific phrasing in primary docs
- document intent, not only implementation
- keep examples representative rather than exhaustive
