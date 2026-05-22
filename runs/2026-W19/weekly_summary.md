# Weekly summary — 2026-W19 (Mon 2026-05-04 → Sun 2026-05-10)

Mode: Sunday consolidation. No new source ingestion this week.

## Daily runs this week

No daily ingestion runs took place between Mon 2026-05-04 and Sat 2026-05-09.
The corpus state entering W19 was the result of the single bootstrap run on
Tue 2026-04-21 (CORDIS, 32 records). Today's consolidation operates on that
state.

The next regular daily run on the schedule is Mon 2026-05-11 (UKRI Gateway to
Research). Source coverage for clusters A/C is therefore still single-funder
and should not be read as a representative cross-funder snapshot.

## Corpus state after consolidation

- Total awards: 32
- Sources represented: cordis (32)
- `needs_review:true` remaining: 0 (down from 6)
- Records resolved this week: 6 (see `updates/2026-05-10.jsonl`)
- Total committed funding (EUR): ~48.8M, mean per award ~1.52M

## Distribution by thematic cluster

| Cluster | Records | Notes |
|---|---:|---|
| cluster_a_property | 5 | Strong representation — driven by ERC StG/CoG with explicit property focus. |
| cluster_a_land_tenure | 4 | Concentrated in Latin America and West Africa. |
| cluster_a_land_governance | 2 | +1 vs. pre-consolidation (added Strategic Litigators ERC). |
| cluster_b_climate_land | 13 | Largest bucket; reflects how CORDIS-funded SSH groups frame climate work. |
| cluster_b_just_transition | 5 | +2 vs. pre-consolidation (TANDEM, GovLoss-EU, ENVIJUST-WB now properly tagged). |
| cluster_c_legal_geography | 3 | +2 vs. pre-consolidation (Strategic Litigators, REMFORCE). |
| cluster_c_legal_consciousness | 2 | +1 vs. pre-consolidation (REMFORCE). |
| cluster_c_property_theory | 2 | +1 vs. pre-consolidation (GovLoss-EU). |
| cluster_d_rural_development | 4 | Stable. |
| cluster_d_extractives | 5 | +1 vs. pre-consolidation (Strategic Litigators). |

Multi-tag share: 11/32 records carry ≥2 thematic tags; 4/32 carry ≥3. The
heaviest cross-cluster overlap is property × extractives (Latin America /
Iberian world / Sahel records) and climate × just-transition (Horizon
Cluster 5 records).

## Geographic coverage

- Latin America explicit: 7 records (Brazil, Andes, Iberian world, Chile-implicit, etc.)
- Global South explicit: 5 records (West African Sahel, MENA, peripheries, decarbonising-world ethnographies)
- European Union / Western Balkans / transnational scopes: 5 records
- UK domestic: 1 record
- Remainder: coordinator-country only ("coordinated in NL/IE/FI/DK/AT/...") —
  geographic_scope inherited from CORDIS coordinator field, which is a weak
  proxy for fieldwork geography. This should be improved when other sources
  (UKRI, NSF, IDRC) come online with cleaner PI-country / fieldwork-country
  signals.

## Top of corpus (relevance_score = 1.0)

1. *Land, Property and Spatial Justice in International Law* — UCD — ERC StG, EUR 1.50M
2. *Beyond Property: Law and Land in the Iberian World (1510–1850)* — Leibniz Hannover — ERC CoG, EUR 1.98M
3. *New Perspectives on Land Dispossession, Violent Conflict and Migration in the West African Sahel* — NMBU — ERC AdG
4. *Farming as Equals: A Philosophical Investigation of Land Grabbing through the lens of Distributive Justice* — Leiden — MSCA PF
5. *Transnational Carbon Governance: Legal Pluralism and Cross-Border CCS Regulation in the North Sea* — Copenhagen — MSCA PF
6. *The role of domestic markets and public policy for sustainable food systems: the case of Brazil* — UCLouvain — ERC StG
7. *Roads to Sustainability* — St Andrews — ERC StG (Latin America cases)
8. *Legal Governmentality — governing climate activism through criminal law and human rights in Europe* — Bern — ERC StG
9. *Amplifying ocean commons: pathways for scaling transformative governance* — Bonn — ERC StG

## Consolidation actions performed today

Six records were reviewed and resolved. Diff log: `updates/2026-05-10.jsonl`.

| award_id | Old score | New score | Net change |
|---|---:|---:|---|
| cordis:101039648 (Strategic Litigators ERC) | 0.50 | **0.85** | Promoted: explicit "large-scale land transfers" + extractives case studies were under-weighted in initial keyword pass. Tags expanded to A+B+C+D. |
| cordis:101149684 (REMFORCE / Illegal Lawfulness) | 0.50 | **0.65** | Promoted as Cluster C (legal pluralism, transnational normative orders); previously had empty `thematic_tags`. |
| cordis:101222882 (GovLoss-EU ERC) | 0.50 | **0.60** | Promoted as just-transition + property-theory adjacent (governance-of-loss as a body of law); previously had empty `thematic_tags`. |
| cordis:101265415 (ENVIJUST-WB) | 0.50 | **0.65** | Promoted as just-transition + climate×land (Western Balkans periphery case). |
| cordis:101069653 (TANDEM) | 0.50 | **0.45** | Demoted: confirmed tangential — energy/mobility transition policy without substantive land/property dimension. Kept as just-transition reference. |
| cordis:101069529 (SSH CENTRE) | 0.50 | **0.35** | Demoted below threshold: SSH coordination/communication network, not substantive research. Tags cleared. Retained for transparency. |

Net effect on corpus quality: 4 promotions, 2 demotions, 0 outright removals
(consistent with append-only policy on canonical records).

## Filtering quality observations

**False-positive pattern 1 — research-coordination networks.**
SSH CENTRE (cordis:101069529) matched on a "climate × SSH" keyword
co-occurrence but the project is a stakeholder-network coordination CSA, not
substantive sociolegal research on land or property. The Tuesday CORDIS
harvester should down-weight calls of type `HORIZON-CL5-...-D2-...` and
project topics tagged "Coordination and Support Action" (CSA), or check for
explicit research keywords beyond "climate" + "SSH". Recommend: add a
deny-list rule for project type CSA when keyword overlap relies only on
methodology vocabulary ("transdisciplinary", "stakeholder", "engagement").

**False-positive pattern 2 — energy/mobility just-transition without land.**
TANDEM (cordis:101069653) matched on "just transition" but the case studies
are about energy and mobility policy in five EU countries, with rural
populations as one of several affected groups rather than as the subject.
Tagging cluster_b_just_transition is technically correct, but the relevance
band 0.40–0.50 is the right home: the propuesta agent should treat such
records as background context, not target call analogues. No change to
keyword pipeline; the score is doing its job.

**False-negative risk to monitor — Cluster A under-tagging.**
The Strategic Litigators ERC (cordis:101039648) was almost dismissed because
the abstract's first paragraph is about "litigators" and "global governance"
with no land vocabulary. The land-tenure relevance only appears mid-abstract
("large-scale land transfers"). Recommend the Tuesday CORDIS harvester
keyword-scan the entire abstract, not just the title + first 500 chars, when
the project is on a high-prior funder/scheme (ERC StG/CoG/AdG). At present
this risks being silently undercounted across funders.

**Coverage gaps for next week.**
- No UKRI, NSF, BA/Leverhulme, Nuffield/Ford/OSF, or LATAM-funder records
  yet. Tagging-pattern observations above are all conditional on CORDIS only.
- No PI personal name was captured in the bootstrap CORDIS run (all `pi.name`
  values are empty strings or null). The CORDIS harvester for next Tuesday
  should attempt an additional fetch on `/projects/{rcn}/` to pick up the
  beneficiary contact / coordinator scientific lead, since downstream
  proposal-writing benefits from PI name resolution.
- `geographic_scope` is dominated by coordinator-country tokens
  ("coordinated in NL", etc.). This is a weak proxy for the geography of the
  research itself. Other-source harvesters should populate this from the
  abstract / fieldwork description directly when present.

## Next week (W20) plan

- Mon 2026-05-11: UKRI GtR — first ingestion. Initial run uses 730-day
  window; expect higher volume than steady state.
- Tue 2026-05-12: CORDIS — first 7-day delta run (post-bootstrap).
- Wed 2026-05-13: NSF — 24-month bootstrap.
- Thu/Fri/Sat: BA + Leverhulme; Nuffield + Ford + OSF; IDRC + ANID + CAPES/CNPq.
- Sun 2026-05-17: next consolidation. By then expect first multi-source
  view; revisit tagging conventions and `geographic_scope` normalisation
  rules with cross-source evidence.
