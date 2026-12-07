# Sports rule changes, 1990–2026

This catalog records 643 sourced entries across nine sports, grouped by year from 1990 through December 7, 2026. It includes 107 roster, labor and administration entries, 193 prior-rule comparisons, and 253 structured numeric measures across 163 entries. **The catalog is partial.** An empty competition-year cannot be used as evidence that the rules stayed the same.

## Sports

Each folder includes a year-by-year chronology, CSV and JSONL data, a flat `numeric-changes.csv` table, coverage by competition and year, and its source register.

| Sport | Entries | Chronology | Machine-readable | Coverage |
| --- | ---: | --- | --- | --- |
| American football | 96 | [By year](american-football/by-year.md) | [CSV](american-football/changes.csv) · [JSONL](american-football/changes.jsonl) | [NCAA and NFL](american-football/coverage.md) |
| Basketball | 224 | [By year](basketball/by-year.md) | [CSV](basketball/changes.csv) · [JSONL](basketball/changes.jsonl) | [NCAA men, NCAA women, NBA and WNBA](basketball/coverage.md) |
| Ice hockey | 125 | [By year](ice-hockey/by-year.md) | [CSV](ice-hockey/changes.csv) · [JSONL](ice-hockey/changes.jsonl) | [NHL and women's professional leagues](ice-hockey/coverage.md) |
| Baseball | 70 | [By year](baseball/by-year.md) | [CSV](baseball/changes.csv) · [JSONL](baseball/changes.jsonl) | [MLB and NCAA](baseball/coverage.md) |
| Softball | 14 | [By year](softball/by-year.md) | [CSV](softball/changes.csv) · [JSONL](softball/changes.jsonl) | [NCAA](softball/coverage.md) |
| Golf | 26 | [By year](golf/by-year.md) | [CSV](golf/changes.csv) · [JSONL](golf/changes.jsonl) | [USGA, R&A and PGA TOUR](golf/coverage.md) |
| International soccer | 40 | [By year](international-soccer/by-year.md) | [CSV](international-soccer/changes.csv) · [JSONL](international-soccer/changes.jsonl) | [IFAB and national-team tournaments](international-soccer/coverage.md) |
| Cricket | 41 | [By year](cricket/by-year.md) | [CSV](cricket/changes.csv) · [JSONL](cricket/changes.jsonl) | [MCC, ICC and domestic competitions](cricket/coverage.md) |
| Tennis | 7 | [By year](tennis/by-year.md) | [CSV](tennis/changes.csv) · [JSONL](tennis/changes.jsonl) | [ITF, ATP, WTA and Grand Slams](tennis/coverage.md) |

## Combined files

| File | Contents |
| --- | --- |
| [by-year.md](by-year.md) | Chronological list with the competition, season, rule summary and source for each entry. |
| [changes.csv](changes.csv) | Flat dataset of the same entries. |
| [changes.jsonl](changes.jsonl) | The same dataset with integer years, typed numeric changes, and JSON nulls for unknown or inapplicable fields. |
| [numeric-changes.csv](numeric-changes.csv) | One row per measured quantity, with before, after, unit, and delta when both values are comparable. Join on `change_id`. |
| [coverage.md](coverage.md) | Coverage and outstanding research for each of the 32 tracked competitions and governing codes. |
| [coverage.csv](coverage.csv) | Coverage by competition and year, including the number of entries in each applicable companion index. |
| [sources.csv](sources.csv) | Source register keyed by `source_id`. |
| [ifab-accepted-proposals.csv](ifab-accepted-proposals.csv) | 770 accepted entries from IFAB's proposal archive, with decision year, law, section and links to the source records. |
| [ncaa-football-provision-diffs.csv](ncaa-football-provision-diffs.csv) | 652 provision differences from CollegeFootballDigest, with earliest possible season and first observed edition year. |

## Scope

The catalog includes playing rules, officiating, equipment, timing, scoring, roster composition, movement and eligibility, trades, drafts, recruiting, agents, collective bargaining, compensation, revenue sharing, ownership, coaching, and practice. Shared NCAA policies on direct benefits, NIL, and transfer eligibility appear once in the football catalog, with cross-links from the other NCAA sports. Sport-specific NCAA rules appear in the corresponding sport.

Soccer covers the shared IFAB Laws of the Game and men's and women's senior national-team competitions. Tournament entries currently cover the FIFA World Cups, UEFA EUROs and selected UEFA Nations League rules. The cricket scope includes the MCC laws, ICC international playing conditions and selected domestic or franchise competitions. Golf includes the common USGA/R&A code and selected PGA TOUR regulations. For women's pro hockey, the North American scope distinguishes the PWHL, the NWHL founded in 2015 and later named PHF, the original NWHL, the CWHL, the WWHL and the PWHPA. Several predecessor archives still lack confirmed annual records.

## Before, after and numeric data

- `summary` describes the revised rule, and `previous_rule` records the earlier rule or policy where verified. `comparison_status` is `described` when prior information is present, `prior_unverified` when the prior provision has not been established, or `baseline` for a published edition or inaugural rule without a predecessor in the catalog.
- `rule_domain` identifies playing or governance entries. `rule_topic` helps filter specific subjects such as replay, timeouts, salaries, eligibility or recruiting.
- `numeric_changes` is an array of `metric`, `before`, `after`, and `unit` objects. CSV stores the array as JSON text. An empty array means no structured quantity has been recorded for that entry. A null side is unknown or inapplicable. Zero is an actual zero. The flat table computes `delta` as after minus before for paired values.
- Different measures use separate rows. For example, a former NCAA scholarship ceiling and a new roster limit are both numeric, but a subtraction between them would be misleading. Check `applicability` for phase-ins, conditional limits and the distinction between an active roster and a dressed lineup.
- `effective_date` is populated only where a specific date was verified. `additional_source_id` and `additional_source_url` give further evidence, which may be the prior rule, the signed agreement, or an implementation notice.

## Dates and status

- `year` is the first year of the recorded playing season. For a season spanning two calendar years, `2025-26` maps to `2025`. NCAA baseball and softball spring-season records use the spring calendar year. Historical summaries sometimes identify a season without a precise effective date.
- `status` distinguishes adopted rules, trials, clarifications, points of enforcement, published editions and inaugural baselines. `adopted` does not imply that a change still applies today or that every division or competition implemented it.
- `rule_ref` records the provision when captured. A blank does not imply that the source lacks a rule number.
- `catalog_status` is `partial` when the catalog contains one or more entries, `no_curated_rows` when no entries have been summarized, `archive_gap` where a tracked predecessor's archive remains to be recovered, or `out_of_scope_in_year` outside a tracked competition's operating window. `committee_reported_no_changes` records an explicit statement in the NCAA women's basketball chronology about committee approvals in the specified season.
- Companion counts are source-entry counts and can overlap the main catalog. The totals cannot be added to obtain the number of unique playing-rule changes.

## Companion source limitations

- **IFAB.** The archive returned 863 proposals for 1990–2026. The companion file includes the 770 marked accepted. The source can contain linked amendments or multiple records for the same issue. `proposal_year` is the archive's year and may differ from the effective season or a competition's implementation date. Each row links to the archive's year view and the individual proposal record. [IFAB proposals](https://theifab.com/history/all-proposals/) · [Official Laws editions](https://www.theifab.com/documents/?documentType=law-book&language=en)
- **NCAA football.** The source compares the first sentence of provisions across available editions beginning with the 2000 baseline. It can miss changes elsewhere in a provision and counts additions, removals, moves and retitling. The source reports missing editions for 2010, 2014, 2017, 2024 and 2025. `season` is the first observed edition and `earliest_season` is the lower bound supplied by the source. The indexed metadata was compiled by CollegeFootballDigest from Pierce's provision dataset and is attributed under CC BY 4.0. [CollegeFootballDigest methodology and download](https://collegefootballdigest.com/data/rule-changes)

## Research status

The CSV and JSONL were checked for matching records and unique identifiers. Coverage counts were reconciled against the main catalog. IFAB pagination was checked against the archive's total, and the provision index was checked for valid year ranges. These checks validate the exports and source counts. Completeness requires adjacent rulebook comparisons and reconciliation with effective-date notices, with separate tracks for competition overrides and experiments.

The continuation points are in [coverage.md](coverage.md). The priority work is to recover annual primary-source material for the historic NCAA, NFL, NBA, WNBA and MLB gaps and locate the predecessor women's hockey rulebooks. International soccer still needs an edition-by-edition review of major national-team tournaments, including confederation championships outside UEFA. Cricket still needs a defined inventory of domestic competitions.
