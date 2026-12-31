# Privacy Policy — Crunchyroll Reddit Comments

Last updated: 2026-12-30

Crunchyroll Reddit Comments is a browser extension that displays Reddit discussion threads on Crunchyroll episode and series pages. This policy explains what data the extension handles.

## Data collection
The extension does not collect, sell, or share your personal data. There are no developer servers, no analytics, no advertising, and no user accounts with the developer.

## Data stored locally
The extension stores the following in your browser's local extension storage (chrome.storage.local), on your device only:
- Your settings (panel on/off, compact view, font size, spoiler hiding, sub/dub and sort preferences, threads per tab, per-show collapsed state)
- A cache of Reddit search results and AniList title/score lookups, to load faster and reduce requests. Cached entries expire automatically.

This data never leaves your device except as described below, and is deleted when you remove the extension.

## Network requests
To find discussion threads, the extension sends requests directly from your browser to:
- reddit.com and old.reddit.com — search queries containing the show/episode title and terms like "episode 1" and "discussion", plus requests for thread comments. If you are signed in to Reddit, these requests use your existing Reddit session, exactly as visiting Reddit would. The extension checks whether you are signed in to Reddit (to show a status indicator) but never reads or transmits your Reddit username or credentials.
- graphql.anilist.co (AniList) — the show title only, to look up alternate titles, score, and next-episode airing time.
- arctic-shift.photon-reddit.com (Arctic Shift archive) — Reddit thread IDs only, to fill in upvote/comment counts when Reddit search results omit them.

No other data is sent. In particular, your Crunchyroll account information, viewing history, and browsing activity on other sites are never accessed or transmitted. The extension only runs on crunchyroll.com pages.

## Third parties
Reddit, AniList, and Arctic Shift receive the requests described above and handle them under their own privacy policies. The developer receives nothing.

## Changes
If this policy changes, the updated version will be posted at the same URL with a new date.

## Contact
andylee8420@gmail.com
