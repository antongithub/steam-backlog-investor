---
paths:
  - "src/**/*.java"
  - "src/**/templates/**/*.html"
---

# Domain constraints

- The Steam API returns playtime in minutes, not hours.
- Cost per hour is not calculated for games with 0 hours.
- Steam does not provide the purchase price: estimated values are marked `≈` in the UI.
- Import works only if "Game details" in Steam privacy are public.
- Re-importing the library does not create duplicates.
- The Steam Store `appdetails` endpoint is unofficial: responses are cached.
