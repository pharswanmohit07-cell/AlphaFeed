# AlphaFeed

AlphaFeed is a React/TypeScript frontend prototype for a social-trading style feed. It presents sample trader profiles and trade ideas, chart cards, market-style ticker UI, trader insights, and a configurable copy-rule drawer.

**Maintainer:** Rohit

## What the current code does

- Displays sample traders, posts, and trending assets from `src/data.ts`.
- Renders trade-idea cards with entry, target, stop, and lightweight chart visuals.
- Includes interactive trade charts and trader/portfolio-style UI.
- Shows a ticker with **simulated** price movement; it is not a live exchange feed.
- Provides a copy-rule drawer for editing local UI state. The drawer explicitly describes itself as a prototype and does not place orders or move funds.
- Shows on-chain detail panels using prototype verification data. The displayed hashes/blocks are not proof of real transactions.

This repository is currently frontend-only. There is no connected trading backend, wallet execution, verified on-chain transaction source, or real order routing in the current implementation.

## Tech stack

- React 18
- TypeScript
- Vite
- Tailwind CSS 3
- lightweight-charts
- lucide-react

## Run locally

Requirements: Node.js 22.x and npm.

```bash
npm install
npm run dev
```

Build and preview:

```bash
npm run build
npm run preview
```

## Important files

- `src/App.tsx`: main application shell and feed/navigation UI.
- `src/data.ts`: demo traders, sample trade ideas, and trending assets.
- `src/domain/trading.ts`: shared TypeScript data types.
- `src/components/InteractiveTradeChart.tsx`: chart presentation.
- `src/components/LiveTicker.tsx`: simulated market ticker.
- `src/components/CopyDrawer.tsx`: prototype copy-rule interface.
- `src/components/OnChainDetails.tsx`: prototype transaction detail panel.
- `src/hooks/usePerformanceMode.ts`: performance-mode state.
- `index.html`, `src/main.tsx`: Vite entry points.

## TODO

- Replace all demo trader and post data with an explicitly sourced backend feed.
- Integrate real market data only after adding validation, rate limits, and clear source attribution.
- Implement secure wallet and order workflows before describing any copy function as real trading.
- Populate on-chain fields from verified transaction receipts instead of prototype values.
- Add automated tests and clear product/legal disclosures before any production use.
