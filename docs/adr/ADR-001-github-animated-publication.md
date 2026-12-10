# ADR-001 — Pre-rendered Animated GitHub Publication

## Status

Accepted — Implemented

## Date

2026-12-10

## Context

Nexcorn requires a premium animated GitHub organization profile.

GitHub README publication does not provide a general-purpose
JavaScript or real-time 3D execution environment.

The design requires smooth animation, high color fidelity,
controlled optical effects, and independent source preservation.

## Decision

Use pre-rendered Animated WebP assets as the primary animated
publication format.

Publish the assets through Nexcorn/.github and its
profile/README.md entry point.

Retain static alternatives and independent editable project sources.

No application server or runtime rendering infrastructure is
required for the published profile.

## Alternatives Considered

### Static Images Only

Lower bandwidth requirements but no animated experience.

### Animated GIF

Established animation format with color fidelity and compression
limitations for complex rendered scenes.

### Animated SVG

Suitable for certain vector animations but not selected for the
final rendered visual compositions.

### Real-time Three.js or WebGL

Suitable for standalone web experiences but not directly executable
inside GitHub README publication.

### External Hosted Application

Supports richer interactions but introduces hosting requirements
and does not directly satisfy the Overview publication objective.

## Consequences

### Benefits

- Animated playback within the GitHub organization Overview.
- High color fidelity for complex rendered visuals.
- No application server dependency.
- No runtime rendering dependency.
- Independent editable source preservation.
- Straightforward repository-based publication.

### Trade-offs

- Pre-rendered animations are not interactive.
- Six animated assets total approximately 12.36 MiB.
- Playback behavior may vary according to browser settings.
- Visual revisions require regeneration of affected assets.

## Implementation Evidence

- Pull request: https://github.com/Nexcorn/.github/pull/2
- Merge timestamp: 2026-12-10T02:57:37Z
- Production release HEAD: cbd4c09d8c21c1c37506f1c2121e7f9b596c1841
- Production release TREE: 00d5a37bf46f7404effe913f605ffe2ee9bf4f85

Animation integrity was verified during release preparation.

Production tree integrity was verified after the squash merge.

The owner confirmed successful animation playback on the actual
GitHub organization Overview.

## Scope

This decision applies to the current GitHub organization profile.

It does not prescribe the rendering architecture of future Nexcorn
websites, applications, or products.
