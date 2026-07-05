# Weekly consolidation — ISO week 2026-W27 (Sun 2026-07-05)

## Corpus state after consolidation

- Total awards in corpus: **27** (was 32 before consolidation — 5 removed, 3 field-updated).
- Records still flagged `needs_review:true`: **0**.
- Records with empty `thematic_tags`: **0**.
- Corpus schema validated as JSONL.

## Distribution by thematic cluster

Records tagged with at least one child of each cluster (a record may span
multiple clusters):

| Cluster | Records | Share of corpus |
| --- | ---: | ---: |
| A — property, tenure, land governance | 10 | 37% |
| B — climate × land / just transition | 13 | 48% |
| C — legal geography / legal consciousness / property theory | 6 | 22% |
| D — rural development / extractives (adjacent) | 9 | 33% |

Tag frequency (individual thematic_tag counts):

| Tag | Count |
| --- | ---: |
| cluster_b_climate_land | 12 |
| cluster_a_property | 5 |
| cluster_d_extractives | 5 |
| cluster_a_land_tenure | 4 |
| cluster_d_rural_development | 4 |
| cluster_a_land_governance | 3 |
| cluster_b_just_transition | 2 |
| cluster_c_legal_geography | 2 |
| cluster_c_legal_consciousness | 2 |
| cluster_c_property_theory | 2 |

## Distribution by relevance score

| Bucket | Count |
| --- | ---: |
| ≥ 0.9 (perfect fit) | 11 |
| 0.7 – 0.9 (strong fit) | 6 |
| 0.5 – 0.7 (partial fit) | 10 |
| < 0.5 | 0 |

## Distribution by geographic scope

- Latin America: 7 records
- Global South (unspecified region): 5 records
- EU host-country coordination without stated field geography: 14 records
- UK-coordinated: 1 record

The corpus is currently heavily EU/ERC-dominated because only CORDIS has been
walked in this initialization window. Six days of source-specific walks still
need to run for the first time (UKRI-GtR Monday, NSF Wednesday, British
Academy/Leverhulme Thursday, Nuffield/Ford/OSF Friday, IDRC/ANID/CAPES/CNPq
Saturday). The Latin-America share should rise materially once IDRC, ANID and
CAPES/CNPq walks complete.

## Distribution by funder

| Funder | Records |
| --- | ---: |
| European Research Council | 16 |
| European Commission — MSCA | 9 |
| European Commission — Horizon Europe | 1 |
| European Commission — Horizon 2020 | 1 |

## Resolved from needs_review this week

Six records entered the week flagged `needs_review:true`. Each was
re-read against the researcher-profile filter. Results:

| award_id | Decision | Rationale |
| --- | --- | --- |
| cordis:101039648 (Strategic Litigators) | **Retained + upgraded** to 0.72; tags now cover Cluster A land governance, Cluster C legal geography, Cluster D extractives | The full abstract explicitly names "large-scale land transfers" and "pollution caused by extractives industries" as two of four case studies — direct property/land nexus that the auto-tagger missed |
| cordis:101069529 (SSH CENTRE) | Removed | SSH-STEM consortium for EU Green Deal delivery; no property, tenure, or land-governance axis |
| cordis:101069653 (TANDEM) | Removed | Deliberative appraisal of energy/mobility transition policies; just-transition wording but no rural/property dimension |
| cordis:101149684 (REMFORCE) | Removed | Legal pluralism applied to radical environmental movements — critical-legal-studies adjacent but no territorial/property axis |
| cordis:101222882 (GovLoss-EU) | Removed | Regulatory-theory project on assisting "losers" of transformation; no land/property framing |
| cordis:101265415 (ENVIJUST-WB) | Removed | Environmental justice in the Western Balkans; no property/land/tenure axis |

All six decisions are logged as diffs in `updates/2026-07-05.jsonl`.

## Tag augmentation on previously-retained records

Two records had `relevance_score` ≥ 0.65 but empty `thematic_tags` from
the initial walk. Consolidation added tags without changing the score:

- cordis:101281742 (Transnational Carbon Governance / CCS legal pluralism) → `cluster_b_climate_land`, `cluster_c_property_theory`
- cordis:101161789 (MARCEN — Indigenous rights + transitional justice in the Nordics) → `cluster_a_land_governance`, `cluster_c_legal_consciousness`

## Quality observations

**What is working.** Cluster A (property/land) records are almost all
paired with an explicit study region and a legible legal framing —
Iberian world, West African Sahel, Palestine/Morocco/Tunisia, Andes —
which is what the downstream proposal-writing agent needs.

**Where the auto-tagger drifts.** The initial CORDIS ingest tagged five
records at exactly 0.5 with `needs_review:true` on the strength of a
single keyword hit (usually one of "climate", "just transition",
"loss"). Four of those five were false positives on close reading.
Signal-per-cluster caps that trigger `needs_review` should probably
require ≥ 2 corroborating hits or a hit in title+abstract, not a single
abstract term.

**Where the auto-tagger under-scores.** cordis:101039648 (Strategic
Litigators) is the mirror case: the aggregate score was 0.5 even though
the abstract lists "large-scale land transfers" and extractives
pollution as case studies. The scoring rule probably weights title
tokens too heavily and full-abstract token co-occurrence too little.

**Empty-tag high-score records.** Five retained records had score
≥ 0.65 with no thematic_tags — meaning the score was pushed up by
keyword hits that never landed in the tag taxonomy. This week two of
those were tag-augmented; the other three (101281742 pre-augmentation,
101149684 removed, 101222882 removed) shared a "legal pluralism +
environmental" pattern that the taxonomy currently under-serves. If a
future run keeps seeing this pattern with a property axis, we may want a
`cluster_c_legal_pluralism` tag.

**EU-only concentration.** The corpus is 100% CORDIS this week because
the daily rotation has not yet fired for the other six source families
even once. Next week's coverage of UKRI-GtR, NSF, British
Academy/Leverhulme, Nuffield/Ford/OSF, and the Latin-American funders
will be the first real test of the deduper across sources.

## Recommendations for the filter

1. Require ≥ 2 corroborating cluster signals (or 1 title + 1 abstract
   hit) before emitting a `needs_review:true` record at score 0.5. This
   week's 5/6 false-positive rate suggests the current single-hit rule
   is too permissive.
2. When abstract text includes "case studies of" / "case study on" /
   "focusing on", give the following noun phrase a token-weight bonus.
   That would have caught 101039648 automatically.
3. Consider adding a `cluster_c_legal_pluralism` tag scoped to projects
   that combine `legal pluralism` with a territorial or resource-rights
   axis (`land`, `water`, `commons`, `indigenous`, `carbon storage`).

## Pointers

- Corpus: `normalized/corpus.jsonl` (27 records)
- Cluster shards: `normalized/by_cluster/*.jsonl`
- Diff log for this consolidation: `updates/2026-07-05.jsonl`
- Consolidation run stats: `runs/2026-07-05/run.json`
