# Index

A personal RSS reader. Art, tech, mind, mysticism, power.

## Sources

| No. | Tag | Source | Site | Feed |
|---|---|---|---|---|
| 001 | mind | Aeon | https://aeon.co | https://aeon.co/feed.rss |
| 002 | mind | Psyche | https://psyche.co | https://psyche.co/feed |
| 003 | mind | The Marginalian | https://www.themarginalian.org | https://www.themarginalian.org/feed/ |
| 004 | spirit | Tricycle | https://tricycle.org | https://tricycle.org/feed/ |
| 005 | esoteric | The Daily Grail | https://www.dailygrail.com | https://www.dailygrail.com/feed/ |
| 006 | neuro | Neuroscience News | https://neurosciencenews.com | https://neurosciencenews.com/feed/ |
| 007 | neuro | Quanta | https://www.quantamagazine.org | https://www.quantamagazine.org/feed/ |
| 008 | tech | Noema | https://www.noemamag.com | https://www.noemamag.com/feed/ |
| 009 | tech | Kottke | https://kottke.org | https://feeds.kottke.org/main |
| 010 | art | Hyperallergic | https://hyperallergic.com | https://hyperallergic.com/feed/ |
| 011 | art | Rhizome | https://rhizome.org | https://rhizome.org/feed/ |
| 012 | art | Dezeen | https://www.dezeen.com | https://www.dezeen.com/feed/ |
| 013 | art | Public Domain Review | https://publicdomainreview.org | https://publicdomainreview.org/rss.xml |
| 014 | power | Atlas Obscura | https://www.atlasobscura.com | https://www.atlasobscura.com/feeds/latest |
| 015 | power | JSTOR Daily | https://daily.jstor.org | https://daily.jstor.org/feed/ |
| 016 | power | Longreads | https://longreads.com | https://longreads.com/feed/ |

## Files

- `index.html` — the whole app
- `manifest.webmanifest` — lets it install to your home screen
- `icon.png` — home screen icon

## How it loads

Feeds are fetched in your browser (direct, then rss2json.com, then public relays). Full articles open in-app via the feed's own text, then r.jina.ai, then a relay plus Mozilla Readability. Read history and your feed list are stored in your browser only.
