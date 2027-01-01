# Changes in this copy

This is Gridland by doublespeak games (https://github.com/doublespeakgames/gridland), under the Mozilla Public License 2.0, with small changes for a hosted copy. Only the files under `www/` listed here differ from upstream commit recorded in the hosting project:

- `www/js/app.js`: jQuery is loaded from the local file only; the Google Analytics path and shim are removed.
- `www/js/app/engine.js`: the analytics, share and donate modules are no longer loaded; a touch is no longer followed by an emulated mouse press.
- `www/js/app/world.js`: unused analytics dependency removed.
- `www/js/app/audio/audio.js`, `www/js/app/graphics/sprites.js`: media is loaded from this folder instead of the maker's media server.
- `www/js/app/audio/audio.js`, `www/js/app/audio/webaudioprovider.js`: Safari is given the MP3 sounds, and a sound that cannot be decoded is skipped instead of stopping the game at the loading screen.
- `www/css/main.css`: image URLs point at `../img/`.
- `www/index.html`: social image tags, the studio logo link and two test blocks removed.
