# Changes — Job 96 (Feature iteration on Job 93)

All changes live in
[`packages/nextjs/app/_components/ClawdSearchApp.tsx`](./packages/nextjs/app/_components/ClawdSearchApp.tsx).
The smart contract is unchanged.

## A — Bump iNaturalist `per_page` to 200

The lobster list fetch now requests 200 observations per page instead of 30.

```ts
// before
?taxon_name=Homarus&photos=true&per_page=30&...
// after
?taxon_name=Homarus&photos=true&per_page=200&page=${page}&...
```

`fetchLobsterList()` was renamed to `fetchLobsterPage(page)` and now also
returns the raw (pre-photo-filter) result count so the UI can detect the last
page.

## B — Add "Load More" pagination

The lobster picker grid now has a **Load More** button at the bottom.

- First page is fetched on modal open and cached in `localStorage` with the
  existing 7-minute TTL.
- Pages 2+ are session-only (in component state, not `localStorage`) — keeps
  the cache simple, since the user is unlikely to deep-scroll then refresh.
- The button is disabled while a fetch is in flight and shows an inline
  spinner.
- When iNaturalist returns fewer than `per_page` raw results, that's treated
  as the last page and the button hides.
- Visible count (`{w.length} lobsters with photos`) updates as pages append.
- New observations are de-duped by `id` when merged into the existing list.

New state in `ChooseChampionModal`:

```ts
const [currentPage, setCurrentPage] = useState<number>(1);
const [hasMore, setHasMore] = useState<boolean>(true);
const [loadingMore, setLoadingMore] = useState<boolean>(false);
```

## C — Direct observation-ID / URL input

A compact input row above the lobster grid lets the user skip browsing:

- Text input + **Use** button (also submits on Enter).
- Parser accepts:
  - bare numeric ID: `12345`
  - URL forms: `https://www.inaturalist.org/observations/12345`,
    `inaturalist.org/observations/12345`, with or without protocol, `www`,
    trailing slash, or query string.
- On parse failure: inline error
  *"Couldn't parse — try a numeric ID or full iNat URL."*
- On parse success, fetches the observation via the existing
  `fetchObservation()` (same one used to render champions).
- If the observation 404s or has no allowed S3-hosted photo, inline error:
  *"That observation isn't available, has no photo, or its photo isn't on
  iNaturalist's open data CDN. Try another."*
- On success, sets `picked` directly — the user goes straight to the confirm
  panel, skipping the grid.

## D — Replace tagline for "Looks Most Like CLAWD Mascot"

```ts
// before
tagline: "Anthropic-y. Scarlet. Pixel-poet."
// after
tagline: "Dapper. Distinguished."
```

`title`, `emoji`, and `tooltip` are unchanged.
