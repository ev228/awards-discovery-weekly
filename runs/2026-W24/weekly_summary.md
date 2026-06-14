# Weekly consolidation — 2026-W24 (Sunday 2026-06-14)

This is the first consolidation report since the corpus was scaffolded on
2026-04-21. Only one harvesting run has occurred in the interim (CORDIS,
Tuesday 2026-04-21, 32 records committed). No weekday runs were executed
between 2026-04-22 and 2026-06-13, so the cluster, geography, and funder
distributions below reflect a single source and should not be read as a
steady-state picture of the corpus.

## Corpus snapshot after consolidation

- **Total awards:** 29 (was 32 before review)
- **Sources represented:** `cordis` only
- **needs_review remaining:** 0
- **JSONL integrity:** validated with `jq -e .`

## Distribution by thematic cluster

A single award can carry multiple tags, so counts sum to more than 29.

| Cluster | Count |
|---|---|
| cluster_b_climate_land | 13 |
| cluster_a_property | 5 |
| cluster_d_extractives | 5 |
| cluster_a_land_tenure | 4 |
| cluster_b_just_transition | 4 |
| cluster_d_rural_development | 4 |
| cluster_c_legal_geography | 3 |
| cluster_c_legal_consciousness | 2 |
| cluster_a_land_governance | 1 |
| cluster_c_property_theory | 1 |

## Geographic scope

Latin America (7) and Global South (5) dominate the substantive
geography. The remaining records carry only an EU coordinator country
("coordinated in NL", "coordinated in DK", etc.) because the CORDIS
harvester recorded coordinator nationality as a fallback when the abstract
did not name a study region. This should be revisited once UKRI, NSF, and
the foundation sources come online — those records normally name a study
geography in the abstract directly.

## Funder and scheme mix

| Funder | Records |
|---|---|
| European Research Council | 16 |
| MSCA (Postdoctoral Fellowships) | 10 |
| Horizon Europe (Clusters 5/6) | 2 |
| Horizon 2020 | 1 |

Skewing toward ERC Starting Grants and MSCA Postdocs is expected — the
corpus is currently CORDIS-only and those calls are the highest-volume
socio-legal entry points in the Horizon programme. Once UKRI, NSF,
British Academy, and Leverhulme begin populating the corpus the funder
mix will broaden materially.

## Records resolved from `needs_review`

Six records were committed at relevance 0.50 during the 2026-04-21 run
with `needs_review:true`, pending Sunday review. All six were adjudicated
this week.

### Kept (3)

| award_id | New score | Tags after | Note |
|---|---|---|---|
| cordis:101039648 | 0.78 | cluster_b_climate_land, cluster_d_extractives, cluster_c_legal_geography | Upgraded. The case-study set explicitly includes "large-scale land transfers" and "pollution caused by extractives industries"; the methodology combines comparative doctrinal and inductive socio-legal research. Material fit, not a topical near-miss. |
| cordis:101069653 | 0.55 | cluster_b_just_transition | Confirmed at threshold. Just-transition equity appraisal addresses rural populations explicitly; not a property/tenure project. |
| cordis:101265415 | 0.55 | cluster_b_just_transition | Confirmed at threshold. Environmental justice + EU green transition in the Western Balkans periphery. Geography is non-priority but the analytic framing (core/periphery, environmental justice, ethnographic fieldwork) is a useful comparator for Global South work. |

### Removed (3)

| award_id | Reason |
|---|---|
| cordis:101069529 | "SSH CENTRE" is a coordination network for SSH research applied to climate/energy/mobility. No land, tenure, property or rural-governance component anywhere in the abstract. False positive caused by a keyword-only match on "climate transition". |
| cordis:101149684 | REMFORCE studies enforcement of international environmental law by radical non-state actors through a legal-pluralism lens. Cluster C requires legal pluralism *with* a land/rural intersection (see profile), which is absent. False positive caused by the term "legal pluralism" alone. |
| cordis:101222882 | GovLoss-EU theorises a "law of loss" for workers, businesses, and consumers displaced by economic transformation. Agriculture appears as one of three production-sector cases, not as a land or tenure question. False positive caused by the term "agriculture" alone. |

## Tag backfills (data-quality cleanup)

Two records had been kept at high relevance but landed with empty
`thematic_tags`, which would have hidden them from any by-cluster
consumer. Patched in this consolidation:

| award_id | Tags assigned | Rationale |
|---|---|---|
| cordis:101281742 (PluriCarb — Cross-Border CCS Regulation) | cluster_b_climate_land, cluster_c_legal_geography | Legal pluralism + transboundary CCS regulation is climate-land governance with an explicit legal-pluralism frame. |
| cordis:101161789 (MARCEN — Sámi indigeneity, transitional justice) | cluster_c_legal_consciousness | Legal mobilisation by Sámi indigenous groups; the abstract foregrounds rights development and governance of indigeneity rather than an explicit land-tenure question. Conservative tagging only. |

## Patterns detected

- **Land-property literature is in a property-as-justice phase.** The 1.0
  records cluster around philosophical and historical reframings of
  property (Beyond Property in the Iberian World; Farming as Equals;
  Land, Property and Spatial Justice; Ocean Commons; Landing Just
  Transitions). This is exactly the niche of the researcher profile and
  is the most reusable cluster for the downstream proposal-drafting
  agent.
- **Climate-land is the largest cluster (13 of 29).** Several of these
  are land-management modelling or infrastructure projects rather than
  socio-legal work. They are useful as comparators but not as
  collaboration leads. A finer split inside cluster_b_climate_land
  (modelling vs governance vs movements) would help the downstream
  agent.
- **Cluster C is thin (5 records across three sub-clusters).** This
  reflects the source mix more than the field — most legal-consciousness
  and property-theory work is funded by UKRI ESRC/AHRC and US NSF SBE,
  neither of which has been harvested yet.
- **Latin America is well represented in substance (7 records) but
  coordinator nationality is European in every case.** The CORDIS
  pipeline picks up European-coordinated projects studying Latin
  American sites — Iberian-world property history, Andean rural
  landscapes, Brazilian food systems, Colombian extractive frontiers.
  This is good for the proposal-drafting agent (named PIs at named EU
  institutions doing Latin American fieldwork are concrete
  collaboration targets) but it means the corpus is not yet capturing
  in-country PIs at ANID, CAPES, or CNPq.

## Filter-quality observations

The three confirmed false positives share a single failure pattern:
**single-keyword matches that ignore the surrounding analytic frame.**
Specifically:

- "climate transition" or "green transition" alone is not enough — the
  abstract must also name land, tenure, property, rural populations, or
  environmental-justice geography. The TANDEM and ENVIJUST-WB awards
  were kept at threshold because they do name rural or periphery
  geography; SSH CENTRE was removed because it does not.
- "legal pluralism" alone is not enough — Cluster C explicitly requires
  legal pluralism *with* a land or rural intersection. REMFORCE was
  removed for failing this conjunction test.
- "agriculture" appearing only as a sectoral case is not enough — the
  award must treat agriculture as a land or tenure question, not as
  an economic-displacement case. GovLoss-EU was removed on this basis.

### Suggested classifier adjustments for future runs

1. For Cluster B (`climate-land`, `just transition`): require a co-token
   from {land, tenure, property, rural, peasant, indigenous, agrarian,
   territorial, displacement, dispossession, sovereignty}. A naked
   "green transition" or "climate transition" should not be enough to
   pass the threshold.
2. For Cluster C: require a co-token from {land, tenure, property,
   rural, agrarian, territorial, indigenous}. Reject "legal pluralism"
   or "legal consciousness" or "socio-legal" matches that occur without
   such a co-token.
3. For Cluster D (rural development, extractives): require a co-token
   from {land, tenure, property, community rights, dispossession,
   territory, indigenous}. This is already implicit in the profile but
   was not enforced strictly enough on 2026-04-21.
4. Tag assignment should be a separate step from threshold scoring. The
   2026-04-21 run shipped two records at relevance 1.0 with empty
   `thematic_tags` — the by-cluster shards would have under-represented
   them. The harvester should re-emit tags whenever it raises a record
   above 0.7.

## Operational notes

- Weekday runs from 2026-04-22 through 2026-06-13 did not execute. Once
  the daily routine resumes, Monday (UKRI) and Wednesday (NSF) will
  produce the largest deltas because both have well-behaved APIs and
  the corpus currently has zero coverage of either.
- The British Academy / Leverhulme / Nuffield / Ford / OSF / IDRC /
  ANID / CAPES sources are all still empty. Scraping-quality risks
  there have not been observed yet.

## Next week (2026-W25)

Monday 2026-06-15 should re-open the routine with UKRI Gateway to
Research. Because the corpus has no UKRI coverage, the Monday harvester
should use the initial-run window (last 730 days) for that source only,
not the 7-day steady-state window — otherwise the first daily run will
under-fill.
