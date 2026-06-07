# Weekly Summary — 2026-W23 (week ending Sun 2026-06-07)

## State of the corpus

| metric | value |
| --- | --- |
| total awards (post-consolidation) | 29 |
| runs completed (lifetime) | 2 |
| sources represented | 1 of 11 (CORDIS only) |
| needs_review remaining | 0 |
| earliest record | 2019 (cordis:853514) |
| latest start date | 2026-05-01 |

The corpus is still seeded almost entirely by the 2026-04-21 CORDIS harvest. No other day's source has yet been touched, so UKRI GtR (Mon), NSF (Wed), British Academy + Leverhulme (Thu), Nuffield + Ford + OSF (Fri) and the Latin-American sources (Sat) remain at zero. This is the second completed run in the lifetime of the corpus.

## Activity this week

- **Mon–Sat:** no daily runs reached the repo. Either no triggers fired or runs failed before commit; the manifest's `last_run` was still pointing at 2026-04-21 at the start of today's consolidation.
- **Sun (today):** consolidation only. 6 needs_review records resolved (3 kept, 3 dropped); 2 non-review records with empty thematic_tags patched. Net delta: −3 records, 0 new arrivals.

## Distribution by thematic cluster (post-consolidation)

| cluster | count | share of 29 |
| --- | --- | --- |
| cluster_b_climate_land | 14 | 48% |
| cluster_a_property | 5 | 17% |
| cluster_a_land_tenure | 5 | 17% |
| cluster_d_extractives | 5 | 17% |
| cluster_d_rural_development | 5 | 17% |
| cluster_c_legal_consciousness | 4 | 14% |
| cluster_b_just_transition | 3 | 10% |
| cluster_a_land_governance | 2 | 7% |
| cluster_c_legal_geography | 2 | 7% |
| cluster_c_property_theory | 1 | 3% |

(Records may carry multiple tags, so columns sum above 29.)

## Distribution by relevance score

| band | count |
| --- | --- |
| 1.0 (perfect fit) | 9 |
| 0.85–0.95 | 4 |
| 0.75–0.80 | 5 |
| 0.60–0.69 | 9 |
| 0.59 and below | 1 |
| < 0.5 (committable threshold) | 0 |

Median band sits at 0.75 after the consolidation lift. The cluster of nine 1.0 records constitutes the project's prime targets for the secondary proposal-writing agent.

## Geographic spread

- Latin America: 7 records (strongest single bucket — matches the researcher profile).
- Global South (multi-region): 5 records.
- EU-coordinated PIs (NL, IE, DK, DE, IT, NO, AT, FI, CH, PL, SE, ID): 17 records.
- UK domestic: 1 record.

The Latin-America bucket is healthy considering only CORDIS has been harvested. UK domestic and Global-South coverage will rise sharply once Monday's UKRI run and Thursday's BA/Leverhulme runs begin executing.

## Consolidation actions taken today

### Resolved → kept (3)

- **cordis:101039648** — *The Agency of Transnational Strategic Litigators in Global Governance* (ERC StG, Tilburg, €1.47M). Score 0.5 → **0.85**. Added tags `cluster_a_land_governance`, `cluster_c_legal_consciousness`. Abstract explicitly studies large-scale land transfers and extractives pollution as litigation case studies — clear Cluster A/C/D fit missed in the initial pass.
- **cordis:101149684** — *REMFORCE: Illegal Lawfulness and Radical Environmentalism* (MSCA PF, Tromsø, €211k). Score 0.5 → **0.6**. Added `cluster_b_climate_land`, `cluster_c_legal_consciousness`. Legal-pluralism framing applied to environmental enforcement; not land-tenure specific but a methodological match.
- **cordis:101222882** — *GovLoss-EU* (ERC StG, Amsterdam, €1.5M). Score 0.5 → **0.6**. Added `cluster_b_just_transition`, `cluster_d_rural_development`. Agriculture/fishing is one of three regime case-studies; partial just-transition + rural fit.

### Resolved → dropped (3)

- **cordis:101069529** — *SSH CENTRE*: SSH-for-climate brokerage. No land/tenure/property thread.
- **cordis:101069653** — *TANDEM*: deliberative methodology for energy/mobility transitions. "Rural populations" appears once but the substantive object is methodology, not land.
- **cordis:101265415** — *ENVIJUST-WB*: green-transition environmental justice in the Western Balkans. Core–periphery political economy without explicit land/property dimension.

### Recalibrated (2 — empty tags filled, score adjusted on one)

- **cordis:101161789** — *MARCEN: Rights Development, Transitional Justice and Indigeneity in the Nordics*. Score 0.65 → **0.75**. Tags filled with `cluster_a_land_tenure`, `cluster_c_legal_consciousness`. Indigenous-rights focus had been over-coded as Cluster C only.
- **cordis:101281742** — *Transnational Carbon Governance: Legal Pluralism and Cross-Border CCS Regulation in the North Sea*. Score retained at 1.0; tags filled with `cluster_b_climate_land`, `cluster_c_legal_geography`.

All updates are logged in `updates/2026-06-07.jsonl`.

## Patterns and filter-quality observations

- **False-positive vector identified: climate-justice methodology projects.** SSH CENTRE, TANDEM and ENVIJUST-WB all matched on "just transition / environmental justice / climate transition" vocabulary without any land/property dimension. The initial CORDIS scoring should down-weight Cluster B matches that lack a co-occurring Cluster A or Cluster D signal in the abstract.
- **Tag-coverage gap.** Five of 32 records (16%) had empty `thematic_tags` despite having a relevance score. This is a bug in the CORDIS harvester's tagging step — relevance was being scored and the record retained, but cluster assignment was being skipped. The fix lives upstream in the harvester; flagging here so Tuesday's next CORDIS run patches it before commit.
- **PI metadata is thin.** PI name is `null` on every record — only the host institution survives the harvester. Useful for the proposal-writing agent to know who's leading projects in this space; recommend extracting `coordinator` person fields from the CORDIS JSON next Tuesday.
- **MSCA + ERC schemes dominate.** 27 of 29 records are ERC StG/Co/Adv or MSCA PF. That's expected for CORDIS but it skews the corpus toward early-/mid-career-led project portfolios; the broader funder mix will rebalance once UKRI and the foundation sources come online.

## Top five awards in the corpus (relevance + fit to researcher profile)

1. **cordis:853514** — *Land, Property and Spatial Justice in International Law* (UCD, €1.5M). Title-perfect Cluster A + C; the closest single record to the researcher's frame.
2. **cordis:101205160** — *Farming as Equals: A Philosophical Investigation of Land Grabbing through the lens of Distributive Justice* (Leiden, €233k MSCA). Direct cluster_c_property_theory + land-grabbing focus.
3. **cordis:101000991** — *Beyond Property: Law and Land in the Iberian World (1510-1850)* (Leibniz Hannover, €1.98M). Historical Iberian / Latin American property law — exceptional alignment with the LatAm geographic priority.
4. **cordis:101054410** — *Land Dispossession, Violent Conflict and Migration in the West African Sahel* (NMBU, €2.1M). Dispossession + climate-driven migration in the Global South.
5. **cordis:101217893** — *Legal Governmentality: governing climate activism through criminal law and human rights in Europe* (Bern, €1.5M). Direct cluster_c_legal_consciousness with European-comparative frame.

## Recommendations for next week (W24)

1. **Verify daily triggers fire.** Mon–Sat had zero runs reach the repo this week. Either the schedule is misconfigured or runs are failing before commit; either way it's invisible from the artefacts. Worth checking the rutina panel before relying on the corpus to grow.
2. **Add a Cluster-B gating rule** in the CORDIS harvester: a Cluster B match alone shouldn't survive scoring unless the abstract also contains a Cluster A or D signal, or names land/property/rural/tenure explicitly. This would have rejected the three dropped records automatically.
3. **Capture PI person fields** when CORDIS is re-harvested; current records leave `pi.name` null.
4. **Begin Monday UKRI run** — UKRI GtR is the highest-density English-language source and should triple the relevance pipeline within the first run window.

---

Generated by the awards-discovery-daily routine (consolidation mode), 2026-06-07.
