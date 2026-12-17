# RateLens

Daily interest rate dashboard (US Treasury par curve, prime / fed funds / IORB, Freddie Mac mortgage rates).

Live site: https://jeffbtruitt-gif.github.io/ratelens/

The page is a single static `index.html` that reads directly from the Supabase warehouse (the `rate_history` view over `rate_observations`) using a publishable, read-only key. Data is refreshed daily by the loader in the private `benchmark-rates` repo, so the site picks up new rates automatically — no redeploy needed. History goes back to January 1990 where the source has it.

Alert rules are evaluated in the page. Defaults live in each family's `alerts` config in `index.html`; a viewer's edits are saved in their own browser.
