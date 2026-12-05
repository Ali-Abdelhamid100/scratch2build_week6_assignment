## Summary of Changes

- Public API chosen: `[API Name & Base URL]`
- Implemented asynchronous fetch wrapper with `response.ok` and `try/catch/finally` in `js/apiService.js`
- Connected Loading, Empty, Success, and Error UI states + live search/filter in `js/app.js`

## Concept Explanation (Mandatory — 2 Sentences Minimum)

*Answer in your own words: Why does JavaScript's `fetch()` API require an explicit `if (!response.ok)` check in addition to a `try/catch` block, and what happens to your UI if you forget the `finally` block or error boundary?*

> [Write your 2-sentence explanation here]

## DevTools Verification Checklist

- [ ] Tested under Chrome DevTools **Network → Slow 3G** (visible Loading spinner/skeleton appears)
- [ ] Tested with an invalid endpoint URL (HTTP 404 caught cleanly and Error banner renders with Retry button)
- [ ] Searched a non-existent keyword (Empty state message renders without console errors)
- [ ] Completed at least 1 constructive inline peer code review on a squadmate's PR
