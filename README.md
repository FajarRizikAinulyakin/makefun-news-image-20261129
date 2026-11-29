# Front Page: Sunday 29 November 2026

[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/FajarRizikAinulyakin/makefun-news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/FajarRizikAinulyakin/makefun-news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

This repository holds a single image: a 1024 by 1024 newspaper front
page for Sunday 29 November 2026, published under the MIT license.

The front page, "THE WORLD TODAY", sums up the day's world news:

- **Lead:** Spaniards vote today in a snap general election called
  by Prime Minister Pedro Sanchez over a housing crisis. Polls put
  the conservative People's Party first, with the far-right Vox
  likely needed for a majority (Reuters).
- **Taiwan:** The ruling DPP doubled its local seats, taking
  Taichung, as the opposition KMT held Taipei and New Taipei.
  Voters backed ending the nuclear-free policy, 62% yes in a
  referendum (Reuters, CNA, Bloomberg).
- **Saudi Arabia:** Saudi defences shot down a cruise missile aimed
  at Riyadh overnight. The Houthis claimed hits on the airport and
  energy sites; Riyadh did not confirm them (Reuters).
- **Afghanistan:** A blast at a mining-explosives depot beside a
  school in Asadabad killed 10 people and wounded 110, most of
  them children, officials said (AP, BBC).
- **United States:** A magnitude 5.0 earthquake struck off
  Manhattan Beach, shaking Los Angeles. Flames at Chevron's El
  Segundo refinery were safety flaring; no major damage was
  reported (USGS, Reuters).
- **Myanmar:** Airstrikes killed at least 30 people on Saturday,
  rescuers said. A wedding venue in Moe Bye was hit; 21 died
  there, including five children (AFP, BBC).
- **Israel:** Netanyahu said he would let rival Gadi Eisenkot serve
  first as prime minister in a unity government, a concession as
  Eisenkot tries to form a coalition (Reuters).

In brief: Davis Cup — Spain beat Britain 2-0, Alcaraz seals a final
with Italy today; the Macy's parade stepped off Saturday after its
first-ever postponement; Iran says two more tankers hit mines near
Khasab port; hackers breached the US Air Force's Cloud One,
Reuters reported; funerals held in Gaza for two MSF watchmen
killed outside a clinic on Friday.

## The program

`main.py` is a standard-library-only Python program. Run it and it
draws the front page from scratch — text with a built-in 5x7 bitmap
font, rules, panels and a ballot-box sketch on a raster canvas,
encoded as a PNG with `zlib` and `struct` — and writes it to the
output directory (`$MAKEFUN_OUTPUT_DIR`, or `/output` by default).
It takes no arguments, uses no network, and produces identical
bytes on every run; the output is checked against the SHA-256
digest recorded in the program.

## Files

- `entry.png` — the 1024 by 1024 front page (23,912 bytes)
- `main.py` — the drawing program
- `LICENSE` — MIT license
