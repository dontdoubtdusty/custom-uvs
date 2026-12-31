# Checkup results

Procedure: root `claude/checkup.md`. Newest log row last.

## Baseline (2026-12-31, 0.3.0, first checkup)
| Number | Value | How |
|---|---|---|
| Code | 2,884 lines (TypeScript and CSS); biggest `styles.css` 564, `cardRenderer.ts` 495, `appState.ts` 369, `editor.ts` 281 | `wc -l` |
| Built site | 924 KB on disk, nearly all font files; script 44 KB (15 KB zipped), styles 23 KB | `npm ci`, `npm run build` in a scratch copy |
| Loaded by a visitor | 204 KB | headless Edge |
| Repo | `.git` 12 MB, 11 MB of it `previews/` (a 10 MB gif), only on the branch `phil-holo-preview` | `du` |
| Type check and build | 0 errors, 0 warnings; no unused variables or parameters | `tsc` with the unused checks on |
| Copied blocks of 8 lines or more | 0 | script |
| Errors in the browser | 0, from first open to making a set, a card and typing; the card was still there after a reload | headless Edge |
| Page load | 69 to 340 ms over 6 loads | headless Edge, 1366 x 768 |
| Idle frames | avg 16.6 ms, p99 18.3, worst 18.4 | 180 frames |
| Typing: letter to drawn card | avg 16.4 ms, p99 17.4, worst 17.7 (one screen refresh) | 120 letters in the card text |
| Memory | 1.1 to 1.2 MB JS heap | headless Edge |

Not checked: a phone, Firefox, big art uploads, a set with hundreds of cards. No bench is kept in the project; the numbers come
from a one-off script.

## Open list (ranked)
1. Done 2026-12-31: Vite 8.3.5 to 8.4.6 (`npm audit fix`, only `package-lock.json` changed), which closes the
   critical warning GHSA-p4f5-76q4-ffq7. `npm audit`: 0 warnings. It is on `main` (owner's choice).
2. `phil-holo-preview` differs from `main` by a changelog entry, log rows, a list of links and 11 MB of preview pictures. Merge it
   without the gif, or drop it: owner's call.
3. No automatic tests. The saved data has upgrade steps (`MIGRATIONS` in `backends.ts`), which is where a mistake would lose cards.

## Log
| Date | Version | Parts | Fixed | Worst finding |
|---|---|---|---|---|
| 2026-12-31 | 0.3.0 | bloat, health, speed | nothing needed | Vite's security warning (development only) |
| 2026-12-31 | 0.3.0 | fix | Vite 8.4.6. Build clean; in Firefox, from the built page and from the development server: a set and a card made, drawn and still there after a reload, no errors. | none new |
