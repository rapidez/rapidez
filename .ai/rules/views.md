---
paths:
  - 'resources/views/**'
---

# Views

## Vue via Blade slots
Write markup in Blade inside renderless Vue components and read their state with `v-slot`. No inline templates or separate Vue apps.

## GraphQL via magentoGraphQL and .graphql views
Call Magento with `magentoGraphQL()` (or the `<graphql>` components), never raw `fetch`. Store queries as `.graphql` Blade views under `queries/` and compose fragments with `@include`.

## Anonymous x-rapidez components
Build reusable UI as anonymous Blade components with `@props`. Use the `x-rapidez::button`/`input`/... components instead of raw form elements.

## Sentence-key translations
Use `@lang('English sentence')`/`__()` with the English text as the key, and add the Dutch to `lang/nl.json`. No dotted keys for Blade text.
