# Reporte estratégico de inteligencia para propuestas de investigación
**Semana ISO 2026-26 · Corte 2026-06-28 · Corpus consolidado de 1,395 adjudicaciones únicas (1,235 con relevance_score ≥ 0.5)**

> **Erratum y nota metodológica.** Una versión previa de este reporte declaró erróneamente que el corpus contenía solo 27 registros CORDIS y que las fuentes UKRI / British Academy / Leverhulme / NSF / Nuffield / Ford / OSF / IDRC / agencias latinoamericanas "no habían sido recorridas". Esto era falso: la rutina diaria sí recorrió todas esas fuentes y empujó sus resultados al repositorio. El error fue de la sesión Claude que escribió el reporte: trabajó sobre un snapshot desactualizado de la rama local en lugar de jalar `origin/main`, y nunca inspeccionó las 70+ ramas `claude/eager-darwin-*` donde residían las corridas diarias adicionales. Tras unificar el estado real de `origin/main` (634 registros) con los registros únicos de cada rama (761 adicionales), el corpus consolidado contiene **1,395 adjudicaciones únicas** cubriendo 10 fuentes (UKRI Gateway to Research, CORDIS, OSF, Ford Foundation, IDRC, British Academy, NSF, Nuffield, Leverhulme y FAPESP). Este reporte rehecho refleja esa realidad.

Este documento sirve como dossier estratégico para diseñar y posicionar propuestas de investigación dirigidas a distintas fuentes, alrededor del perfil del investigador: estudios sociolegales críticos sobre propiedad, tenencia, gobernanza territorial y la intersección entre propiedad y cambio climático, con foco en América Latina, análisis comparado Reino Unido / Global Sur y land law en clave teórica.

---

## 1. Resumen ejecutivo

- **Volumen y composición**: 1,395 adjudicaciones únicas; 1,235 con score ≥ 0.5; 823 con score ≥ 0.7; 126 con score ≥ 0.90 (encaje perfecto). 295 registros marcados como `needs_review` esperan revisión humana.
- **Fuentes representadas y participación de cada una en el corpus relevante (≥0.5)**:

| Fuente | n ≥0.5 | n ≥0.7 | % del corpus |
|---|---:|---:|---:|
| UKRI Gateway to Research | 719 | 507 | 58% |
| Ford Foundation | 103 | 48 | 8% |
| OSF (Open Society Foundations) | 107 | 79 | 9% |
| CORDIS (ERC / MSCA / Horizon) | 105 | 46 | 8% |
| IDRC | 101 | 83 | 8% |
| British Academy | 58 | 37 | 5% |
| NSF | 29 | 14 | 2% |
| Leverhulme | 6 | 5 | <1% |
| Nuffield Foundation | 6 | 3 | <1% |
| FAPESP | 1 | 1 | <1% |

- **Distribución temática** (registros con score ≥0.5):
  - clima × tierra/propiedad: 506
  - propiedad: 263
  - gobernanza territorial: 213
  - desarrollo rural: 186
  - tenencia: 183
  - just transition: 138
  - extractivismo: 125
  - property theory: 68
  - legal geography: 49
  - legal consciousness: 32
- **Geografía sustantiva**: Reino Unido como objeto aparece en 339 records (de ellos 312 UKRI); América Latina en 242 (Brasil 89, Colombia 42, Perú 37, Bolivia 33, Ecuador 21, México 17 + Latinoamérica genérica 96); África en 136 (Sudáfrica 39, Kenia 28, Uganda 16); Sur global 110; India 35; Indonesia 21; Estados Unidos 31.
- **Concentración institucional UK** (los hosts repetidos del corpus): Edinburgh (29), Sheffield (24), Exeter (24), Leeds (24), Newcastle (22), UCL (21), Cambridge (21), LSE (19), Cardiff (19), Sussex (18), East Anglia (18), Bristol (17), Manchester (16), Birmingham (15), Glasgow (14), King's (13), Queen Mary (10), Warwick (8), York (8), Goldsmiths (8), St Andrews (8), Nottingham (7), Aberdeen (7). Esto invalida una de las afirmaciones más débiles del reporte anterior: **no hay "hueco UK doméstico" — al contrario, UKRI es el ecosistema mejor cubierto del corpus**.
- **Rangos de montos por moneda**: GBP n=469, mediana £179K, máx £10.7M; EUR n=105, mediana €1.37M, máx €15.2M; USD n=232, mediana $200K, máx $21.3M; CAD n=26, mediana $880K, máx $2.4M.
- **Vehículos de financiación más representados** (los que conviene tener en el radar de planificación de propuestas): ESRC Research Grants (298), ESRC/AHRC Studentships (295), MSCA PF (24), ERC StG (15), Ford Natural Resources and Climate Justice (60+), British Academy Knowledge Frontiers (10), British Academy/Leverhulme Small Research Grants (10), IDRC Climate-Resilient Food Systems + Democratic and Inclusive Governance.

---

## 2. Panorama por fuente — qué financia cada una y cómo posicionarse

### 2.1 UKRI Gateway to Research — 719 records ≥0.5 (la fuente dominante)

**Composición por funder dentro de UKRI**: ESRC + ESRC Standard ~325 records, AHRC + AHRC Standard ~178, NERC + NERC Standard ~133, otros (ISCF, GCRF, MRC con cruces) ~80.

**Tipos de adjudicación más comunes**:
- **Research Grants** (298 totales en el corpus): el formato grande, típicamente £150K–£1M, 24–48 meses.
- **Studentships** (295 totales): doctorados financiados, sin monto monetario en muchos casos. Útiles para perfilar el "qué se está investigando" pero no replicables como vehículo individual para un PI.
- **Fellowships** (70 totales): ESRC New Investigator, ESRC Future Leaders, AHRC Leadership, Newton International (operado parcialmente vía UKRI), Knowledge Frontiers.
- **Research and Innovation / Collaborative R&D / ODA** (40+): incluye GCRF-derivados con foco Sur global.

**Patrones que aparecen reiteradamente entre los hits UK ≥0.90**:
- Estudios sociolegales sobre tenencia comunal en Escocia ("Reversing the Gaze: Knowledge Stories and the Struggles for Community Land Rights in Scotland", Royal Agricultural University, £222K).
- Diseño legislativo para gobernanza ecológica del suelo en UK ("Back to the land: legislative design for ecological land governance in the UK", University of Sussex — studentship).
- Disputas constitucionales sobre tierra en Brasil con marco *lawscapes* (AHRC studentship).
- Litigios estratégicos como herramienta de política regulatoria (varios studentships, incluyendo "Litigating Diets in LatAm and the Caribbean", ESRC).
- Estudios poscoloniales sobre territorialidad palestino-latinoamericana (Sussex Fellowship AHRC £197K).
- Quilombolas y defensa colectiva de mujeres (Studentship ESRC).
- Observatorio de pueblos indígenas para emergencias climáticas-sanitarias (University of Leeds, NERC £474K, Argentina/Bolivia/Perú/India).

**Implicaciones estratégicas**:
1. **UKRI es el vehículo natural para un perfil sociolegal UK doméstico o UK–LatAm comparado**. Para un investigador con sede UK o asociación con host UK, los instrumentos más alineados son:
   - **ESRC New Investigator Grant** (£100K–£300K, 24 meses): la entrada para PhD+2-7. Calls anuales.
   - **ESRC Research Grant** (£350K–£1M, 24–36 meses): para PI con track consolidado.
   - **ESRC Future Leaders Fellowship** (£1M+, 4–7 años): instrumento de máxima ambición.
   - **AHRC Standard Route Grants** (similares a ESRC pero con marco artístico-humanístico): muy receptivo a legal geography, constitutional studies, decolonial methodologies.
   - **NERC Standard Grants** + cruces con AHRC/ESRC vía iniciativas como "Highlight topics" — para propuestas climáticas con anclaje sociolegal real.
   - **GCRF/Newton-Latin America strands**: aunque GCRF perdió volumen tras 2021, esquemas sucesores siguen el patrón "UK PI + Global South CoI". Verificar disponibilidad activa antes de planificar.
2. **Hosts top por afinidad temática**:
   - Critical legal studies y property: **University of Sussex** (multiple Fellowships y studentships sobre territorialidad LatAm, Caribbean, descolonialidad), **University of East Anglia** (Mid-Career Fellowship "Everyday lawfare" sobre legalismo autoritario), **Goldsmiths**.
   - Political ecology y legal geography: **University of Manchester** (Global Development Institute), **University of Edinburgh**, **University of Sheffield** (Geography and Planning).
   - Climate adaptation + tenure: **University of Leeds** (Indigenous Peoples Observatory Network), **Queen Mary** (Climate Stress, Housing Precarity), **King's College London**.
   - Property theory + UK doméstico: **University of Oxford** (Land inequality politics), **LSE** (Department of Geography and Environment, ahora con Kasia Paprocki como Philip Leverhulme Prize 2025).

### 2.2 IDRC (International Development Research Centre, Canada) — 101 records ≥0.5

**El vehículo más alineado con el perfil del investigador** entre las fuentes recorridas. Programas de IDRC representados en el corpus:
- **Climate-Resilient Food Systems**.
- **Democratic and Inclusive Governance**.
- **Foundations for Innovation** (algunos cruces).
- **IDRC Funded Project** genérico (proyectos archivados sin programa visible al nivel de item — corresponde mayormente a histórico antes de 2018).

**Hits emblemáticos**:
- "Strategies for climate defenders and Indigenous peoples' rights in the Amazon" (Derecho, Ambiente y Recursos Naturales — Perú, CAD$1.05M; Brasil/Colombia/Perú) — score 1.0.
- "Towards just and sustainable land allocation for Southeast Asia's farmers displaced by climate change" (Chiang Mai University, CAD$700K) — score 1.0.
- "Land Seizures in Northern Colombia and their effect on the Peasant Movement" (score 0.95).
- "Access to Justice for Indigenous and Peasant Women in Colombia and Guatemala" (score 0.95).
- "Impacts of the development of the lithium industry in Indigenous territories of Argentina, Chile, Bolivia" (Observatorio Ciudadano — Chile, CAD$950K) — score 0.90.
- "Adaptation to Climate Change and Equity in Rural Colombia: the Role of Water Governance" (score 0.85).
- "RIMISP: Core Support for Rural Development Research Phase 2" (Bolivia, Ecuador, Latinoamérica, Nicaragua).
- "Fair Access to and Benefit Sharing of Genetic Resources: National Policy Development (Chile)" (score 0.85).

**Implicaciones estratégicas**:
- IDRC financia **directamente a investigadores y organizaciones latinoamericanas**, sin necesidad de un host europeo o norteamericano. Esto lo hace particularmente útil para una propuesta dirigida desde una institución latinoamericana (FLACSO, Universidad Diego Portales, CEPAL, RIMISP, DAR, Universidad de los Andes, etc.).
- Llamados activos y recurrentes a vigilar: "Climate-Resilient Food Systems", "Democratic and Inclusive Governance", "Education and Science", convocatorias regionales LACRO.
- Modelo de proyecto: típicamente consorcios multipaís LatAm (3–4 países), con un coordinador técnico-académico y socios CSO/CBO. Plazos 30–48 meses. Montos CAD$500K–CAD$1.5M.
- Aliados regionales que aparecen como receptores: **DAR Perú**, **RIMISP**, **Observatorio Ciudadano (Chile)**, **CESEC (Brasil)**, **CIDHA (UFPA Brasil)**. Cualquiera de ellos puede ser host o coordinador en una propuesta IDRC.

### 2.3 Ford Foundation — 103 records ≥0.5

**Portafolio principal**: "Natural Resources and Climate Justice" (60+ grants identificados) — esta es la línea programática que financia trabajo territorial con comunidades indígenas y campesinas en LatAm, África y Asia. Otros portafolios con cruces: "Civic Engagement and Government" (7+) y "Global Governance".

**Patrón de receptores** — Ford NO suele financiar académicos individuales sino **organizaciones territoriales y articuladoras**:
- **APOINME** (Articulação dos Povos Indígenas do Nordeste, Minas Gerais e Espírito Santo, Brasil) — múltiples grants $200K–$470K para titulación indígena, transición energética justa, articulación nacional.
- **COPINH** (Honduras) — autonomía y defensa territorial Lenca, $300K.
- **APIB** (Articulação dos Povos Indígenas do Brasil) — via APOINME.
- **Popular Indigenous Regional Council of Xpujil (México)** — formación de liderazgo $110K.
- **CIDHA / Federal University of Pará** — participación quilombola e indígena en mitigación de GEI $50K.
- **ANMIGA** (Guardiãs da Ancestralidade, Brasil) — mujeres indígenas $100K.
- **CESeC Brasil** — narrativas sobre impacto $100K.
- **NRGI** (Natural Resource Governance Institute) — soporte general $500K.
- **International Land Coalition** — $350K.
- **SEPIA** (Seminario Permanente de Investigación Agraria, Perú) — $120K.
- **Sam Moyo African Institute for Agrarian Studies** — $75K.

**Implicaciones estratégicas**:
- Ford **no es vehículo de propuesta académica directa**. Sí es un mapa preciso de **organizaciones latinoamericanas operativas** con las que un proyecto académico puede aliarse para co-producción, secondment de MSCA/Marie Curie, o colaboración en GCRF/IDRC.
- Para una propuesta que requiera "partner organization based in LatAm", APOINME, COPINH, NRGI, ILC, RIMISP y SEPIA son nombres consolidados y respetados por evaluadores.

### 2.4 CORDIS — 105 records ≥0.5 (ya cubierto en detalle en el reporte anterior, pero ahora con corpus completo)

**Composición**: 27 ERC (10 StG, 4 CoG, 2 AdG, más adicionales identificados en otras corridas), 16 MSCA Postdoctoral Fellowships activos, 22 European Commission Horizon Europe / Horizon 2020, 11 MSCA específicamente, esquemas adicionales.

Los proyectos prototípicos analizados en el reporte previo (IberLAND, LANDRESPONSE, JUSTLANDING, Strategic Litigators, etc.) siguen siendo válidos. **Lo que el corpus completo añade**:

- **MSCA H2020-MSCA-IF-2017** "Why farm and field size matters: Exploring their role for food security and sustainable agriculture in South America" (Helmholtz UFZ, €225K) — referente metodológico para perfil cuantitativo + foco LatAm.
- **MSCA Postdoctoral Fellowship** "VITAE — Vital Interpretations of Trans-ecologies Animacy and Epistemologies" (Univerzita Karlova, €233K, 2026–2029) — investiga cómo definiciones occidentales vs indígenas de "vida" reconfiguran gobernanza ambiental europea. Caso de estudio: comunidades Embera, Misak y Kogi en Colombia. **Referente cercanísimo al perfil del investigador**.
- Numerosos esquemas ERC StG y CoG no cubiertos en el reporte previo emergen al inspeccionar el corpus completo.

### 2.5 OSF (Open Society Foundations) — 107 records ≥0.5

**Patrón**: la base de datos OSF agrupa grants a organizaciones por temas. La mayoría de los hits son adjudicaciones a CSOs/CBOs/NGOs por montos pequeños y medianos ($10K–$250K), sin convocatoria competitiva explícita visible.

**Receptores representativos en el corpus**:
- **The Global Initiative for Economic, Social and Cultural Rights** ($20K).
- **Pastoral Women Council** (Tanzania) — $74K.
- **Institute for Law and Environmental Governance (ILEG)** (Kenia) — $220K.
- **Sam Moyo African Institute for Agrarian Studies** (Zimbabwe) — $75K.
- **CESeC Brasil** (narrativas sobre impacto policial-territorial) — $100K.
- **South Central Peoples Development Association** (Guyana) — $200K — climate change y comunidades indígenas Wapichana.
- **Horizontal** (México) — $70K–$80K — periodismo de territorio.
- **1DigitTV Ltd** — $15K.

**Implicaciones estratégicas**:
- OSF NO es vehículo de propuesta académica directa. Sí es un excelente mapa de la **infraestructura cívico-comunitaria con la que aliar una propuesta académica de investigación-acción participativa** o de co-producción con comunidades. Para propuestas IDRC, AHRC, MSCA con secondment, OSF da los nombres de los socios operativos.

### 2.6 British Academy — 58 records ≥0.5, 37 con ≥0.7

**Esquemas representados en el corpus**:
- **Knowledge Frontiers: International Interdisciplinary Research Projects** (10 hits): el vehículo de mayor amplitud para perfil UK–Global South. £200K–£300K, 24 meses. Equipos bilaterales UK + Global South.
- **British Academy/Leverhulme Small Research Grants** (10 hits 2025): £5K–£10K, semilla y movilidad.
- **Mid-Career Fellowships** (varios): £150K, 10 meses sabbatical.
- **Newton International Fellowships** (4+ hits 2022): para investigadores postdoc no-UK que vienen a UK; £100K–£110K, 24 meses.
- **Wolfson Fellowships** y **Wolfson Foundation**: en cooperación con British Academy.
- **Global Convening Programmes**: para articular comunidades internacionales.
- **Urban Infrastructures of Well-Being**: programa temático ad hoc.

**Hits prototípicos**:
- "Digital Enclosures: Automating Property in Contemporary Urban India" (University of Nottingham, £130K, Wolfson Fellowship) — score 1.0.
- "Energising Landscapes: lands, livelihoods, and energy infrastructures in Ghana" (Newcastle, £300K, Knowledge Frontiers) — score 1.0.
- "'Green' interventions risk exacerbating existing inequalities, unless designed to ensure just transition" (£299K, Knowledge Frontiers, Scotland + LatAm) — score 1.0. Marco *green precarity*. **Es la propuesta más cercana a su perfil que aparece en todo el corpus.**
- "Climate Stress, Housing Precarity, and Health Inequities: Reterritorialisation Practices" (Queen Mary, £294K, Knowledge Frontiers) — score 1.0.
- "Just Transition and Diverse Temporo-Spatialities of Infrastructures in Indigenous Territories" (Global Convening) — score 0.90.
- "Tropical Peatland Climate Resilience" (Knowledge Frontiers 2021) — score 0.90.
- "Everyday lawfare: what can we learn about authoritarian legalism from below?" (East Anglia, £140K, Mid-Career 2026) — score 0.85.
- "River Restoration as Decolonial Transition" (Aberdeen, £9K, Small Research Grants 2025) — score 0.85.
- "Grassroots organizing for a just energy transition: windfarm development projects" (Manchester Met, £10K, Small Research Grants 2025).

**Implicaciones estratégicas**:
- **British Academy Knowledge Frontiers** es el instrumento de mayor "fit" con el perfil del investigador: bilateral UK + Global South, marco interdisciplinario, montos medianos suficientes para 2 años de trabajo de campo. Próxima call típicamente abre en octubre con cierre en enero.
- **Newton International Fellowships** son la entrada natural si el investigador necesita afiliación UK temporal con financiamiento competitivo.
- **Small Research Grants 2025-26** (co-financiado con Leverhulme) son ideales para semillas: £5K–£10K, propuestas breves, alta tasa de aprobación. Permite financiar una preparación de propuesta mayor.

### 2.7 NSF (National Science Foundation, US) — 29 records ≥0.5

**Programas relevantes en el corpus**:
- **Cultural Anthropology** (incluyendo EAGER y DDRI).
- **HEGS-DDRI** (Human-Environment and Geographical Sciences Doctoral Dissertation Research Improvement).
- **ASSP** (Arctic Social Science).
- **DYN COUPLED NATURAL-HUMAN (DISES)** — Cornell con $1.79M sobre paisaje y comunes polinizadores.
- **EPSCoR RII: Focused EPSCoR Col** (cifras de $2.5M+ para resiliencia indígena).
- **Climate Impact on Human Health (C2H2 EAGER)** — UAF $300K sobre Alaska Native communities y dieta tradicional.
- **Economics** (cruces con derechos de herencia femenina) — Duke + Delaware $390K combinados.
- **Standard Grants y Continuing Grants** estándar.

**Hits emblemáticos**:
- "EAGER: The Sociolegal Dynamics of Property in Post-Disaster Contexts" (UC Irvine, $28K, Cultural Anthropology) — score 0.95. **Perfilísimo para su agenda**.
- "DISES: Do landscapes shape the emergence of institutions governing the pollinator commons?" (Cornell, $1.79M) — score 0.90.
- "Marriage Market Effects of Strengthening Female Inheritance Rights" (Duke + Delaware) — score 0.80.
- "Doctoral Dissertation Research: Adaptation and environmental governance amid changing landscapes" (Kansas State, $25K, HEGS-DDRI) — score 0.80.
- "RCN: Co-creating Research for Just Arctic Future Infrastructure Transformations, Resilience and Equity" (GWU, $200K, ASSP) — score 0.80.
- "Earth Partnership Indigenous Arts and Sciences (IAS): Centering Indigenous Land-based Learning" (Wisconsin–Madison, $1.96M) — score 0.75.

**Implicaciones estratégicas**:
- NSF financia principalmente a investigadores afiliados a instituciones US. Para un investigador latinoamericano sin afiliación US, los caminos son colaboración secundaria o partnerships con PIs US (UC Irvine, Cornell, GWU, UAF).
- Para una propuesta sociolegal sobre propiedad y desastre/clima, "EAGER: Sociolegal Dynamics of Property in Post-Disaster Contexts" de UC Irvine es la referencia obligada y el equipo de UC Irvine (Cultural Anthropology) un interlocutor de alta afinidad.

### 2.8 Leverhulme Trust — 6 records ≥0.5

Aunque pocos en número, son **extraordinariamente alineados con el perfil**:

- **Philip Leverhulme Prize 2025 — Kasia Paprocki (LSE, £100K)**: "political ecology of climate adaptation, development and agrarian change". Investiga cómo las legacy del imperio configuran la acción climática hoy, con base en su trabajo sobre la economía política de la adaptación climática en Bangladesh. **Es la persona más relevante para coautoría o asesoramiento académico para una propuesta sobre Ángulo A del reporte previo**.
- **Philip Leverhulme Prize 2025 — Tom Cowan (Nottingham, £100K)**: "post-colonial urbanisation, digital urbanism, and political economy of land". Trabaja India ('agrarian city-making'). Modelo replicable a LatAm.
- **Leverhulme Early Career Fellowship — Marcos Ouma (Manchester)**: "Data Justice, land struggles and right to the city in the global North and South". 36 meses, Manchester + Nairobi.
- **Leverhulme Early Career Fellowship — Hannah Sender (Sheffield)**: "Making rent: property, kinship and mass displacement in Lebanese small towns".
- **Leverhulme Early Career Fellowship — Kira Gartzou-Katsouyanni (Oxford)**: "Land inequality and the politics of place in advanced democracies" (Grecia, España, UK).
- **Leverhulme Early Career Fellowship — Sheffield**: "The last place: thinking through the implications of security of tenure".

**Implicaciones estratégicas**:
- **Leverhulme Early Career Fellowship** (£100K, 3 años): vehículo nodriza para perfiles PhD+0-4. Se aplica via institución UK. Ideal si el investigador puede afiliarse a Manchester, Sheffield, Oxford, LSE o cualquier host UK con tradición en geografía crítica.
- **Leverhulme Research Project Grants** (no aparecen en este corpus pero existen, £500K, 5 años) y **Research Leadership Awards** (£1M, 5 años) son los vehículos para PI consolidado.
- **Philip Leverhulme Prize**: no es una propuesta — es un reconocimiento por nominación. Pero los premiados son interlocutores de primera línea.

### 2.9 Nuffield Foundation — 6 records ≥0.5

Foco UK doméstico, marco "Justice, Welfare". Hits:
- "Transforming justice: The interplay of social change and policy reforms" (Main Grants, £2.5M).
- "Racial equality since devolution" (Main Grants, £327K).
- "Just neighbourhoods? Under-representation in UK community-led planning" (Reading).
- "Holding on to home: tenancy sustainment in social housing" (Sheffield Hallam, £292K).
- "Rural assets: policy and practice insights from the devolved nations" (Glasgow Caledonian, £200K).
- "Access to justice in legal challenges to infrastructure projects" (York).

**Implicaciones estratégicas**:
- Vehículo apto solo para perfil UK doméstico con tema directamente vinculado a equidad social, sistema de justicia, vivienda social o devolución. No vehículo natural para propuesta latinoamericanista a menos que esté formulada como UK-anchored con caso comparado.

### 2.10 FAPESP — 1 record

Único registro: ESALQ-USP, "Avaliação de potencial de aprimoramento e expansão de políticas públicas favoráveis à implementação..." (Auxílio). El recorrido sábado de fuentes latinoamericanas explica esta sub-representación: FAPESP, ANID y CAPES/CNPq tienen APIs frágiles o datasets bulk pesados, y la rutina solo logró capturar un registro. **Espacio donde la rutina debe afinarse**.

---

## 3. Mapa geográfico revisado

### 3.1 América Latina — 242 records relevantes

Distribución por subregión y por fuente:

| País / región | n ≥0.5 | Fuentes principales |
|---|---:|---|
| Brasil | 89 | UKRI 41, Ford 24, CORDIS 10, IDRC 8 |
| Colombia | 42 | UKRI 14, IDRC 11, Ford 6, OSF 5 |
| Perú | 37 | UKRI 12, IDRC 9, Ford 6, OSF 4 |
| Bolivia | 33 | UKRI 8, IDRC 9, CORDIS 4, Ford 4 |
| Ecuador | 21 | IDRC 9, UKRI 5, Ford 4 |
| México | 17 | Ford 5, UKRI 4, OSF 3, CORDIS 3 |
| Honduras | <10 | Ford COPINH, OSF |
| Guatemala | <10 | IDRC, Ford |
| Argentina | <15 | IDRC (litio), CORDIS, UKRI |
| Chile | <15 | IDRC, CORDIS, OSF, ANID 0 |
| Caribe | <10 | UKRI (Spanish Caribbean), IDRC |

Cada uno de estos países está bien representado. **El hueco real es Centroamérica más allá de Honduras y Guatemala** (no hay registros sobre El Salvador, Nicaragua, Panamá rural). Eso sigue siendo válido del reporte previo.

### 3.2 Reino Unido — 339 records relevantes

Distribución:
- Inglaterra como objeto: 61.
- Escocia: 60 (incluye comunidades, land reform, community land rights).
- Gales: 34.
- UK como conjunto: 375 cuando se cruzan países UK.

**UKRI dominate**: 312 de los 339. El espacio comparado UK–LatAm y UK doméstico estaba presente todo el tiempo — solo el reporte anterior lo declaró ausente erróneamente.

### 3.3 Otras geografías relevantes
- **África**: 136 records (Sudáfrica 39, Kenia 28, Uganda 16, Ghana, Zimbabwe, Tanzania, Sahel).
- **India**: 35 records (urbanización agraria, derechos territoriales).
- **Indonesia / Sudeste asiático**: 21+ (BLUEPRINTS Jakarta, Chiang Mai).
- **Sur global como categoría**: 110.

---

## 4. Tres ángulos estratégicos revisados

Las tres líneas ya identificadas en el reporte previo siguen siendo válidas; las refinaciones que añade el corpus completo son:

### 4.1 Ángulo A — "Propiedad como infraestructura sociolegal de la adaptación climática rural en LatAm"
- **Vehículos óptimos por orden de fit**: (i) ERC Starting Grant (host UE), (ii) British Academy Knowledge Frontiers (UK PI + LatAm CoI), (iii) MSCA Global Fellowship (host UE + secondment LatAm), (iv) ESRC Research Grant si la afiliación es UK.
- **Hosts con afinidad temática confirmada**: LSE (Paprocki), UCL Geography, Manchester GDI, Sussex IDS, Tilburg, Hannover (IberLAND), UCD (Land Property Spatial Justice), UCLouvain, Wageningen.
- **Aliados LatAm operativos**: DAR Perú, Observatorio Ciudadano Chile, APOINME Brasil, RIMISP, SEPIA Perú, NRGI, ILC.
- **Casos sugeridos**: Chile (sequía + predios pequeños zona central) + Colombia (post-acuerdo + formalización rural) + UK doméstico (Highland clearances modernas / Welsh land reform) como eje comparado.

### 4.2 Ángulo B — "Land justice en transiciones energéticas latinoamericanas"
- **Antecedentes ya en corpus**: JUSTLANDING (Padova), British Academy Knowledge Frontiers "Green precarity" (Scotland + LatAm), Ford APOINME (transición energética justa Brasil), IDRC litio en territorios indígenas (Argentina/Chile/Bolivia), Manchester Met "Grassroots organizing for a just energy transition".
- **Vehículos óptimos**: (i) British Academy Knowledge Frontiers (UK + LatAm), (ii) MSCA PF en Padova/UCD/Bonn, (iii) IDRC Democratic and Inclusive Governance (host LatAm), (iv) ERC StG.
- **Casos sugeridos**: México (Istmo de Tehuantepec, eólica), Chile (litio en salares + solar en norte), Brasil (eólica nordeste + conflicto quilombola), Honduras (hidroeléctricas y caso COPINH como historia hostil).

### 4.3 Ángulo C — "Legal consciousness en conflictos rurales de tenencia"
- **Antecedentes ya en corpus**: LeGo (Berna, activismo climático urbano), East Anglia "Everyday lawfare" (legalismo autoritario), VITAE Karlova (ontologías indígenas Colombia), MARCEN Turku (legal inclusion theory Sami), IDRC "Access to Justice for Indigenous and Peasant Women Colombia/Guatemala".
- **Vehículos óptimos**: (i) British Academy Mid-Career Fellowship o Wolfson, (ii) Leverhulme Early Career Fellowship o Research Project Grant, (iii) ESRC Research Grant, (iv) IDRC para proyecto con base LatAm.
- **Casos sugeridos**: Chile (comunidades mapuche en disputa de predios + ley antiterrorista), Colombia (consejos comunitarios negros, resguardos indígenas, sentencias T- de la Corte Constitucional), Brasil (quilombolas + lawscapes constitucionales — el corpus tiene un studentship AHRC sobre exactamente este tema), comparativo UK (Highland Clearances y Crofters Acts en lectura crítica).

### 4.4 Ángulo D (nuevo) — "Critical property theory in coloniality and digital enclosures"
- **Antecedentes en corpus**: Tom Cowan (Nottingham, Philip Leverhulme Prize 2025 — *agrarian city-making* en India), IberLAND (Hannover), VIZPROP (Birzeit — "proof of existence" digital), British Academy Wolfson "Digital Enclosures: Automating Property in Contemporary Urban India" (Nottingham), Cowan/Sussex pos-colonial scholarship.
- **Vehículo óptimo**: Leverhulme Research Project Grant + ERC AdG si carrera consolidada; Wolfson Fellowship o British Academy Mid-Career para early-mid career.
- **Esta línea no estaba en el reporte previo**. Su emergencia en el corpus completo es un descubrimiento estratégico: hay un cluster activo y bien financiado alrededor de "digital property" y "post-colonial agrarian urbanisation" que conecta directamente con el perfil sociolegal crítico latinoamericanista.

---

## 5. Top picks transversales — los proyectos más relevantes por afinidad temática

Los siguientes 30 proyectos constituyen el núcleo de referencias bibliográficas, posibles colaboraciones y plantillas de propuesta que el investigador debe internalizar antes de iniciar redacción de cualquier proposal.

### 5.1 Property theory + critical legal studies (perfilísimo)

1. **cordis:853514 — Land, Property and Spatial Justice in International Law** | UCD | ERC StG €1.5M | 2020–2026. **El referente teórico maestro**. Reconceptualiza propiedad en derecho internacional cruzando HR + ambiente + investment + cultural heritage.
2. **cordis:101000991 — IberLAND: Beyond Property** | Hannover | ERC CoG €1.98M. Historia descentrada de propiedad imperios ibéricos, 6 casos, LatAm incluida.
3. **ukri_gtr:2927515 — The field of senses and the senses over the field: Rethinking Lawscapes for Constitutional land-disputes in Brazil** | AHRC Studentship. Marco *lawscapes* aplicado al Supremo brasileño en disputas de tierra. **Tesis doctoral en curso — leer y posiblemente contactar al investigador**.
4. **leverhulme:plp-2025-cowan — Philip Leverhulme Prize Tom Cowan** | Nottingham | £100K 2025–2028. *Agrarian city-making*: digitización de propiedad rural en India.
5. **british_academy Wolfson — Digital Enclosures: Automating Property in Contemporary Urban India** | Nottingham £130K.
6. **nsf — EAGER: The Sociolegal Dynamics of Property in Post-Disaster Contexts** | UC Irvine $28K, Cultural Anthropology. **El más cercano al perfil del investigador en todo el corpus**.

### 5.2 Tenencia, dispossession y movimientos territoriales LatAm

7. **idrc:110036 — Strategies for climate defenders and Indigenous peoples' rights in the Amazon** | DAR Perú CAD$1.05M. Brasil/Colombia/Perú, marco Escazú.
8. **idrc:105303 — Land Seizures in Northern Colombia and their effect on the Peasant Movement** | IDRC | Colombia.
9. **idrc:106685 — Access to Justice for Indigenous and Peasant Women in Colombia and Guatemala**.
10. **cordis:101054410 — LANDRESPONSE** | NMBU | ERC AdG €2.09M. Sahel pero plantilla transferible.
11. **ukri_gtr:ES/T007540/1 — Territory, Dispossession and Resistance in the Black Spanish Caribbean** | ESRC Fellowship £97K. Marronage colombiano + UK comparado.
12. **ukri_gtr:2919374 — Collective Protection of Women Human Rights Defenders in Quilombola Communities** | ESRC Studentship. Brasil.
13. **ford — APOINME (varios)** | $200K–$470K. Articulación indigena Brasil + just energy transition.
14. **ford — COPINH** | Honduras $300K. Autonomía Lenca y defensa territorial.

### 5.3 Climate × property × adaptation

15. **leverhulme:plp-2025-paprocki — Philip Leverhulme Prize Kasia Paprocki** | LSE £100K 2025–2028. Political ecology of climate adaptation y agrarian change. **Posible mentora académica**.
16. **british_academy:KF25_100409 — 'Green' interventions risk exacerbating existing inequalities** | Scotland + LatAm £299K Knowledge Frontiers. Marco *green precarity*. **Antecedente más cercano a Ángulo A en el corpus**.
17. **british_academy — Climate Stress, Housing Precarity, and Health Inequities: Reterritorialisation Practices** | Queen Mary £294K Knowledge Frontiers.
18. **british_academy — Tropical Peatland Climate Resilience** Knowledge Frontiers 2021. Score 0.90.
19. **ukri_gtr:UKRI862 — Indigenous Peoples Observatory Network (IPON)** | Leeds £474K NERC. Argentina/Bolivia/Perú/India + África.
20. **cordis:101284632 — JUSTLANDING** | Padova MSCA PF €262K. Land-sensitive just transition.
21. **idrc — Adaptation to Climate Change and Equity in Rural Colombia: the Role of Water Governance**.
22. **idrc — Impacts of the lithium industry in Indigenous territories of Argentina, Chile, Bolivia** | Observatorio Ciudadano CAD$950K.

### 5.4 Legal pluralism, indigenous ontologies, decolonial

23. **cordis:804003 — RIVERS** | UGent ERC StG €1.5M. Ontologías indígenas del agua, Colombia + Nepal + ONU.
24. **cordis:101163633 — Roads2SUSTAINABILITY** | St Andrews ERC StG €1.37M. Decolonial methodology Western Amazon.
25. **cordis:101275697 — VITAE** | Karlova MSCA PF €233K 2026–2029. Definiciones de "vida" + ontologías Embera/Misak/Kogi Colombia. **Marco teórico para Ángulo D**.
26. **british_academy — Everyday lawfare: what can we learn about authoritarian legalism from below?** | East Anglia £140K Mid-Career 2026. Legal consciousness aplicado a legalismo autoritario.
27. **cordis:101217893 — LeGo Legal Governmentality** | Berna ERC StG €1.5M. Legal consciousness aplicada a climate activism. Plantilla metodológica.
28. **british_academy — River Restoration as Decolonial Transition** | Aberdeen £9K Small Research Grants 2025.

### 5.5 Land reform, commons, agrarian change

29. **leverhulme:ecf-gartzou-katsouyanni — Land inequality and the politics of place in advanced democracies** | Oxford. Greece, Spain, UK. Modelo geoespacial + politico.
30. **leverhulme:ecf-ouma-data-justice-land-struggles** | Manchester. Data justice + insurgent land registers Nairobi + Manchester.
31. **ukri_gtr — Reversing the Gaze: Knowledge Stories and Struggles for Community Land Rights in Scotland** | Royal Agricultural University £221K. Land reform escocesa.
32. **idrc — RIMISP: Core Support for Rural Development Research Phase 2** | LatAm. Plataforma operativa de rural development.
33. **cordis:101205160 — Farming as Equals** | Leiden MSCA PF €233K. Distributive justice + land grabbing UE/CAP.

---

## 6. Limitaciones y siguientes pasos

### 6.1 Limitaciones reconocidas
- **Necesidad de re-corrida diaria 2026-06-29 a 2026-07-04**: la última corrida que llegó a `main` fue el 2026-05-21. Los registros posteriores están dispersos en ~30 ramas `claude/eager-darwin-*`. Hay que reactivar la rutina y la consolidación a main.
- **295 registros con `needs_review` esperan revisión humana**. El Sunday consolidation pass de hoy sólo resolvió 6 (los del bootstrap CORDIS) por estar operando sobre un snapshot incorrecto.
- **160 registros con score < 0.5 son ruido** que filtramos para este reporte pero que está presente en el corpus. Conviene depurarlo en consolidaciones futuras.
- **FAPESP, ANID, CAPES/CNPq sub-representadas**: las fuentes latinoamericanas tienen APIs frágiles. Capturamos solo 1 registro FAPESP en total. Hay que reforzar los scrapers de fuentes LatAm.
- **PI names mayormente ausentes**: la mayoría de los registros tienen `pi.name = null`. Esto es un gap en la fase de enriquecimiento; en una corrida futura deberíamos hacer un sweep retroactivo para llenar nombres de PIs en los registros UK e IDRC, que es donde el dato es más críticamente útil para contactar colaboradores.

### 6.2 Acciones recomendadas para el investigador
1. **Antes del próximo ciclo MSCA (apertura abr–may 2026 + cierre sep 2026)**: contactar a los hosts identificados (UCD, Leiden, Tilburg, Padova, Karlova, Bonn) y al supervisor potencial (UC Irvine para NSF, LSE para Leverhulme).
2. **Antes del próximo ciclo British Academy Knowledge Frontiers (apertura típica oct 2026)**: identificar 1 partner UK + 1 partner LatAm para co-aplicar.
3. **Antes del próximo ciclo Leverhulme Early Career Fellowship**: definir host UK con tradición en geografía crítica / sociolegal y comprometer carta de apoyo.
4. **Antes del próximo ciclo ERC StG (apertura ~jul 2026, cierre ~oct 2026)**: cristalizar la sigla teórica propia.
5. **Leer y citar como referencias obligadas**: IberLAND, Land/Property/Spatial Justice (UCD), RIVERS (UGent), Roads2SUSTAINABILITY (St Andrews), Strategic Litigators (Tilburg), Paprocki Bangladesh, Cowan India.
6. **Tomar contacto operativo** con: DAR Perú, RIMISP, Observatorio Ciudadano Chile, APOINME, NRGI, ILC, ICESCR, Land Portal.

### 6.3 Acciones técnicas pendientes en el repositorio
1. Reactivar la rutina diaria con flujo de consolidación a `main` para detener la proliferación de ramas claude/eager-darwin-*.
2. Hacer un sweep retroactivo de PI names para registros UKRI e IDRC.
3. Mejorar scrapers de FAPESP, ANID, CAPES/CNPq.
4. Procesar las 295 needs_review pendientes (estimado: 3–4 horas de revisión humana).

---

## 7. Apéndice cuantitativo

### A. Distribución de score en el corpus relevante
- ≥ 0.90: 126
- 0.70–0.89: 697
- 0.50–0.69: 412

### B. Distribución por cluster temático
- cluster_b_climate_land: 506
- cluster_a_property: 263
- cluster_a_land_governance: 213
- cluster_d_rural_development: 186
- cluster_a_land_tenure: 183
- cluster_b_just_transition: 138
- cluster_d_extractives: 125
- cluster_c_property_theory: 68
- cluster_c_legal_geography: 49
- cluster_c_legal_consciousness: 32

### C. Distribución por fuente
- ukri_gtr: 789 registros totales, 719 relevantes (≥0.5)
- cordis: 141 totales, 105 relevantes
- osf: 124 totales, 107 relevantes
- ford: 112 totales, 103 relevantes
- idrc: 111 totales, 101 relevantes
- british_academy: 71 totales, 58 relevantes
- nsf: 33 totales, 29 relevantes
- nuffield: 7 totales, 6 relevantes
- leverhulme: 6 totales, 6 relevantes
- fapesp: 1

### D. Top 25 instituciones host UK por frecuencia (UKRI)
Edinburgh 29 · Sheffield 24 · Exeter 24 · Leeds 24 · Newcastle 22 · UCL 21 · Cambridge 21 · LSE 19 · Cardiff 19 · Sussex 18 · East Anglia 18 · Bristol 17 · Manchester 16 · Birmingham 15 · Glasgow 14 · King's 13 · Queen Mary 10 · Warwick 8 · York 8 · Goldsmiths 8 · St Andrews 8 · Nottingham 7 · Aberdeen 7

### E. Estadísticas de montos
- GBP n=469, mínimo £5K, mediana £179K, máximo £10.7M.
- EUR n=105, mínimo €158K, mediana €1.37M, máximo €15.2M.
- USD n=232, mínimo $5K, mediana $200K, máximo $21.3M.
- CAD n=26, mínimo $258K, mediana $880K, máximo $2.42M.

---

*Documento generado el 2026-06-30, corrigiendo y reemplazando la versión previa del 2026-06-28. La rutina `awards-discovery-weekly` requiere intervención técnica para consolidar las ramas residuales a `main` y completar los registros pendientes de revisión.*
