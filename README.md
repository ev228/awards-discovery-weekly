# awards-discovery-weekly

Corpus of recently awarded research grants relevant to a critical socio-legal
research profile centred on property, land tenure/governance, legal geography,
legal consciousness, and the interface between property and climate change
(Latin America, UK, comparative Global South).

This corpus is produced by the `awards-discovery-daily` routine: a Claude Code
agent that runs once per day, visits the set of funding sources assigned to
that weekday, normalises the results to a shared schema, deduplicates against
the existing corpus, and commits additions plus diffs.

## Weekday schedule

| Day       | Sources                                                   |
|-----------|-----------------------------------------------------------|
| Monday    | UKRI Gateway to Research                                  |
| Tuesday   | CORDIS (Horizon Europe / H2020 / ERC / MSCA)              |
| Wednesday | NSF Award Search                                          |
| Thursday  | British Academy + Leverhulme Trust                        |
| Friday    | Nuffield Foundation + Ford Foundation + OSF               |
| Saturday  | IDRC + ANID (Chile) + CAPES/CNPq (Brazil)                 |
| Sunday    | Consolidation: resolve `needs_review`, weekly summary     |

## Layout

```
manifest.json                    corpus-level metadata
normalized/
  corpus.jsonl                   append-only canonical record per award
  by_cluster/<cluster>.jsonl     sharded by thematic_tag for faster retrieval
runs/<YYYY-MM-DD>/run.json       per-run stats, errors, sources processed
runs/<YYYY-WW>/weekly_summary.md consolidation output (Sundays)
updates/<YYYY-MM-DD>.jsonl       field-level diffs when a known award changes
```

## Record schema

Each line in `normalized/corpus.jsonl` is a JSON object with the fields defined
by the routine: `award_id`, `source`, `funder`, `scheme`,
`panel_or_discipline`, `title`, `abstract`, `abstract_language`, `pi`,
`co_investigators`, `partner_organisations`, `start_date`, `end_date`,
`amount`, `keywords_declared`, `thematic_tags`, `geographic_scope`,
`relevance_score`, `relevance_justification`, `needs_review`, `url`,
`retrieved_at`, `corpus_version`. Unknown values are `null` (never omitted).

### Normalization conventions (canonical)

- `pi.country` and `co_investigators[].country` — **ISO 3166-1 alpha-2**
  (e.g. `GB`, `BR`, `CO`, `ZA`). UK subnational regions (`Scotland`, `London`,
  `South East`, ...) collapse to `GB`. Region labels (`Latin America`,
  `Africa`, `Global South`, `Worldwide`) are not valid here — set to `null`
  and reflect that information in `geographic_scope` instead.
- `geographic_scope` — array of canonical English country names plus
  regional aggregates. Allowed aggregates: `Latin America`, `South America`,
  `Caribbean`, `Africa`, `Sub-Saharan Africa`, `Asia`, `South Asia`,
  `Amazon`, `Andes`, `Global South`, `Worldwide`, `Arctic`. UK subnationals
  (`Scotland`, `England`, `Wales`, `Northern Ireland`) are allowed but the
  array must also contain `United Kingdom`.
- `thematic_tags` — exactly the cluster identifiers listed below. Do not
  invent new clusters; map borderline cases to the closest existing tag and
  set `needs_review: true` if uncertain.

### Thematic clusters (closed set)

`cluster_a_property`, `cluster_a_land_tenure`, `cluster_a_land_governance`,
`cluster_b_climate_land`, `cluster_b_just_transition`,
`cluster_c_legal_geography`, `cluster_c_legal_consciousness`,
`cluster_c_property_theory`, `cluster_d_rural_development`,
`cluster_d_extractives`.

## Relevance filter (summary)

Cluster A — property / land tenure / land governance.
Cluster B — climate × land / just transition × rural.
Cluster C — legal geography, legal consciousness, property theory.
Cluster D — rural development / extractives (only with explicit legal-territorial framing).

Pure intellectual property, real-estate finance, urban housing markets without
a tenure dimension, soil science without a social dimension, and technical GIS
are out of scope.

## Downstream use

The corpus feeds a proposal-drafting agent. Schema consistency and precision of
thematic filtering matter more than raw volume.
