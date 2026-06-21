# Weekly Summary — 2026-W25 (Sunday consolidation, 2026-06-21)

## Mode

Sunday is consolidation: no new sources were harvested. Work this week consisted of
(i) resolving the six `needs_review:true` records carried over from the seeding run on
2026-04-21, and (ii) regenerating the `by_cluster/` shards from the canonical
`thematic_tags` so downstream consumers read a consistent slice.

## Corpus state after consolidation

| Metric | Value |
|---|---|
| Total awards in corpus | 32 |
| Records with `needs_review:true` | 0 (was 6) |
| Sources represented | 1 (`cordis`) |
| Runs completed (incl. this one) | 2 |

The corpus is still single-source. CORDIS was the only feed wired up during the
seeding run; UKRI, NSF, British Academy, Leverhulme, Nuffield, Ford, OSF, IDRC,
ANID, and CAPES/CNPq are configured in the manifest but have not yet contributed
records. Their next opportunity arrives on their assigned weekday.

## Distribution by thematic cluster

| Cluster | Records |
|---|---|
| cluster_a_property | 5 |
| cluster_a_land_tenure | 4 |
| cluster_a_land_governance | 2 |
| cluster_b_climate_land | 12 |
| cluster_b_just_transition | 4 |
| cluster_c_legal_consciousness | 3 |
| cluster_c_legal_geography | 1 |
| cluster_c_property_theory | 1 |
| cluster_d_rural_development | 5 |
| cluster_d_extractives | 5 |

Records can carry multiple tags, so the column does not sum to 32.

Cluster B (climate × land) is the largest single bucket and now sits at 12
records — a reflection of how strongly Horizon Europe Cluster 5 and ERC are
funding climate-adjacent socio-environmental work. Cluster A (property/land/tenure
proper) totals 11 when its three sub-tags are summed, which is the volume the
proposal-writing agent is most likely to draw on directly. Cluster C is thin
(5 records across three sub-tags), as expected for a CORDIS-only slice — UK
funders (especially ESRC and Leverhulme) typically supply more of the
legal-geography / legal-consciousness signal once Monday and Thursday are
wired up.

## Distribution by relevance score

| Bucket | Records |
|---|---|
| [0.9, 1.0] | 11 |
| [0.7, 0.9) | 5 |
| [0.5, 0.7) | 15 |
| [0.0, 0.5) | 1 |

The 0.5–0.7 band now dominates, which is the expected shape after a consolidation
pass: marginal projects that were not strong enough for an unflagged commit but
not weak enough to discard remain visible but downweighted. The single record
under 0.5 is `cordis:101069529` (SSH CENTRE), kept for audit trail but explicitly
flagged as below the operational threshold; downstream consumers should filter on
`relevance_score >= 0.5`.

## Geographic distribution

| Scope | Records |
|---|---|
| Latin America | 7 |
| Global South | 5 |
| coordinated in NL | 3 |
| coordinated in DK | 2 |
| coordinated in IE | 2 |
| coordinated in FI | 2 |
| coordinated in AT | 2 |
| coordinated in DE, CH, IT, PL, SE, UK, ID, CZ, NO | 1 each |

Latin America (7) and Global South (5) together make 12 records — well above
the share that would be expected from a CORDIS-only feed if relevance were
geography-blind, which is encouraging for the researcher's substantive focus.
That said, the geographic_scope field is currently populated by a coarse
heuristic ("Latin America", "Global South", or "coordinated in {country}"). It
does not yet distinguish, for example, "research conducted in Brazil" from
"researcher based in NL writing about Brazil", and there is no country-level
breakdown inside the Latin America bucket. This is the most impactful field to
refine in a future calibration pass.

## Resolution of `needs_review:true` records

All six flagged records were reviewed against their full abstracts.

| award_id | Title (short) | Action | New score | Notes |
|---|---|---|---|---|
| cordis:101039648 | Transnational Strategic Litigators | promoted | 0.65 | Two of four case studies are "large-scale land transfers" and "pollution caused by extractives"; the original tagging missed the land-governance hook. |
| cordis:101069529 | SSH CENTRE | demoted | 0.30 | Coordination/network project for SSH research; no land/property hook. Kept in corpus for audit but below 0.5 operational threshold. |
| cordis:101069653 | TANDEM (just-transition methodology) | confirmed marginal | 0.55 | Methodology project covering urban and rural populations; useful as background but thin direct land/tenure focus. |
| cordis:101149684 | REMFORCE (radical environmentalism) | confirmed marginal | 0.55 | Explicit legal-pluralism framing on environmental movements; aligns with Cluster C even though land is not focal. |
| cordis:101222882 | GovLoss-EU | confirmed marginal | 0.55 | One of three regime complexes is agriculture and fishing — rural-economy hook for socio-legal framing of dispossession-by-transition. |
| cordis:101265415 | ENVIJUST-WB | confirmed marginal | 0.50 | Periphery green-transition political economy; useful Global-South-parallel framing for Western Balkans comparison. |

The full diffs are recorded in `updates/2026-06-21.jsonl`.

## Filter-quality observations

1. **Missed land hook on Strategic Litigators.** The seeding run scored
   `cordis:101039648` at 0.5 because the keyword scan found "climate" and
   "extractives industries" but not the phrase "large-scale land transfers".
   The phrase appears once in the abstract, embedded in a list of case studies.
   Suggested calibration: the keyword scorer should treat "land transfer(s)",
   "land deal(s)", and "land grab(bing)" as Cluster A signals — they currently
   do not appear to be in the lexicon.

2. **False positives from SSH coordination projects.** Two records
   (`cordis:101069529` SSH CENTRE and `cordis:101069653` TANDEM) entered the
   needs-review band because their abstracts repeat Cluster B vocabulary
   without doing primary research. The shared signal is that they are network
   or methodology projects (Horizon Europe coordination-style calls). A future
   filter could downweight records whose scheme begins with
   `HORIZON-CL5-...-D2-...` when the abstract lacks any Cluster A keyword.

3. **Cluster C is undercounted in a CORDIS-only slice.** Only five records
   carry a Cluster C tag, and only one carries `cluster_c_legal_geography`.
   This is consistent with CORDIS prioritising applied SSH; legal-geography
   and legal-consciousness signals will come predominantly from UKRI (ESRC,
   AHRC) and Leverhulme. Not a filter problem — a coverage problem to be
   fixed by activating Monday and Thursday.

4. **`geographic_scope` is the weakest normalized field.** The current
   "coordinated in {country}" convention is not equivalent to "research about
   {country}", and the Latin America / Global South tags are ad-hoc. Once
   multi-source data lands, normalising to a controlled vocabulary
   (country-of-fieldwork, country-of-host-institution, regional scope tag)
   would substantially improve downstream filtering.

5. **`pi.name` is always `null`.** The seeding run only captured the host
   institution; the CORDIS search JSON does not include the PI on the listing
   endpoint. Filling this in requires a per-project follow-up to the
   `participants` endpoint. Worth scheduling for the next Tuesday pass.

## Next-week priorities

- Monday (UKRI Gateway to Research) — first activation. Should materially
  thicken Cluster C and add UK-domestic and Global-South records via ESRC.
- Tuesday (CORDIS) — incremental window (last 7 days); also worth a
  one-time backfill of PI names via the participants endpoint.
- Wednesday (NSF) — first activation. Expected to be smaller than UKRI but
  will add SBE / BCS records.
- Thursday (British Academy + Leverhulme) — first activation; Leverhulme in
  particular should help Cluster C.

## Pointers

- Canonical corpus: `normalized/corpus.jsonl`
- Cluster shards (regenerated this run): `normalized/by_cluster/*.jsonl`
- Diff log for this consolidation: `updates/2026-06-21.jsonl`
- Per-run record: `runs/2026-06-21/run.json`
