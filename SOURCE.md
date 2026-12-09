# Source and changes

AfriFlight Drone Simulator is a modified copy of WebFPVSimulator by Mathew
Harvey (https://github.com/Mathew-Harvey/WebFPVSimulator, commit 03c4dbb),
licensed GPL-3.0-or-later. See LICENSE and NOTICE. Flight control is
Betaflight, also GPLv3.

Full source of this build: https://github.com/EmmanuelHenry-65/AfriFlight

## Betaflight source (the flight controller)

`dist/sim.wasm` is Betaflight compiled to WebAssembly. Its source is in this
repository, so the corresponding source of the binary travels with it:

    Upstream   https://github.com/betaflight/betaflight
    Commit     77d01ba3b76a22909d5f09cb0628820141f95eaa
    Where      vendor/betaflight/ (the src/main tree and LICENSE, unmodified)
    Changes    patches/0001 to 0004, applied in order by scripts/build-wasm.sh
    Rebuild    npm run build:wasm (needs Emscripten; see scripts/build-wasm.sh)

`dist/sim.wasm` is the build supplied with the offline WebFPVSimulator copy
this was made from. It has not been rebuilt for AfriFlight.

## Changes to WebFPVSimulator

December 2026, for AfriPath Education (AfriLabs):

- Renamed to AfriFlight Drone Simulator; new icon, favicon and social card.
- Always runs offline: no board, rooms, donation, social or partner links.
- Removed the maps and career lessons set in real people's houses and shop,
  the goat herding game, the RaceGOW "Dan" room character, the partners'
  marks, sticker sheets, wall-art posters, avatar art, recorded music and
  voice clips, and the thumbnails of the removed maps.
- Credits page replaced by a short notice; outbound links removed.
- Added a "Back to AfriLabs" bar and a Content-Security-Policy to index.html.
- Leave goes to /labs.html (src/ui/ui.js).
- Added vendor/betaflight and this file.

Earlier changes (the offline cleaning of WebFPVSimulator, 2026, before this
copy was made) are not dated file by file. Every file below differs from
upstream commit 03c4dbb in this repository, and is modified under GPLv3
section 5(a):

- .gitignore
- README.md
- apple-touch-icon.png
- favicon.ico
- icon.svg
- index.html
- og.jpg
- src/career/curriculum.js
- src/career/maps.js
- src/career/screens.js
- src/career/titles.js
- src/career/tree.js
- src/fresh.js
- src/i18n/lang/de.js
- src/i18n/lang/es.js
- src/i18n/lang/fr.js
- src/i18n/lang/hi.js
- src/i18n/lang/ja.js
- src/i18n/lang/ko.js
- src/i18n/lang/pt-BR.js
- src/i18n/lang/ru.js
- src/i18n/lang/zh-Hans.js
- src/i18n/patterns.js
- src/main.js
- src/maps/custom.js
- src/maps/preload.js
- src/maps/registry.js
- src/net/link.js
- src/net/together.js
- src/partners/roster.js
- src/render/livery.js
- src/render/tracks.js
- src/share/board.js
- src/share/card.js
- src/share/orbit.html
- src/share/orbit.js
- src/share/patreon.js
- src/share/supportprompt.js
- src/share/tinylaps.js
- src/steam/edition.js
- src/trackbuilder/animate.html
- src/trackbuilder/app.js
- src/trackbuilder/bundle.html
- src/trackbuilder/icon.svg
- src/trackbuilder/index.html
- src/trackbuilder/presets5.js
- src/trackbuilder/selftest.js
- src/ui/credits.js
- src/ui/dogfightpages.js
- src/ui/gatepages.js
- src/ui/goathud.js
- src/ui/herdhud.js
- src/ui/loading.js
- src/ui/ui.js
