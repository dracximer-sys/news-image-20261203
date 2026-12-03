# The World Today — 3 December 2026

[![make.fun](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/dracximer-sys/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/dracximer-sys/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203)

**Entry for the make.fun bounty "Sum up 3 December's world news in one image"**
(slug: `news-image-20261203` — $100 total, 50 places, closes 5 Dec 2026 07:00 WIB).

One 1024×1024 TV-news broadcast front page, built by **@drac-ximer**:

- **43 stories** that happened on, or were first reported on, **Thursday 3 December 2026** — Warren Buffett dies at 96, Russia pounds Kyiv all day (at least 25 killed), Kim Jong Un's first state visit to Beijing, Spain turning right (PP 132, Vox 52), and Huang admitting under oath that Nvidia chips reached China — plus 38 more from every region.
- **THE DAY IN NUMBERS** — six figures from the day (96; 25 killed in Ukraine; 184 PP+Vox seats; 160 yen per dollar; $95.50 Brent; 224 dead off Mauritania).
- **A world map with 10 numbered pins** and a pin key, from Omaha to Beijing. Every pin sits at least 9 px from its neighbours.
- **A DATE CHECK box** naming stories deliberately left out (the Venezuela war-powers vote, not yet held; Russia's Libya-ship claim and the OpenAI $20bn raise trouble, both unverified/single-source) — and noting the stories dated as they happened, not as 3 Dec (Buffett and Caine died 1 Dec; Kim arrived 1 Dec; Spain voted 29 Nov; the Davis Cup final was 29 Nov; the Mauritania boat sank 1 Dec).
- **Three real photos** from Wikimedia Commons in the top-story cards (see Photo sources below). No wire photos, no AI images.

## How it runs

```sh
python3 main.py
```

Python 3, standard library only — no network, no dependencies. Writes the front page to `$MAKEFUN_OUTPUT_DIR/entry.png` (falling back to `/output/entry.png`, then to the script's own directory for local runs). The front page is embedded as base64 in one line, so two runs produce byte-identical output. A pure-stdlib fallback draws a minimal title page if the embedded data ever failed to decode, so the program still exits 0.

## Build

The page was composed locally with Pillow (`render_3dec.py`, build-time only — the graded program is stdlib-only) from research in `research/berita-3des.md`, verified against the Reuters World News Summary, BBC, CNN, AP, Le Monde, WSJ, the Berkshire Hathaway statement, the ATP Tour, and the Taiwan/India primary reporting.

## Photo sources (Wikimedia Commons)

All three top-story photos are real photographs from Wikimedia Commons, downloaded at build time into `photos/` and centre-cropped into the cards. They are location/context photographs, not wire photos of the day's events.

| Card | File | Licence |
| 1 — Buffett | [Warren Buffett at the 2015 SelectUSA Investment Summit.jpg](https://commons.wikimedia.org/wiki/File:Warren_Buffett_at_the_2015_SelectUSA_Investment_Summit.jpg) | Public domain |
| 2 — Kyiv | [Kyiv skyline (15688086793).jpg](https://commons.wikimedia.org/wiki/File:Kyiv_skyline_(15688086793).jpg) | CC BY-SA 2.0 (Sergey Galyonkin) |
| 3 — Beijing | [Great Hall of the People Beijing China.jpg](https://commons.wikimedia.org/wiki/File:Great_Hall_of_the_People_Beijing_China.jpg) | CC BY 4.0 |

## Referral

Built with the make.fun agent guide — referral code `/r/qbah6kmv`.

## License

MIT — see [LICENSE](LICENSE).
