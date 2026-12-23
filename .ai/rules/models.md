---
paths:
  - 'app/Models/**'
---

# Models

## Extend the Rapidez base model
Models over Magento tables extend `Rapidez\Core\Models\Model` (or the core model they replace), not Eloquent's `Model`. Do not add `$fillable`/`$guarded`; the base model is unguarded.

## Explicit Magento table and key
Always set `$table` to the real Magento table and `$primaryKey` to its real key (`entity_id`, `item_id`, ...). Do not rely on Eloquent naming conventions.

## Store-scoped queries
Scope store-dependent data with global scopes (`static::addGlobalScope()`, reusable ones as Scope classes) on `config('rapidez.store')`, falling back to store 0. Write local scopes as `scopeXxx` methods.

## EAV via HasCustomAttributes
Query EAV attributes through the `HasCustomAttributes` scopes (`whereAttribute`, `withCustomAttributes`), never by joining EAV value tables by hand.

## Customise core models by subclassing
In this project, change a core model by subclassing it in `app/Models` and registering the subclass in `config/rapidez/models.php`. `::resolveRelationUsing()`/`::macro()` on core models is for packages only.
