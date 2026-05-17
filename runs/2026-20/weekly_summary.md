# Weekly Consolidation — ISO week 2026-20 (run 2026-05-17, Sunday)

## Scope of this consolidation

Sunday is consolidation mode: no new sources were crawled. Work performed:
(i) resolved all `needs_review:true` records, (ii) recalculated their
`relevance_score`, (iii) regenerated `normalized/by_cluster/*.jsonl` for
schema coherence, (iv) logged every change to `updates/2026-05-17.jsonl`.

The corpus currently contains a single discovery run (CORDIS, Tuesday
2026-04-21, 32 records). UKRI/NSF/British Academy/Leverhulme/LatAm sources
have not yet contributed — distribution analysis below is therefore
CORDIS-skewed and should be re-read once other days have run.

## Corpus state after consolidation

- Total records in `corpus.jsonl`: **32** (no deletions; append-only file).
- `needs_review:true` remaining: **0** (6 resolved this run).
- Records above commit threshold (`relevance_score >= 0.5`): **28**.
- Records retained but below threshold (resolved rejects): **4**.

### Score distribution (all 32)

| Band | Count |
|------|-------|
| 0.90 – 1.00 | 11 |
| 0.70 – 0.89 | 6 |
| 0.50 – 0.69 | 11 |
| < 0.50 (retained, below threshold) | 4 |

### Thematic cluster distribution (records with score >= 0.5, multi-tag)

| Cluster | Count |
|---------|-------|
| cluster_b_climate_land | 12 |
| cluster_d_rural_development | 5 |
| cluster_d_extractives | 5 |
| cluster_a_property | 5 |
| cluster_a_land_tenure | 4 |
| cluster_c_property_theory | 3 |
| cluster_b_just_transition | 2 |
| cluster_c_legal_geography | 1 |
| cluster_c_legal_consciousness | 1 |
| cluster_a_land_governance | 1 |

### Geographic distribution (score >= 0.5)

Latin America 7 · Global South 5 · remainder tagged only by coordinator
country (NL 3, IE 2, DK 2, UK/SE/PL/IT/ID/FI/DE/CH 1 each).

## Records resolved from needs_review this week

| award_id | Title (short) | Old → New score | Outcome |
|----------|---------------|-----------------|---------|
| cordis:101039648 | Agency of Transnational Strategic Litigators | 0.5 → **0.75** | Kept — strong fit |
| cordis:101222882 | The Governance of Loss in the EU | 0.5 → **0.55** | Kept — partial fit |
| cordis:101149684 | REMFORCE (radical env. movements / legal pluralism) | 0.5 → **0.40** | Reject — no land/tenure hook |
| cordis:101265415 | ENVIJUST-WB (green transition, Western Balkans) | 0.5 → **0.40** | Reject — no property; off-geography |
| cordis:101069653 | TANDEM (energy/mobility transition equity) | 0.5 → **0.35** | Reject — rural is incidental |
| cordis:101069529 | SSH CENTRE (SSH coordination network) | 0.5 → **0.20** | Reject — keyword false positive |

Rejected records remain in `corpus.jsonl` with `needs_review:false` and a
sub-threshold score for audit; they are excluded from `by_cluster/` and
should be filtered by the downstream proposal agent via `relevance_score`.

## Top 5 awards in the corpus

1. **Land, Property and Spatial Justice in International Law** (cordis:853514,
   UCD, EUR 1.5M, ERC StG, score 1.0) — squarely on property + spatial
   justice; core profile fit.
2. **Beyond Property: Law and Land in the Iberian World 1510–1850**
   (cordis:101000991, Leibniz Hannover, EUR 1.98M, ERC CoG, score 1.0) —
   historical property/land law with Latin America scope.
3. **Land Dispossession, Violent Conflict and Migration in the West African
   Sahel** (cordis:101054410, NMBU, EUR 2.1M, ERC AdG, score 1.0) —
   dispossession + tenure + climate-migration, Global South.
4. **Farming as Equals: Land Grabbing through Distributive Justice**
   (cordis:101205160, Leiden, EUR 233k, MSCA PF, score 1.0) — land grabbing
   normative theory; Cluster A + property theory.
5. **Domestic markets & public policy for sustainable food systems: Brazil**
   (cordis:101162844, UCLouvain, EUR 1.5M, ERC StG, score 1.0) — agrarian
   change + policy, Brazil; Cluster A/D with LatAm geography.

## Filter-quality observations & suggested adjustments

1. **False-positive pattern — EU SSH coordination/network grants.** Projects
   like SSH CENTRE match on `climate`/`Southern Europe` but are research-
   infrastructure brokerage with zero tenure/property substance. Suggest a
   negative heuristic: title/abstract containing "network of excellence",
   "knowledge brokerage", "go-to gateway", "Work Packages" + absence of any
   Cluster A term → cap score at 0.25 automatically.

2. **False-positive pattern — just-transition energy/mobility grants.**
   TANDEM/ENVIJUST-style projects use `just transition` + `rural` as
   incidental descriptors. Cluster B `just_transition` should require the
   rural/property term to be *substantive* (land use, siting, tenure,
   dispossession), not merely a population adjective. Recommend tightening
   the Cluster B match rule accordingly.

3. **`legal pluralism` without land is over-credited.** REMFORCE scored 0.5
   purely on a Cluster C keyword. Cluster C terms (`legal pluralism`,
   `legal geography`) should only fire when co-occurring with a
   land/property/rural token, exactly as the profile specifies.

4. **Data-quality gap — `pi.name` is null for all 32 records.** The
   Tuesday CORDIS extractor populated `pi.institution` but not `pi.name`.
   The downstream proposal agent needs PI names; flag for the Tuesday
   routine to enrich via the CORDIS project organisations/contacts data.

5. **`geographic_scope` conflates coordinator country with study geography.**
   Many records read `["coordinated in NL"]` etc., which is the consortium
   coordinator location, not where the research is *about*. Recommend the
   extractors infer substantive geography from the abstract (as already done
   for the "Latin America"/"Global South" records) and reserve coordinator
   country for a separate field if needed.

6. **Corpus is mono-source.** 100% CORDIS. Thematic and geographic balance
   cannot be judged until Monday (UKRI), Wednesday (NSF) and the LatAm /
   foundation days have contributed. Re-run this analysis next Sunday once
   coverage broadens.
