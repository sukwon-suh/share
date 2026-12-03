# Share page versioning

- Current public version: `v20261203a`
- Display format: `UPDATED YYYY.MM.DD · vYYYYMMDDx`
- Version pattern: `vYYYYMMDD[a-z]`
- The first user-visible update on a date uses `a`; subsequent user-visible updates on the same date increment to `b`, `c`, and so on.
- On a new date, the suffix resets to `a`.
- Increment the displayed version only when the published page's user-visible content or behavior changes.
- Keep Git commits for every source change; the displayed version is a publication marker, not a replacement for Git history.
- Pull requests should state the version they introduce. After merge and deployment, verify the public page displays that version.
