# Weekly summary — ISO week 2026-26 (2026-06-28)

Sunday consolidation pass. No new sources were crawled this week; the only
production day in the window was 2026-04-21 (the CORDIS bootstrap that
populated the corpus). This run resolves the six `needs_review` records
left behind by that bootstrap.

## Corpus size

- Before consolidation: 32
- After consolidation: 27
- Net change: -5

## Needs-review resolutions

Promoted (1):
- `cordis:101039648` — The Agency of Transnational Strategic Litigators in Global Governance: score 0.50 -> 0.70; tags +['cluster_a_land_governance', 'cluster_c_legal_consciousness']

Dropped (5):
- `cordis:101069529` — Social Sciences and Humanities for Climate, Energy aNd Transport Research Excellence: SSH CENTRE — broad SSH consortium on EU climate/energy/mobility transitions with no land, property, or tenure dimension. Just-transition vocabulary alone is insufficient under the post-initial-run criteria.
- `cordis:101069653` — Transdisciplinary ANd Deliberative equity appraisal of transition policies in Energy and Mobility: TANDEM — deliberative-method study of just-transition policies in energy and mobility. 'Urban and rural populations' mentioned descriptively but no land/tenure substance; falls within the false-positive pattern flagged in the April 21 run.
- `cordis:101149684` — In a Space of ‘Illegal Lawfulness': The Normative Order of Radical Environmental Movements and the Enforcement of International Environmental Law”: REMFORCE — legal pluralism applied to radical environmental enforcement (whaling, nuclear testing, ecosystem conservation). Genuine Cluster C framework but environmental-governance focus, not land/property; the cluster definition conditions plural legalities to land/rural.
- `cordis:101222882` — The Governance of Loss in the European Union: GovLoss-EU — governance of economic loss from market displacement during green/digital transitions. Workers, businesses and consumers as 'losers'; no land or property regulatory dimension.
- `cordis:101265415` — Green Transition and Environmental Justice in the European Periphery: Asymmetries and Contestation in the Western Balkans: ENVIJUST-WB — green-transition environmental justice in the Western Balkans, framed via core–periphery political economy. No explicit land/tenure framework; broad just-transition + environmental-justice false positive.

## Cluster distribution (post-consolidation)

- `cluster_b_climate_land`: 12
- `cluster_a_property`: 5
- `cluster_d_extractives`: 5
- `cluster_a_land_tenure`: 4
- `cluster_d_rural_development`: 4
- `cluster_a_land_governance`: 2
- `cluster_b_just_transition`: 2
- `cluster_c_legal_consciousness`: 2
- `cluster_c_legal_geography`: 1
- `cluster_c_property_theory`: 1

Records with no thematic tag: 2

## Relevance-score distribution

- >= 0.90: 11
- 0.70-0.89: 6
- 0.50-0.69: 10
- < 0.50: 0

## Per-source distribution

- cordis: 27

## Top geographic scopes

- Latin America: 7
- Global South: 5
- coordinated in NL: 2
- coordinated in DK: 2
- coordinated in IE: 2
- coordinated in DE: 1
- coordinated in CH: 1
- coordinated in IT: 1
- coordinated in PL: 1
- coordinated in SE: 1

## Observations on filtering quality

The borderline band (originally 0.50) was dominated by two recurring
false-positive patterns:

1. **Broad just-transition / SSH-consortium framing without a land
   hook.** SSH CENTRE, TANDEM, GovLoss-EU and ENVIJUST-WB all matched on
   the "just transition" + "socio-legal" vocabulary that overlaps with
   Cluster B (climate × land), but their substantive object is energy,
   mobility, market displacement, or environmental justice in general —
   not tenure, property or rural land. The cluster definition
   explicitly conditions Cluster B on a `+ land/property/rural` qualifier;
   future scoring on CORDIS should require at least one Cluster A
   keyword or a clearly rural/territorial unit of analysis in the
   abstract before treating a just-transition project as a hit.

2. **Legal pluralism applied to non-land environmental enforcement.**
   REMFORCE is a strong Cluster C piece (legal pluralism, normative
   orders, non-state actors), but the empirical material is whaling,
   nuclear testing and ecosystem conservation, not land. Cluster C's
   definition narrows plural legalities to land / rural contexts for
   the same reason: without that anchor the cluster catches too much of
   the international-environmental-governance literature.

The one promotion (Strategic Litigators) is the inverse pattern: the
title reads as a generic transnational-litigation study, but the
abstract names "large-scale land transfers" as a stand-alone case
study, which makes it a Cluster A hit hiding behind a Cluster C title.
Going forward, scoring should also weigh case-study lists in
abstracts, not only top-level framings.

## Suggested adjustments to the relevance criteria

- Tighten Cluster B keyword combinations so that "just transition" and
  "environmental justice" alone do not enter the >=0.5 band: require a
  co-occurring Cluster A keyword (land, property, tenure, rural,
  agrarian, commons, indigenous) within the same abstract.
- For Cluster C matches that lack any Cluster A keyword, cap the score
  at 0.45 and route to `needs_review` rather than committing directly.
- For projects whose title looks irrelevant but whose abstract names an
  explicit land/property case study, ensure the per-case-study weight
  is non-zero — the Strategic Litigators record would have been auto-
  scored higher with this rule.
- Geographic scopes in the current corpus skew heavily European
  (coordinated-in countries). When Thursday/Friday/Saturday sources
  come online, watch whether Latin America and the UK fill out as
  expected; if not, the cluster keywords may need region-specific
  synonyms (e.g. "predios", "comunidades campesinas", "quilombola",
  "terras tradicionalmente ocupadas").

## Links

- Run record: `runs/2026-06-28/run.json`
- Audit trail: `updates/2026-06-28.jsonl`
