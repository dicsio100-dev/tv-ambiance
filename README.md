# tv-ambiance

A calm ambient screen for Samsung Tizen TVs: big clock, date, current weather, the next 8 hours, sunrise and sunset. The sky colours follow the real sun, with snow, rain or stars depending on the weather, and a sun or moon crossing the screen. The picture drifts a few pixels every minute to protect the panel.

It runs as a [TizenBrew](https://github.com/reisxd/TizenBrew) app module. In TizenBrew: Module Manager, "Add GitHub module", then enter `dicsio100-dev/tv-ambiance@main` (or pin a tag such as `@v2`).

- The first launch asks for a city. It is saved on the TV only (browser storage); nothing about it is stored in this repository. Press OK on the remote to change it.
- The only network calls are to [Open-Meteo](https://open-meteo.com) (weather and city search, no key). No analytics.
- Preview in a desktop browser: `app/index.html?demo=neige-nuit&t=21:47` (other demos: `pluie-soir`, `clair-jour`, `aube`, `nuageux-nuit`).

MIT licensed.
