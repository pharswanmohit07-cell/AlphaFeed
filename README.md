# AlphaFeed

A React and TypeScript frontend prototype for exploring a social-trading style feed with sample trader profiles and trade ideas.

## Purpose and audience

AlphaFeed is a UI prototype for developers exploring feed design, chart presentation, and interactive trading-related interfaces. It does not provide real trading, order execution, or wallet functionality.

## Features

- Sample trader profiles, posts, and trending assets.
- Trade-idea cards with entry, target, stop, and chart visuals.
- Interactive chart presentation.
- Simulated ticker movement (not a live exchange feed).
- Copy-rule drawer that edits local UI state only.
- Prototype on-chain detail panels; displayed values are not verified transaction evidence.

The repository is frontend-only. It has no connected trading backend, wallet execution, verified on-chain transaction source, or real order routing in the current implementation.

## Tech stack

- React 18
- TypeScript
- Vite
- Tailwind CSS 3
- lightweight-charts
- lucide-react

## Screenshots and demo

No dedicated screenshot or verified live demo URL was found in the repository. TODO: add a screenshot or a tested demo link.

## Prerequisites

- Node.js
- npm

## Install and run

From the repository root:

```bash
npm install
npm run dev
```

Build and preview:

```bash
npm run build
npm run preview
```

These commands match the scripts declared in `package.json`.

## Environment variables

No application environment variables were identified in the current frontend source/configuration scan.

## Tests

No automated test script or test directory was identified in the current repository scan.

## Project status

Frontend prototype / in progress. Demo data and local-only interaction flows are intentional limitations; backend, real market data, wallet operations, and verified transaction sourcing are not implemented.

## License

An MIT license is proposed in the separate open [PR #1](https://github.com/pharswanmohit07-cell/AlphaFeed/pull/1). It is not yet merged into the default branch.
