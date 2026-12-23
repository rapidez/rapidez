---
paths:
  - 'app/Listeners/**'
---

# Listeners

## Healthcheck listeners
Add health checks as listener classes that extend the core Healthcheck `Base`, return `['healthy' => bool, 'messages' => [...]]` from `handle()`, and register via their static `register()`.
