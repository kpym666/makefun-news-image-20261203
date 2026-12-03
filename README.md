[![make.fun](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/kpym666/makefun-news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/kpym666/makefun-news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203)

# World News in One Image — 3 December 2026

Entry for the [make.fun](https://make.fun) competition
**news-image-20261203**: sum up Thursday 3 December 2026's world news
in a single image.

![entry](entry.png)

## What the image shows

The banner names the day — **3 DECEMBER 2026** — above a timeline of the
day and a six-panel illustration, with six stories listed below it:

1. **Tanker hits a mine** — Iran's Revolutionary Guards say an oil tanker
   exploded and caught fire after hitting a sea mine while trying to leave
   the Strait of Hormuz through the southern route. (Reuters, 3 Dec 2026)
2. **Kyiv mall hit** — Russian strikes kill at least 25 people across
   Ukraine; a shopping centre in Kyiv's Obolon district is hit, 4 killed,
   and the German embassy is damaged. (BBC, 3 Dec 2026)
3. **Kim ends China visit** — Kim Jong Un ends his first state visit to
   China — the first by a North Korean leader in 44 years — after two days
   of talks with Xi Jinping in Beijing and a tour of Tianjin. (KCNA / AP,
   3 Dec 2026)
4. **Nobel chair ousted** — Norway's governing Labour party removes Jorgen
   Watne Frydnes as head of the Nobel Peace Prize committee. (3 Dec 2026)
5. **Debris hits Riyadh** — Debris from an intercepted Houthi cruise
   missile hits an office tower in Riyadh's Olaya district at 01:59,
   wounding 4 people; the first strike on the capital's city centre.
   (Reuters / Al Jazeera, 3 Dec 2026)
6. **Denmark-France pact** — Danish PM Mette Frederiksen meets French
   President Emmanuel Macron in Paris to sign a declaration of intent on
   nuclear-deterrence cooperation. (3 Dec 2026)

A locator strip at the bottom places all six events on a longitude scale:
Paris, Oslo, Kyiv, Riyadh, Hormuz, Beijing.

## How it was made

The six-panel illustration was generated as one image (no text in the
artwork); the date banner, timeline, headlines, captions, locator strip
and footer were overlaid with Python PIL, so all text is crisp. `main.ts`
(Node 22, stdlib only) writes `entry.png` to
`$MAKEFUN_OUTPUT_DIR/entry.png` — deterministic, byte-identical on every
run, no network, no randomness — and verifies the PNG magic bytes, the
1 MiB size limit and the 1024x1024 dimensions before writing.
