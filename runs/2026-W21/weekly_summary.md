# Weekly consolidation summary — 2026-W21

_Generated on Sunday 2026-05-24 (UTC)._

## Corpus size after consolidation

- Total records: **29**
- Records resolved this week (kept after review): **3**
- Records dropped this week (false positives): **3**
- Records still flagged `needs_review:true`: **0**

## Distribution by source

| Source | Records |
| --- | ---: |
| cordis | 29 |

## Distribution by thematic cluster tag

| Cluster tag | Records |
| --- | ---: |
| `cluster_b_climate_land` | 12 |
| `cluster_a_property` | 5 |
| `cluster_d_extractives` | 5 |
| `cluster_d_rural_development` | 5 |
| `cluster_a_land_tenure` | 4 |
| `cluster_c_legal_consciousness` | 3 |
| `cluster_b_just_transition` | 3 |
| `cluster_a_land_governance` | 2 |
| `cluster_c_property_theory` | 1 |
| `cluster_c_legal_geography` | 1 |

## Relevance-score buckets

| Bucket | Records |
| --- | ---: |
| [0.95, 1.00] | 10 |
| [0.80, 0.95) | 4 |
| [0.70, 0.80) | 3 |
| [0.60, 0.70) | 9 |
| [0.50, 0.60) | 3 |

## Geographic-scope tallies (top 10)

| Scope | Records |
| --- | ---: |
| Latin America | 7 |
| Global South | 5 |
| coordinated in NL | 3 |
| coordinated in DK | 2 |
| coordinated in IE | 2 |
| coordinated in DE | 1 |
| coordinated in CH | 1 |
| coordinated in IT | 1 |
| coordinated in PL | 1 |
| coordinated in SE | 1 |

## Top schemes (top 10)

| Scheme | Records |
| --- | ---: |
| ERC Starting Grant | 11 |
| MSCA Postdoctoral Fellowships | 10 |
| ERC Consolidator Grant | 4 |
| ERC Advanced Grant | 2 |
| HORIZON-CL6-2021-GOVERNANCE-01 | 1 |
| H2020-LC-CLA-2019-2 | 1 |

## Resolution of `needs_review` records flagged on 2026-04-21

### Kept after re-evaluation

- **cordis:101039648** — The Agency of Transnational Strategic Litigators in Global Governance
  - new relevance_score: `0.85`
  - new thematic_tags: `cluster_a_land_governance`, `cluster_b_climate_land`, `cluster_c_legal_consciousness`, `cluster_d_extractives`
  - note: Resolved on consolidation: re-read full abstract; encaje fuerte.
- **cordis:101149684** — In a Space of ‘Illegal Lawfulness': The Normative Order of Radical Environmental Movements and the Enforcement of International Environmental Law”
  - new relevance_score: `0.55`
  - new thematic_tags: `cluster_c_legal_consciousness`
  - note: Resolved on consolidation: marginal, kept for legal-pluralism theory.
- **cordis:101222882** — The Governance of Loss in the European Union
  - new relevance_score: `0.55`
  - new thematic_tags: `cluster_b_just_transition`, `cluster_d_rural_development`
  - note: Resolved on consolidation: agricultural case study + socio-legal method.

### Dropped as false positives

- **cordis:101069529** — Social Sciences and Humanities for Climate, Energy aNd Transport Research Excellence
  - previous relevance_score: `0.5`
  - reason: SSH CENTRE is a Horizon Europe Cluster 5 coordination project on climate/energy/transport SSH research excellence. No substantive land, tenure, property, or legal-territorial dimension in the abstract. False positive driven by generic SSH + climate vocabulary.
- **cordis:101069653** — Transdisciplinary ANd Deliberative equity appraisal of transition policies in Energy and Mobility
  - previous relevance_score: `0.5`
  - reason: TANDEM evaluates equity of energy and mobility transition policies via deliberative methods. The 'rural populations' mention is incidental; the project has no land/property/tenure component. False positive on just-transition keyword.
- **cordis:101265415** — Green Transition and Environmental Justice in the European Periphery: Asymmetries and Contestation in the Western Balkans
  - previous relevance_score: `0.5`
  - reason: ENVIJUST-WB studies green-transition asymmetries in the Western Balkans via political economy and core-periphery theory. No land, tenure, property, or legal-territorial dimension; closer to comparative political economy than socio-legal studies of property. False positive on just-transition keyword.

## Patterns and quality observations

- The current corpus is 100% CORDIS (Tuesday source). All other day-of-week fuentes (UKRI GTR, NSF, British Academy, Leverhulme, Nuffield, Ford, OSF, IDRC, ANID, CAPES/CNPq) are still pending their first harvest — diversifying source coverage is the top corpus-quality priority for the next two weeks.
- False-positive pattern: generic SSH + climate / just-transition vocabulary in EU coordination projects (HORIZON-CL5) passes the current scorer without having any land/tenure/property substance. Tighten Cluster B scoring to require co-occurrence of land/tenure/rural lexicon, not just climate+justice+transition. The three dropped records this week (101069529, 101069653, 101265415) all fit this pattern.
- Strong-fit cluster: ERC Starting/Consolidator/Advanced grants and MSCA Postdoctoral Fellowships with explicit Latin America / Global South framing concentrate in the 0.90–1.00 band; these are the highest-value records for the downstream proposal-writing agent and should be surfaced first.
- `geographic_scope` field on CORDIS is currently populated with the host organisation country code (e.g. `coordinated in NL`) rather than research-site geographies. This is a known limitation of the public CORDIS JSON; future enrichment should parse the abstract for explicit country mentions and the participant list for fieldwork-site institutions.
- One record kept this week (`cordis:101149684`, REMFORCE) is genuinely marginal: legal-pluralism framing but no land/property substance. Flagged for a re-evaluation pass once UKRI/NSF records widen the comparison set.

## Suggested filter adjustments for next week

1. **Cluster B (climate × land/property):** require at least one Cluster A lexeme (land, tenure, property, rural, agrarian, displacement, dispossession, communal, smallholder) in the same abstract — not just climate + justice + transition. This would have filtered out 3/3 false positives this week.
2. **Cluster C adjacency cap:** records matching only Cluster C lexemes (legal pluralism, legal consciousness, legal geography) without a land/property/tenure co-occurrence should ceiling at relevance_score 0.55 and always carry `needs_review:true` until manually triaged.
3. **CORDIS scheme prior:** ERC Starting/Consolidator/Advanced and MSCA Postdoctoral Fellowships in SH panels can carry a small score bonus (+0.05) given their disproportionate representation in the 0.90+ band; HORIZON-CL5-* schemes should carry a small penalty (-0.05) given the false-positive pattern.
