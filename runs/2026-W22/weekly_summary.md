# Weekly Summary — 2026-W22 (week ending 2026-05-31)

_Generated 2026-05-31T22:05:07Z (sunday consolidation mode)._

## Corpus state

- Total awards: **32**
- needs_review still open: **0**
- Records without any thematic tag: **0**

## Sources represented

- `cordis`: 32

> Note: only one source (`cordis`) has been ingested so far. The Monday (UKRI GtR), Wednesday (NSF), Thursday (British Academy + Leverhulme), Friday (Nuffield/Ford/OSF) and Saturday (IDRC/ANID/CAPES-CNPq) slots in the rotation have not yet produced runs that reached the corpus.

## Distribution by thematic cluster

| Cluster | Count |
|---|---:|
| `cluster_b_climate_land` | 13 |
| `cluster_a_property` | 5 |
| `cluster_b_just_transition` | 5 |
| `cluster_a_land_tenure` | 4 |
| `cluster_c_legal_consciousness` | 4 |
| `cluster_d_extractives` | 4 |
| `cluster_d_rural_development` | 4 |
| `cluster_c_legal_geography` | 2 |
| `cluster_a_land_governance` | 1 |
| `cluster_c_property_theory` | 1 |

## Distribution by relevance score

| Band | Count |
|---|---:|
| [0.90-1.00] | 11 |
| [0.70-0.90) | 5 |
| [0.50-0.70) | 11 |
| [<0.50] | 5 |

## Geographic scope (top 10)

- Latin America: 7
- Global South: 5
- coordinated in NL: 3
- coordinated in DK: 2
- coordinated in IE: 2
- coordinated in FI: 2
- coordinated in AT: 2
- coordinated in DE: 1
- coordinated in CH: 1
- coordinated in IT: 1

## Consolidation actions this week

- Resolved `needs_review:true` → `false`: **6** records
- Enriched empty `thematic_tags`: **5** records
- Updates logged in `updates/2026-05-31.jsonl`: **8** entries
- Rebuilt `normalized/by_cluster/*.jsonl` shards from updated corpus

### Resolution log

- `cordis:101281742` — fields changed: thematic_tags, relevance_justification; new score: n/a; new tags: ['cluster_c_legal_geography']
- `cordis:101161789` — fields changed: thematic_tags, relevance_justification; new score: n/a; new tags: ['cluster_c_legal_consciousness']
- `cordis:101039648` — fields changed: thematic_tags, relevance_score, needs_review, relevance_justification; new score: 0.45; new tags: ['cluster_c_legal_consciousness']
- `cordis:101069529` — fields changed: relevance_score, needs_review, relevance_justification; new score: 0.3; new tags: n/a
- `cordis:101069653` — fields changed: relevance_score, needs_review, relevance_justification; new score: 0.45; new tags: n/a
- `cordis:101149684` — fields changed: thematic_tags, relevance_score, needs_review, relevance_justification; new score: 0.45; new tags: ['cluster_c_legal_consciousness']
- `cordis:101222882` — fields changed: thematic_tags, relevance_score, needs_review, relevance_justification; new score: 0.4; new tags: ['cluster_b_just_transition']
- `cordis:101265415` — fields changed: thematic_tags, relevance_score, needs_review, relevance_justification; new score: 0.55; new tags: ['cluster_b_just_transition', 'cluster_b_climate_land']

## Observations on corpus quality

- **Source coverage is severely imbalanced.** Every record in the corpus comes from CORDIS (Horizon Europe / ERC / MSCA). The other ten configured sources have not yet contributed. The rotation needs at least one cycle through the week before the corpus reflects the researcher's full scope.
- **Geographic skew toward Europe.** With CORDIS as the only feed, every geographic_scope value is a `coordinated in <EU country code>` string. The researcher's stated focus on Latin America (Chile, Colombia, Brazil, Mexico) and the comparative UK/Global South axis is structurally absent. Saturday's IDRC/ANID/CAPES-CNPq slot and Monday's UKRI feed are the natural correctives.
- **Cluster B (climate × land) dominates** with 13 records — a CORDIS artefact: Horizon Europe Cluster 5 and Cluster 6 calls explicitly target climate adaptation, just transition and rural land use, so the source over-represents this cluster relative to the researcher's core (Cluster A: property / land tenure / land governance, currently 9 records combined).
- **Cluster C is thin** (4 records after consolidation), which is unusual given the researcher's critical legal studies / legal geography orientation. Once UKRI ESRC/AHRC and British Academy feeds are flowing, this cluster should grow faster than the others.
- **Borderline-relevance records (0.30-0.50) merit attention.** Five of the six just-resolved entries sit below 0.50. They are kept in the corpus as a historical artefact of the initial Tuesday run, but the proposal-writing agent downstream should probably filter on `relevance_score >= 0.5` to avoid noise.
- **No false-negative signal available yet.** With only one day's worth of CORDIS data, there is no comparative basis to detect missed projects. Re-evaluate after one full weekly rotation.

## Suggestions for next week's filter tuning

- Tighten the auto-tagger: records currently getting `cluster_b_climate_land` purely from the word 'climate' in an abstract about coordination, energy policy or finance should be downscored. Require co-occurrence with a land/tenure/property/rural lexeme to assign Cluster B.
- Add a Cluster A boost for abstracts mentioning indigenous land rights, communal title, agrarian reform, titling, or rural cadastre — currently under-tagged.
- For Saturday's Latin American feeds, lower the relevance threshold to 0.45 to compensate for shorter abstracts; manually upgrade with `needs_review:true` rather than discard.