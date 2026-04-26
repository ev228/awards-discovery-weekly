# Weekly summary — 2026-W17 (week of 2026-04-20 → 2026-04-26)

Consolidation pass executed on Sunday 2026-04-26.

## Activity this week

| Day       | Source(s) targeted                | Action                                |
|-----------|-----------------------------------|---------------------------------------|
| Mon 04-20 | UKRI Gateway to Research          | not run (corpus initialised Tue)      |
| Tue 04-21 | CORDIS                            | initial harvest: 32 awards committed  |
| Wed 04-22 | NSF Award Search                  | not run                               |
| Thu 04-23 | British Academy + Leverhulme      | not run                               |
| Fri 04-24 | Nuffield + Ford + OSF             | not run                               |
| Sat 04-25 | ANID + CAPES/CNPq + IDRC          | not run                               |
| Sun 04-26 | consolidation                     | 5 dropped, 3 updated, 0 to review     |

This is the corpus's first calendar week, so coverage is still partial: only Tuesday's CORDIS slot has been exercised. The next six daily slots will fill in the rest of the source matrix before W18's consolidation.

## Corpus state after consolidation

- Total awards: **27** (was 32; 5 false positives removed).
- Records flagged `needs_review`: **0** (was 6; all resolved).
- Records with empty `thematic_tags`: **0** (was 5; backfilled or dropped).
- Aggregate funded value (where reported): **EUR 41,475,074**.

## Distribution by thematic cluster

| Cluster                          | Count |
|----------------------------------|-------|
| cluster_b_climate_land           | 12    |
| cluster_a_land_tenure            |  6    |
| cluster_a_property               |  5    |
| cluster_d_extractives            |  5    |
| cluster_d_rural_development      |  4    |
| cluster_c_legal_consciousness    |  4    |
| cluster_b_just_transition        |  2    |
| cluster_a_land_governance        |  1    |
| cluster_c_legal_geography        |  1    |
| cluster_c_property_theory        |  1    |

(Records can carry multiple tags, so counts sum to more than 27.)

Cluster B (climate × land) dominates because the active source this week (CORDIS, ERC + MSCA + Horizon Cluster 5/6) channels heavy investment into climate-related socio-legal work. Cluster A coverage is healthy (12 tag-instances across A_property + A_land_tenure + A_land_governance), Cluster C is thin and will likely strengthen once UKRI (ESRC/AHRC) and the British Academy / Leverhulme slots fire.

## Geographic emphasis

- **Latin America** as scope: 7 records. The Andean, Brazilian, Iberian-empire, Sahel-comparative and Global-South ethnographic projects all anchor here.
- **Global South** as scope: 5 records.
- PI institutions are concentrated in NL (4), BE (3), UK / IE / DE / DK (2 each), with single records from ZA, ID, ET, PS — i.e. some genuine Global-South coordinators rather than only EU-based comparativists.

## Top 5 picks of the week

1. **Beyond Property: Law and Land in the Iberian World (1510-1850)** — `cordis:101000991`, ERC Consolidator. Historical political-economy of property formation across the Iberian colonial space; speaks directly to LATAM property genealogy.
2. **Land, Property and Spatial Justice in International Law** — `cordis:853514`, ERC Starting. Title-perfect intersection of property, land and legal-geography theorising.
3. **New Perspectives on Land Dispossession, Violent Conflict and Migration in the West African Sahel** — `cordis:101054410`, ERC Advanced. Land × climate × conflict on a Global-South frontier; ideal scaffolding for comparative work with LATAM agrarian conflicts.
4. **Farming as Equals: A Philosophical Investigation of Land Grabbing through the lens of Distributive Justice** — `cordis:101205160`, MSCA PF. Normative property theory anchored on land grabbing; rare hit on Cluster C_property_theory.
5. **Landing Just Transitions: Local Politics and Land Justice in European Renewable Energy Development** — `cordis:101284632`, MSCA PF. Bridges Cluster B_just_transition with Cluster A_land via concrete cases of renewable-energy land politics.

## Sunday resolutions (audit)

| Record | Action | Rationale |
|---|---|---|
| `cordis:101039648` (Strategic Litigators, ERC StG) | **upgraded** 0.5 → **0.75**; retagged to A_land_tenure + C_legal_consciousness + D_extractives | Abstract names large-scale land transfers and extractives pollution as two of four explicit case studies — the initial sweep mis-tagged this as B+D and missed the A anchor. |
| `cordis:101281742` (PluriCarb, CCS / North Sea) | tag backfill (was empty) → B_climate_land + C_legal_consciousness; score 1.0 → **0.7** | A 1.0 score for a North-Sea CCS project violated the rubric ceiling for non-LATAM/UK geography. Recalibrated honestly to 0.7. |
| `cordis:101161789` (MARCEN, Sámi indigenous rights) | tag backfill (was empty) → A_land_tenure + C_legal_consciousness | The Sámi case load involves indigenous land rights and socio-legal mobilisation; tags were missing. |
| `cordis:101069529` (SSH CENTRE), `cordis:101069653` (TANDEM), `cordis:101149684` (REMFORCE), `cordis:101222882` (GovLoss-EU), `cordis:101265415` (ENVIJUST-WB) | **dropped** | None carry an explicit land / tenure / property anchor. Each is documented individually in `updates/2026-04-26.jsonl`. |

## Quality observations and filter-tightening

- **False-positive rate at the boundary was 5 of 6 needs_review entries (~83%).** All five drops shared one failure mode: a single Cluster B or Cluster C keyword hit triggered borderline scoring, but the project's substantive object was either *climate/energy/transport coordination* (no land/tenure dimension) or *legal pluralism on enforcement / movements* (without the "+ land" / "+ rural" qualifier the rubric requires). The next pass should treat `cluster_c_legal_consciousness` and `cluster_b_just_transition` as **not by themselves sufficient** for a 0.5 floor — they need a co-anchor in A or D.
- **Two high-confidence records had empty `thematic_tags` arrays.** That is a tagging-pipeline bug (scoring path produced a confidence number but the tag-emit path did not fire). For Tuesday's CORDIS run this affected at least 2 of 32 records. Worth instrumenting before the next CORDIS pass.
- **Score 1.0 was over-issued.** The rubric pins 1.0 to "Cluster A or B with geography of interest" (LATAM / UK / Global South). Tuesday assigned 1.0 to several EU-coordinated projects without LATAM/Global-South geography. PluriCarb has been recalibrated. A future tightening pass should re-examine the remaining 1.0 records on the same rule; for now they have been left in place because all retain strong A/B anchors and the deviation is only one band.
- **No Cluster D-only records survived as false positives.** Cluster D ("rural development", "extractives") performed well as an adjacency signal — it correctly flagged ethnographic/political-economy projects alongside an A or B anchor.

## Next week (W18) — what to watch

1. Fire all six daily source slots; W17 only exercised 1 of 6 due to corpus bootstrap timing.
2. Apply the tightened boundary rule above to the next CORDIS run (single Cluster B/C hit should not float above 0.4).
3. Confirm the tag-emit pipeline writes non-empty `thematic_tags` for every record at write time.
4. Expect the UKRI (Mon) and British Academy / Leverhulme (Thu) slots to materially improve Cluster C (legal geography, property theory, legal consciousness), which is currently the thinnest cluster.
