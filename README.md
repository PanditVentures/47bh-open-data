# 47 BH open data

Open data from [47 BH](https://47bh.org/), an independent, non-partisan citizens' initiative that helps people in India get problems fixed where they live and tracks India's progress towards a developed nation by 15 August 2047.

47 BH is run by Pandit Ventures Private Limited, Ahmedabad. It is not a government body and belongs to no political party.

## India's report card 2026 (the baseline)

- 202 measures under 8 pillars and 47 sub-pillars, each with its latest value, an earlier value where one exists, the direction of change, and the source.
- Published on Dussehra, 20 October 2026. A new card comes every 15 August; the first scored card is due on 15 August 2027.
- Read it on the web: [India report card 2026](https://47bh.org/report-card/2026/) (also [in Hindi](https://47bh.org/hi/report-card/2026/)).

| File | What it is |
|---|---|
| `report-card-2026.csv` | One row per measure: pillar, sub-pillar, indicator, latest and earlier values and periods, direction (improving, worsening, flat, or baseline_only), the source link, and a plain-language line in English and Hindi. |
| `report-card-2026.json` | The same data as JSON. |

Both files are copied from 47bh.org every week by a GitHub Action (`.github/workflows/sync.yml`), so they match the website.

Today's counts: 58 measures improving, 24 worsening, 5 flat, and 115 with only a baseline so far.

Each measure's `source_url` points to the 47 BH page that cites its original source, mostly official statistics (MoSPI, PIB, Census of India and ministries). The same files are published at [47bh.org/data/report-card-2026.csv](https://47bh.org/data/report-card-2026.csv) and [47bh.org/data/report-card-2026.json](https://47bh.org/data/report-card-2026.json).

## More on 47bh.org

- [PIN code pages](https://47bh.org/pin/): the MP, MLA, councillors and who to contact for every PIN code in India.
- [How to complain](https://47bh.org/complain/): the right office and helpline for potholes, garbage, water, power cuts and more, city by city.
- [MLAs](https://47bh.org/mla/) and [MPs](https://47bh.org/mp/) by seat.
- The 47 BH app: [Google Play](https://play.google.com/store/apps/details?id=org.bh47.app) and [App Store](https://apps.apple.com/in/app/47-bh/id6829246466).

## Licence and how to cite

CC BY 4.0 (see `LICENSE`). Please cite as:

> 47 BH (2026). Report card of India 2026: the 47 BH baseline. https://47bh.org/report-card/2026/

Corrections are welcome: open an issue here or write to hello@47bh.org.
