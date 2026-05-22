# Weekly summary — ISO week 2026-W18 (2026-04-27 → 2026-05-03)

Consolidation pass run on Sunday 2026-05-03 UTC.

## Coverage this week

Only one harvest day produced new records this week: Tuesday 2026-04-21 (CORDIS).
The Mon/Wed/Thu/Fri/Sat slots have not yet executed against their respective
sources, so the corpus state at end of W18 is effectively the seed CORDIS
harvest plus today's consolidation.

| Day | Source(s) assigned | Status |
|---|---|---|
| Mon 04-27 | UKRI Gateway to Research | not run |
| Tue 04-28 | CORDIS | not run (seed harvest was 2026-04-21, week W17) |
| Wed 04-29 | NSF Award Search | not run |
| Thu 04-30 | British Academy + Leverhulme | not run |
| Fri 05-01 | Nuffield + Ford + OSF | not run |
| Sat 05-02 | IDRC, ANID, CAPES/CNPq | not run |
| Sun 05-03 | Consolidation | done (this report) |

## Corpus state after consolidation

- Total awards: **31** (down from 32 — one structural false positive removed).
- needs_review:true remaining: **0**.
- Mean relevance_score: 0.770 · range 0.50 – 1.00.

Score distribution:

| Bucket | Count |
|---|---|
| 0.90 – 1.00 | 11 |
| 0.70 – 0.89 |  6 |
| 0.50 – 0.69 | 14 |

## Distribution by thematic cluster

A record may carry more than one tag, so the columns below sum to more than 31.

| Cluster | Count |
|---|---|
| cluster_a_property             | 5 |
| cluster_a_land_tenure          | 4 |
| cluster_a_land_governance      | 2 |
| cluster_b_climate_land         | 13 |
| cluster_b_just_transition      | 5 |
| cluster_c_legal_geography      | 1 |
| cluster_c_legal_consciousness  | 3 |
| cluster_c_property_theory      | 1 |
| cluster_d_rural_development    | 5 |
| cluster_d_extractives          | 5 |

The corpus is heavily weighted toward Cluster B (climate × land) — partly an
artefact of CORDIS being the only source so far and Horizon Europe Cluster 5/6
calls being structurally climate-framed. Once UKRI, NSF and the foundations
come online, Cluster A and Cluster C should grow proportionally.

## Funder mix

| Funder | Count |
|---|---|
| European Research Council                       | 17 |
| MSCA Postdoctoral Fellowships                   | 11 |
| European Commission — Horizon Europe (other)    |  2 |
| European Commission — Horizon 2020              |  1 |

ERC + MSCA dominate by design (the Tuesday CORDIS playbook prioritises ERC
panels SH and MSCA-PF).

## Geographic scope

Latin-America-flagged records: **7**. Global-South-flagged records: **5**. The
remainder are flagged by host-country code only ("coordinated in NL/IE/FI/DK
/AT/UK/SE/PL/NO/IT/ID/DE/CH"). The host-country tagging convention is a
CORDIS-side limitation (no direct field for "country of study"), and it should
be revisited once a richer source allows extracting study geography from the
abstract.

## Records resolved from needs_review this week

| award_id | action | new score | note |
|---|---|---|---|
| cordis:101039648 | updated | 0.70 | Strategic litigators study with explicit large-scale-land-transfer and extractives case studies — re-tagged to `cluster_a_land_governance` + `cluster_d_extractives` + `cluster_c_legal_consciousness`. |
| cordis:101069529 | **removed** | — | SSH CENTRE is an EU coordination & support action / Cluster 5 SSH network; structural false positive on `cluster_b_climate_land`. |
| cordis:101069653 | updated | 0.50 | TANDEM: deliberative just-transition methodology in EU; kept as marginal cluster_b_just_transition reference. |
| cordis:101149684 | updated | 0.55 | REMFORCE: legal pluralism + radical environmentalism; tagged `cluster_c_legal_consciousness` + `cluster_b_climate_land`. |
| cordis:101222882 | updated | 0.50 | GovLoss-EU: law of governance of loss with agriculture/fishing as one regime; tagged just_transition + rural_development. |
| cordis:101265415 | updated | 0.55 | ENVIJUST-WB: green transition + environmental justice in Western Balkans. |

The full diffs are in `updates/2026-05-03.jsonl`.

## Top 5 awards in the corpus

1. **Beyond Property: Law and Land in the Iberian World (1510-1850)** — ERC
   Consolidator, Leibniz Universität Hannover (DE). Long-durée legal-history
   reframing of property in the Iberian colonial world; direct match for the
   property-theory and land-tenure clusters.
2. **Land, Property and Spatial Justice in International Law** — ERC Starting,
   University College Dublin (IE). Explicitly names the three core analytical
   axes of the researcher profile in its title.
3. **New Perspectives on Land Dispossession, Violent Conflict and Migration in
   the West African Sahel** — ERC Advanced, NMBU (NO). Land dispossession
   intersected with climate-displacement; rare clean overlap of clusters A, B
   and D.
4. **Farming as Equals: A Philosophical Investigation of Land Grabbing through
   the lens of Distributive Justice** — MSCA-PF, Universiteit Leiden (NL).
   Property-theory treatment of land grabbing; methodologically philosophical
   but a strong conceptual neighbour.
5. **Legal Governmentality — governing climate activism through criminal law
   and human rights in Europe** — ERC Starting, Universität Bern (CH).
   Sociolegal/legal-consciousness frame on climate activism enforcement;
   bridges Cluster B and Cluster C.

## Quality observations and tuning notes

- **Empty `thematic_tags` on a 1.0-scored record.** `cordis:101281742`
  (Transnational Carbon Governance: Legal Pluralism and Cross-Border CCS
  Regulation in the North Sea) has `relevance_score:1.0` but
  `thematic_tags:[]`. Almost certainly a tagging miss in the seed harvest —
  legal-pluralism + carbon governance ought to map to
  `cluster_c_legal_consciousness` + `cluster_b_climate_land`. Flagging as a
  candidate to fix in the next consolidation cycle (deliberately not touched
  today because the runbook only authorises sweeping recomputation when
  scoring criteria themselves change).
- **CORDIS dominance skews the corpus.** Until UKRI / NSF / foundations are
  harvested, all metrics are CORDIS-shaped. The current concentration in
  cluster_b is therefore not yet a reliable signal about the underlying
  research landscape.
- **False-positive pattern detected:** EU Coordination & Support Actions
  (CSAs / network projects) keyword-match heavily on cluster B vocabulary
  without containing any empirical research. SSH CENTRE was the canonical
  example removed today. The Tuesday playbook should add an explicit filter
  on the CORDIS `frameworkProgramme` / `fundingScheme` field to drop CSAs and
  similar coordination instruments before scoring — or, at minimum, demote
  them by 0.2 unless an empirical case-study signal is present in the
  abstract.
- **Host-country vs. study-country.** Geographic scope captured as "coordinated
  in XX" is not the same as the geography of interest of the project. Future
  harvests should extract country mentions from the abstract (regex over a
  curated country list) and split `geographic_scope` into
  `host_country` and `study_geography`. The Latin-America bucket (7) is
  reliable because it was set explicitly when an LA country appeared in the
  abstract; the host-country entries are not.
- **No false negatives detected this week** because no new candidates were
  evaluated. A real false-negative review will be possible only after a
  multi-source week.

## Recommendations for next week (W19)

1. Run all six harvest days as scheduled; the corpus needs source diversity
   before any further criteria tuning is meaningful.
2. Consider patching `cordis:101281742` thematic_tags during the next
   Sunday consolidation if the omission is confirmed.
3. Add a CSA / network-project demotion rule to the Tuesday CORDIS playbook
   (see false-positive note above).
4. Re-evaluate the geographic-scope schema after the Saturday LATAM harvest;
   that's where the host-country/study-country gap will hurt most.
