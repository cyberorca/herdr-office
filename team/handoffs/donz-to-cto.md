# donz → CTO: Brief 03 (KLY sample on Laravel)
Path: ~/Documents/sites/ACROREBYC/kly-sample (Laravel 13, PHP 8.5, SQLite, local only)

Run:
  cd ~/Documents/sites/ACROREBYC/kly-sample
  php artisan migrate && php artisan db:seed      # six KLY sites
  php artisan queue:work                          # in one terminal
  php artisan kly:scrape [slug] [--device=desktop|mobile] [--sync]
  php artisan serve                               # http://127.0.0.1:8000
  php artisan test && vendor/bin/pint --test

Done: Boost skills in .claude/skills (5 skills) + CLAUDE.md guidelines + .mcp.json; command + ScrapeSiteJob; robots.txt (`*` group, Crawl-delay, 5xx = blocked) and global >= 2.5 s throttle (SCRAPER_DELAY_SECONDS); snapshots + ad_slots tables; pages (site list, per-site latest snapshot, desktop vs mobile slot table, Scrape now); 18 tests pass, Pint clean.
Live check: one fimela run (homepage, desktop + mobile): 17 / 20 slots, in line with ad-qa (17 / 19 KLY units).
Limits: homepage HTML only, so kapanlagi.com and bola.net desktop show few or no slots (slots defined in external JS; ad-qa found 18 / 17 via browser). Page-level key-values are copied onto every slot. The other five sites have not been scraped live yet.
Note: boost:install also wrote Codex and Pi config (.agents, .codex, .pi); harmless, removable.
