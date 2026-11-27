# nfg2lens-sideline
FFL and G2 glasses worlds colide
Sideline

Live NFL scores and fantasy football matchups on Even Realities G2 smart glasses.

Sideline is a personal Even Hub plugin. The glasses show a home screen with your featured matchup's live score, a win-chance estimate, your other leagues at a glance, and a pinned favorite team. From there you can open the full NFL scoreboard, game details (scoring plays, box-score lines, leaders), your matchups, and your players' stat lines.

Status

Personal project, in active development. Not published on the Even Hub.

Supported leagues
Sleeper: public read-only API
ESPN: through a small private proxy (Cloudflare Worker)
Yahoo: read-only OAuth 2.0 through the same proxy
Tech
TypeScript + Vite, built with the Even Hub SDK
Cloudflare Worker proxy for authenticated providers
Read-only: Sideline never changes anything in your leagues
Disclaimer

Not affiliated with or endorsed by Even Realities, the NFL, ESPN, Yahoo, or Sleeper. All trademarks belong to their owners.
