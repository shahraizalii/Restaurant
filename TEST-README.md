# Fast-load test v1 (from saved v53, saved file untouched)

Changes only in index.html:
1. Menu page: after menu shows, background download in order (engine, McArt, other dishes), low priority, one by one.
2. Dish page: engine files download in parallel and engine starts immediately, not after dish loads.
3. Poster photo already in v53 stays: photo instant, 3D replaces it.

Test:
- Upload whole fast-load-test-v1 folder to a NEW repo/test link (do not overwrite saved v53 link).
- Clear browser cache / use mobile data, open menu link, read menu 20-30 sec, tap McArt, tap Scan menu photo. Note time.
- Compare: open dish link directly and tap Scan immediately (worst case).
