---
paths:
  - 'app/Providers/**'
---

# Providers

## Customise core models by subclassing
In this project, change a core model by subclassing it in `app/Models` and registering the subclass in `config/rapidez/models.php`. `::resolveRelationUsing()`/`::macro()` on core models is for packages only.

## Hook into core through Eventy filters
Hook into core (index data, mapping, scopes, page attributes) with `Eventy::addFilter` in a provider's `boot`, merging with `array_merge($value ?: [], [...])`.

## Chain bootX and registerX methods
Split `boot()` and `register()` into one method per concern (`bootRoutes`, `bootViews`, `bootListeners`, `registerConfigs`, ...). Each returns `self` and is chained from the main method.

## Fallback routes via Rapidez
Register catch-all URL handlers with `Rapidez::addFallbackRoute($action, $position)`, never `Route::fallback()`.
