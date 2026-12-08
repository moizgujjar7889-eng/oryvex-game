# ORYVEX — Complete Upgrade v22

## Preserved systems
- Classic, Infinity, Hard and Daily modes
- Existing orb skins and trails
- Achievements and daily streak reward
- Existing shop and star wallet
- Settings, save export/import, sound effects, music and vibration
- Existing global online leaderboard
- Canvas renderer, PWA manifest, icons and GitHub Pages relative paths

## Added systems
- Eight original canvas-drawn mini characters, purchasable with stars and individually animated
- Six additional arenas (12 total); each new arena has a distinct palette and canvas-drawn atmospheric accents
- Three collectible timed power-ups: Shield, Slow Motion and Star Magnet
- Three daily missions with persistent progress and star rewards
- Colour-blind accessibility mode with four distinct shape symbols on colour segments
- Local top-10 leaderboard for each game mode, retained on the current browser/device
- Updated mobile-first layout, touch targets, safe-area spacing and screen transitions

## Offline and data notes
- No external JavaScript library, CDN, web font, or remote game asset is used.
- Game logic, art, characters, arenas, power-ups, missions and local leaderboard work offline after the PWA shell has been cached.
- The pre-existing global online leaderboard remains optional and requires connectivity when configured. The local leaderboard works offline.
- Local progress is stored in browser localStorage. It does not automatically sync between browsers/devices. The existing save export/import can carry ORYVEX-prefixed data.
- `service-worker.js` cache name: `oryvex-v22`.

## Validation performed
- JavaScript syntax check: PASS
- Service-worker JavaScript syntax check: PASS
- HTML parsing and duplicate-ID check: PASS
- All original HTML element IDs retained: PASS
- Local asset existence check: PASS
- No external runtime script or stylesheet: PASS
- Headless browser UI checks for home, settings, colour-blind toggle, daily missions, character shop, local leaderboard, gameplay start, pause and resume: PASS
- Headless browser checks for all 8 character drawings, all 12 arena accents, power-up collection/effects, shield hit absorption, daily mission progress, and local leaderboard top-10 sorting/truncation: PASS
- Real Android/iPhone devices and GitHub Pages deployment: NOT VERIFIED
