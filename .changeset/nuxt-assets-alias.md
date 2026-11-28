---
'@powersync/nuxt': patch
---

Remove the Vite alias that rewrote every `./assets/*` import in the app (for example `<img src="./assets/logo.svg">` in `app.vue`) to the module's own assets directory, where those files don't exist.
