# management-tool

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Type Support for `.vue` Imports in TS

TypeScript cannot handle type information for `.vue` imports by default, so we replace the `tsc` CLI with `vue-tsc` for type checking. In editors, we need [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) to make the TypeScript language service aware of `.vue` types.

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Type-Check, Compile and Minify for Production

```sh
npm run build
```

### Lint with [ESLint](https://eslint.org/)

```sh
npm run lint
```

## Local development with Docker

### Prerequisites

- Docker Desktop installed and running
- `.env` file created (copy from `.env.example`) with real Supabase values

### How it works

Brief explanation: `Dockerfile.dev` runs the Vite dev server inside a container. `compose.yaml` uses Docker's `watch` mode to sync `./src` changes directly into the container (no rebuild needed) and auto-restarts on `package.json` / `vite.config.js` changes.

### Commands

- **Start** (builds image on first run, then starts with file watching):
  ```sh
  docker compose watch vuejs-dev
  ```
- **Stop** (`Ctrl+C` stops watch, then):
  ```sh
  docker compose down
  ```
- **View logs** (if running detached):
  ```sh
  docker compose logs -f vuejs-dev
  ```

### When to rebuild the image manually

A rebuild (`docker compose build vuejs-dev`) is needed when:

- `Dockerfile.dev` changes
- Node version changes
- You need to reset the container state

After a rebuild, restart with `docker compose watch vuejs-dev` as usual. No rebuild is needed for changes inside `src/` — those are synced live.
