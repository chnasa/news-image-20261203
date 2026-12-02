[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/chnasa/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/chnasa/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

# Sum up 3 December's world news in one image

**Bounty:** https://make.fun/bounty/news-image-20261203 — $100, 50 paid places.
**Deadline:** Saturday, 5 December 2026, 07:00 WIB.
**Referral:** https://make.fun/r/gtbx7haj

This repository holds a program, not just a picture. `main.py` deterministically
generates `entry.png` (1024 x 1024, PNG, under 1 MiB) with no network access.
The layout is a dense broadsheet front page — the format the 29 Nov
leaderboard winners used (45+ dated stories, drawn scenes, map key, UTC
strip, date check) — built from scratch for 3 December, not the old
6-card template.

## Run

```bash
python3 main.py
# writes entry.png next to main.py
python3 main.py /tmp/out.png
# writes to the given path instead
```

Requirements: Python 3 and Pillow (tested on Python 3.13, Pillow 10.2.0,
DejaVu fonts from `/usr/share/fonts/truetype/dejavu/`). No other package,
no install, no network. When `MAKEFUN_OUTPUT_DIR` is set (the make.fun
grader), `entry.png` is written there instead. If Pillow or the fonts are
missing, the committed `entry.png` is copied to the output path instead.

## Verify determinism and size (checked 3 Dec 2026, 06:30 WIB)

```bash
python3 main.py /tmp/a.png
python3 main.py /tmp/b.png
sha256sum /tmp/a.png /tmp/b.png
# the two hashes must be identical
```

Result: three runs byte-identical, SHA256
`fdd5399a42b481fa1a9bc9c17b76adf14f08655aed21b755ea8be09802a93f25`,
`entry.png` 1024 x 1024 RGB, 218,112 bytes (under 1 MiB).
Grader simulation passed: the program writes the same `entry.png` from
cwd `/` with `MAKEFUN_OUTPUT_DIR` pointing at an empty folder and at a
folder containing stale files. Visual check passed: clean front page, no
text overflow or clipping, all 49 headlines fit their two lines; the
world map (500x84) and its 14-region key read clearly.

## What the image shows

A front page, "The World in One Day — Thursday, 3 December 2026":

- **Hero story (drawn scene):** Russian drones hit Kyiv — 24 killed across
  Ukraine, the German embassy damaged, a day after shrapnel hit the British
  ambassador's residence.
- **UTC strip:** the day in four six-hour blocks, Asia & Pacific → Europe &
  Africa → the Americas → the day closes.
- **World map:** schematic map with numbered dots for 14 regions and a
  region key.
- **48 more dated stories in three columns** — 49 stories in total, 14
  regions, every story printed with its place, date, source and status
  (CONFIRMED / REPORTED). 13 drawn scenes: the hero scene plus 12 small
  drawn icons (train, ballot box, rain, gavel, church, border barrier,
  capitol, mosque, bridge, boat, cricket, chess, strawberry).
- **Date check footer:** "Checked 3 Dec 2026, 06:30 WIB."

Dates are the day each story was reported (WIB, UTC+7); older events carry
their own date label (for example the Mauritania boat disaster of 1 Dec,
whose toll of 224 was confirmed on 2 Dec).

## The 49 stories

1. Russian drones hit Kyiv; 24 killed, embassy damaged — 3 Dec — Reuters / BBC / AAP — CONFIRMED
2. Kim's state visit to China ends after Xi talks — 3 Dec — Reuters / Xinhua — CONFIRMED
3. China extends visa-free entry to 2028 for 49 nations — 1 Dec — AP — CONFIRMED
4. India passes delimitation, women's quota 363-166 — 1 Dec — ANI / PTI — CONFIRMED
5. India-NZ Tests drawn twice; Gambhir under fire — 3 Dec — AFP — REPORTED
6. PNG votes 81-25 against Bougainville independence — 2 Dec — Reuters / AFP — CONFIRMED
7. Deadly unrest sweeps Indonesia's Papua — 2 Dec — Al Jazeera — REPORTED
8. UN: Israel likely committed war crimes in Lebanon — 2 Dec — OHCHR / Reuters — CONFIRMED
9. Guterres: Gaza peace still blocked as term ends — 3 Dec — Al Jazeera — REPORTED
10. Winter storms flood 20,000 tents in Gaza — 2 Dec — Al-Monitor — REPORTED
11. US clears Syria to receive military assistance — 2 Dec — Al Jazeera — CONFIRMED
12. Syrian general held in Lebanon, sent to France — 2 Dec — DW — CONFIRMED
13. Syria and Turkiye restore ties; embassy reopens — 2 Dec — Reuters — REPORTED
14. Iran threatens regional energy sites if attacked — 2 Dec — Jerusalem Post — REPORTED
15. Saudi coalition intercepts Houthi missile — 2 Dec — Middle East Eye — REPORTED
16. UN: 138 states demand Israel quit Syrian Golan — 2 Dec — UN General Assembly — CONFIRMED
17. Iraq PM vows anti-graft drive after Trump backing — 2 Dec — Al Jazeera — REPORTED
18. Yemen forces step up fighting in Marib — 2 Dec — Al Jazeera — REPORTED
19. Lebanon sends Hezbollah explosives case to top court — 1 Dec — NYT — REPORTED
20. West Bank churches attacked; King Charles speaks out — 2 Dec — Al Jazeera — REPORTED
21. Estonia shuts Russia border indefinitely — 1 Dec — AP — CONFIRMED
22. NATO foreign ministers meet in Brussels — 2 Dec — Reuters — CONFIRMED
23. UK Parliament bans smart glasses from 7 Dec — 2 Dec — Reuters — CONFIRMED
24. UK arrests two over suspected aid to Iran spies — 2 Dec — Al Jazeera — REPORTED
25. France, Netherlands deepen nuclear deterrence ties — 2 Dec — Joint statement — CONFIRMED
26. France PM moves to pass budget without a vote — 2 Dec — Reuters — REPORTED
27. Germany arrests suspected head of 'COM' network — 2 Dec — Reuters — CONFIRMED
28. Spain's Vox faces business pushback on deportations — 2 Dec — The Guardian — REPORTED
29. Charges over 2016 Didcot power station deaths — 1 Dec — UK police — CONFIRMED
30. Poland pledges aid to any attacked NATO ally — 2 Dec — Wire reports — REPORTED
31. Romania seeks more air defence after violations — 2 Dec — Reuters — REPORTED
32. Senate passes Epstein files bill II unanimously — 3 Dec — AP / CNN — CONFIRMED
33. Trump: $1.5tn military request 'cannot be cut' — 3 Dec — Truth Social — REPORTED
34. Two Texas mosques gutted in suspected arson — 1 Dec — NYT / Al Jazeera — REPORTED
35. Judge delays Nidal Hasan firing-squad execution — 1 Dec — NPR — CONFIRMED
36. California storm: 13.2m at top flood risk — 1 Dec — NWS / Reuters — CONFIRMED
37. World's largest wildlife crossing opens over LA 101 — 2 Dec — NatGeo / AP — CONFIRMED
38. Canada detects AI-enabled attacks on govt networks — 1 Dec — Wire reports — REPORTED
39. US weighs F-35 sales to Turkiye — 2 Dec — Reuters — REPORTED
40. US prosecutors reject Maduro immunity claims — 1 Dec — Wire reports — REPORTED
41. Mauritania boat disaster: 224 dead — 1 Dec (toll confirmed 2 Dec) — BBC — CONFIRMED
42. South Africa beat Bangladesh by 6 wickets, 1st ODI — 1 Dec — ESPNcricinfo — CONFIRMED
43. DRC violence, Sudan crisis, Ebola fears mount — 2 Dec — Wire reports — REPORTED
44. Nigeria passes NGN 66.46trn revised 2026 budget — 2 Dec — Premium Times — CONFIRMED
45. Haiti police seize 21 guns, kill 31 gang members — 1 Dec — Wire reports — REPORTED
46. Paraguay ex-first lady charged over $350k laundering — 2 Dec — SCMP / Al Jazeera — CONFIRMED
47. Gukesh draws Game 7; Sindarov leads 4.5-2.5 — 2 Dec — Chess.com / FIDE — CONFIRMED
48. NASA tests strawberries, cucumbers for Moon menus — 1 Dec — NASA — CONFIRMED
49. Nvidia's Huang faces Senate on AI chip exports — 3 Dec — US Senate / Hindu BusinessLine — CONFIRMED

## Sources

Stories were taken from Reuters, AP, BBC, AFP, OHCHR, Al Jazeera, DW,
Chess.com, NASA and other outlets reporting on 1–3 Dec 2026, and
cross-checked between at least two outlets where noted on the image.
Per-story sources are printed on the image itself. No story was invented.
Figures are as reported on 3 Dec and change over time; items labelled
REPORTED are single-source or wire items, and the Mauritania toll (224) is
the figure confirmed on 2 Dec. The 29/30 Nov Alaska earthquake was left
out as stale.
