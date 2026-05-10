# Pandanus Reach Dataset

Fictional surveillance dataset for a dystopian outback Australian town of 3000 residents. Built for Power Query learning. Every record is synthetic; every name is generated. The town, its institutions, and its "Civic Harmony" apparatus do not exist.

## The scenario

Pandanus Reach is governed under a Palantir-style data ontology that fuses citizen registration, ANPR, CCTV with facial recognition, biometric kiosks, smartcard logs, geolocation, smartmeter telemetry, search history, and a social credit score modelled on China's. The town is the test bed for a "Civic Harmony" pilot. Tier A citizens enjoy advisory curfews and lenient screening; Tier D citizens are subject to strict curfews, frequent ID checks, and movement restrictions.

The dataset has a hidden narrative: scoring outcomes correlate with suburb of residence and Indigenous status, not just behaviour. Students are intended to discover this through analysis, which is the pedagogical point about algorithmic bias.

## Files

| File | Rows | Purpose |
|---|---|---|
| `citizens.csv` | 3005 | Master demographic and scoring table; 5 deliberate duplicates with new IDs |
| `households.csv` | 1150 | Address, suburb, dwelling, utility rationing band |
| `locations.csv` | 30 | Surveillance nodes; row 14 has a malformed latitude |
| `reason_codes.csv` | 30 | Code-to-description lookup for credit changes |
| `surveillance_events_2026_01.csv` ... `_06.csv` | ~5000 each | Six monthly files for combine-from-folder practice |
| `search_logs.csv` | 15,000 | Categorised search activity per citizen |
| `social_credit_history.csv` | 12,000 | Score change events with reason codes |

## Deliberate messiness (Power Query learning opportunities)

- Inconsistent capitalisation in citizen names (some surnames UPPERCASE, some first names lowercase)
- Trailing whitespace on some occupation values
- Missing values in `annual_income_aud` for ~20 rows
- Duplicate citizen records with new IDs but same name plus DOB
- Three different timestamp formats across the six surveillance event files (ISO, slash-separated, T-separated)
- One file (`surveillance_events_2026_03.csv`) uses `cam_id` instead of `location_id`; schema drift you'll need to handle in the combine step
- One row in `locations.csv` has a malformed latitude with a stray character

## Suggested Power Query exercises, in order

### 1. Foundations (single file)

- Load `citizens.csv`. Trim whitespace from `occupation`. Capitalise names properly.
- Replace the missing income values with the median income for that employment sector (use Group By plus Merge).
- Add a conditional column that flags any citizen aged over 65 with a Tier D score for "review".

### 2. Combine files from a folder

- Point Power Query at the folder of six surveillance event files. Use the "From Folder" connector. Walk through what the helper query and the sample file actually do, because most people use this feature without understanding it.
- Handle the schema drift: rename `cam_id` to `location_id` before the combine step, or use a custom transform function.
- Handle the three timestamp formats: parse with locale-aware date parsing, or split into separate transforms by month.

### 3. Merges (the SQL joins of Power Query)

- Inner join citizens to households on `household_id`. Now you have suburb information per citizen.
- Group surveillance events by `citizen_id` and count flagged events. Merge that count back onto citizens.
- Join social_credit_history to reason_codes to get human-readable reasons, then group by citizen_id to compute net score change over six months. Compare the calculated net change to the published `social_credit_score`.

### 4. The narrative reveal (analytical payload)

These queries surface the algorithmic bias built into the data:

- Average score by `indigenous_status`. Roughly 130 points lower for Indigenous citizens.
- Average score by suburb. Boundary Flats sits well below other suburbs.
- Surveillance event count per citizen, grouped by tier. Tier D citizens are surveilled disproportionately, which is both a cause and a consequence of their score.
- Flagged search categories per tier. Lower tiers show more "flagged" searches, but is that because they search differently, or because the algorithm flags their searches more readily? Discuss in class.

### 5. Unpivot and pivot

- Pivot search categories into columns, with each citizen as a row, counts as values. Now you have a wide table for clustering analysis.
- Unpivot months from a wide score-by-month table you build yourself from `social_credit_history`.

### 6. Custom M language

- Write an M function that classifies a citizen's risk based on their suburb, employment sector, and search profile. Apply it as a custom column.
- Use `List.Accumulate` to compute a rolling 30-day score for each citizen.

## Teaching uses beyond Power Query

- AI ethics discussion: where does the bias come from? Is it the data, the scoring rule, the policing patterns, all three?
- Data minimisation under privacy law: which columns would actually be lawful to collect under the Australian Privacy Principles?
- ASD Essential 8 angle: what's the access control model for data this sensitive?
- Indigenous data sovereignty (CARE Principles, AIATSIS Code): if this were real data, what consent and governance arrangements would be required, and would the surveillance regime survive them?

## Confidence and caveats

- The narrative-driven correlations (Indigenous status, suburb) are baked in deliberately and at exaggerated strengths so they're discoverable in a teaching session. Don't present the magnitudes as plausible real-world effect sizes.
- Income figures are rough but in the right ballpark for regional outback occupations as at 2026; not validated against any official labour-market source.
- Names are generated by Faker's en_AU locale; any resemblance to real Pandanus Reach residents is impossible because the town is fictional.
