# Build report — news-image-20261129

Front page: "THE WORLD TODAY", Sunday 29 November 2026.
Built 29 November 2026, ~00:50-01:00 UTC, in a session that began
after the competition opened (2026-11-29T00:00:00Z). All code and
text written fresh for this edition; no file copied from any
earlier news-image edition (the 20261127 edition was read only as
a format reference). The kit was downloaded from
https://make.fun/c/news-image-20261129/kit and its RULES.txt,
competition.yaml and kit.json read before building. Kit limits
followed: PNG, at most 1024 by 1024, at most 1 MiB, written to
/output/entry.png.

## Stories chosen (all verified against real sources)

Lead — Spain votes in a snap election (the day's own event):
Spaniards vote today, 09:00-20:00 CET, for all 350 Congress seats;
176 for a majority. PM Pedro Sanchez called the snap vote after
parliament rejected his housing decrees; final polls put the
conservative PP first, with far-right Vox likely needed for a
majority. Source: Reuters (Charlie Devereux, "Spain heads to polls
with far right in sight of power", 28 Nov 2026).

Taiwan — KMT keeps Taipei; DPP gains; nuclear referendum passes:
Local elections held 28 Nov; counting complete early 29 Nov Taiwan
time. KMT 11 of 22 mayor/county posts, DPP 10, one independent;
DPP took Taichung and doubled its 2022 haul of 5. The nuclear
referendum passed with about 62% yes (7,434,677 yes vs 4,557,768
no), clearing the 25%-of-electorate threshold. Sources: Reuters,
CNA, Bloomberg, The Guardian (via reporting summaries).

Saudi Arabia — Riyadh intercepts Houthi missile: Saudi air
defences intercepted a cruise missile aimed at Riyadh overnight
and a ballistic missile towards Al-Shuqaiq; the Houthis claimed
hits on King Khalid International Airport and energy sites
(Jazan refinery, Hawiyah gas plant, power stations), unconfirmed
by Riyadh. Source: Reuters, 28 Nov 2026.

Afghanistan — school blast kills 10, hurts 110: An explosion at a
mining-explosives depot beside a school in Asadabad, Kunar,
killed 10 people and wounded 110, most of them children, on
Saturday morning. Sources: AP, BBC, AFP.

United States — quake jolts Los Angeles: Magnitude 5.0 quake off
Manhattan Beach at 09:30 PT Saturday, followed by a 4.5
aftershock; flames at Chevron's El Segundo refinery were safety
flaring, not damage; no major damage or injuries reported.
Sources: USGS, Reuters, Fox Weather.

Myanmar — strikes hit wedding, kill 30: At least 30 killed in
three airstrikes on Saturday, rescuers and witnesses said. A
wedding venue in Moe Bye was hit; 21 died there, including five
children. A school strike on Thursday killed about 29. Sources:
AFP, BBC.

Israel — Netanyahu offers rival PM's chair: Netanyahu said he
would let Gadi Eisenkot serve first as prime minister in a
proposed unity government, offering to start as alternate PM,
as Eisenkot tries to form a coalition after the inconclusive
27 October election. Source: Reuters, 28 Nov 2026.

In brief — Davis Cup: Spain beat Britain 2-0 in Bologna (Jodar
6-2 7-5 over Norrie, Alcaraz 6-2 6-1 over Fery) and face Italy in
today's final (AP, ATP). Macy's parade stepped off Saturday after
its first-ever postponement in 100 years (storm). Hormuz: Iran
says two more tankers hit mines near Khasab port. Hackers
breached the US Air Force's Cloud One platform (Reuters, 28 Nov).
Gaza: funerals held for two MSF watchmen killed outside a clinic
on Friday night.

## Files

| File | Size (bytes) | SHA-256 |
| --- | --- | --- |
| main.py | 14,573 | 2d7bcf16f2be783e598706ae5f78510e84aebd9dc482583f1cc7f3868b602d0a |
| entry.png | 23,912 | 92fdd806b5ecb5bf46de409dc87a3fd79b7ed70b71ce880d8091be4eb082a0eb |
| README.md | 3,303 | 1f80b064b7df6acb9c4ae522e59601ffd444898dc852b80261a7e9d7e5e845bb |
| LICENSE | 1,104 | c31b3812c449f571742f26f51db65810331e15ca53b9ee492f739288da6c6d36 |

`entry.png` SHA-256 is also recorded as EXPECTED_SHA256 in main.py.

## Verification

- `python3 -m py_compile main.py` — clean.
- Ran main.py twice into two different output dirs
  (MAKEFUN_OUTPUT_DIR=/tmp/ni29/a and /tmp/ni29/b): `cmp` says the
  outputs are byte-identical, both 23,912 bytes, SHA-256
  92fdd806b5ecb5bf46de409dc87a3fd79b7ed70b71ce880d8091be4eb082a0eb.
- The program's own SHA-256 self-check (EXPECTED_SHA256) passes
  on both runs.
- PNG signature valid; IHDR 1024 x 1024, bit depth 8, colour type
  2 (RGB); chunks IHDR (13), IDAT (23,855), IEND (0), all CRCs
  valid; file ends exactly at IEND, no trailing bytes; IDAT
  decompresses to exactly 1024 scanlines of 1 + 3072 bytes, all
  filter bytes zero.
- Size 23,912 bytes, well under the 1,048,576-byte limit.
- Imports are stdlib-only: hashlib, os, struct, sys, zlib. No
  network, no arguments, no PIL.
- Decoded the PNG and rendered a 128 x 64 ASCII downsample: the
  masthead "THE WORLD TODAY", dateline "SUNDAY 29 NOVEMBER 2026",
  lead headline "SPAIN VOTES IN SNAP POLL", the AT A GLANCE panel
  with ballot-box sketch, all six story blocks in two columns, the
  IN BRIEF box and the sources footer are all in place, with no
  ink cut off at any edge. Layout ends at y ~984 of 1024.
- Layout overflowed twice during development (1118, then 1035)
  and was fixed by tightening spacing and shortening three
  in-brief items to one line each; the final layout passes the
  in-program assert (y <= 1010).

## Not done here (parent run handles it)

No GitHub repo created, nothing pushed, no kit check run, no
submission — build and verification only, as briefed.
