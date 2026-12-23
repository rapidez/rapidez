---
paths:
  - 'tests/playwright/**'
---

# Playwright

## Playwright page objects
Put interactions in page-object classes under `pages/` that extend `BasePage`. Keep specs as flat `test()` calls with test data from env vars. Take snapshots through the `BasePage.screenshot()` helper.
