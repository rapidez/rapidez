---
paths:
  - 'routes/**'
---

# Routes

## Fallback routes via Rapidez
Register catch-all URL handlers with `Rapidez::addFallbackRoute($action, $position)`, never `Route::fallback()`.

## Magento token guards
Authenticate with the `magento-customer` and `magento-cart` guards. Do not add Laravel users, gates or policies for storefront auth.
