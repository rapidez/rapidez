---
paths:
  - 'app/**'
---

# App

## Resolve models through config
Resolve any model listed in `config('rapidez.models')` via `config('rapidez.models.<key>')` in queries and relations, never by importing the core class. Swap a model by overriding its entry in `config/rapidez/models.php`.

## Magento config via Rapidez
Read Magento store settings with `Rapidez::config('path')` or `config('rapidez.models.config')::getValue()`, and switch stores with `Rapidez::setStore()`/`withStore()`. Never query `core_config_data` directly.

## Widgets and content variables via config
Add Magento widgets (class with `__construct($options)` + `render()`, or a view name) to `rapidez.frontend.widgets`, and content variables (invokable class that transforms content) to `rapidez.frontend.content_variables`.

## Multi-cache for lookup data
Cache rarely changing lookup data with `Cache::store('rapidez:multi')`, tagged, using `rememberForever`.
