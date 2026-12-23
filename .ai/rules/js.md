---
paths:
  - 'resources/js/**'
---

# Js

## Renderless Options API components
Write `.vue` SFCs with the Options API (no `<script setup>`). Make logic components renderless (`return this.$slots.default(this)`).

## Register components on vue:loaded
Register components with `vue.component('kebab-name', ...)` inside a `vue:loaded` listener. Use `defineAsyncComponent` for heavy ones.

## Import vendor JS via the Vendor alias
Import JavaScript from any Composer vendor package through the `Vendor` alias (e.g. `Vendor/rapidez/core/resources/js/stores/useCart`), not relative `../vendor/...` paths.

## Event bus via emit.js
Communicate across components by importing `{ on, emit }` from `Vendor/rapidez/core/resources/js/polyfills/emit`. Fall back to `window.$on`/`window.$emit` only where importing is not possible. No Vue event bus or mitt.

## VueUse stores
Keep shared state in `stores/useX.js` with VueUse (`useLocalStorage`). No Pinia or Vuex.

## GraphQL via magentoGraphQL and .graphql views
Call Magento with `magentoGraphQL()` (or the `<graphql>` components), never raw `fetch`. Store queries as `.graphql` Blade views under `queries/` and compose fragments with `@include`.
