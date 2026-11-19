# *Dacelo novaeguineae* (Hermann, 1783) — Laughing Kookaburra

**Repository:** `https://github.com/intenteco/dacelo-novaeguineae`  
**Taxon Locators:** `urn:qualia:taxon:dacelo_novaeguineae` · `did:q42:taxon:dacelo_novaeguineae`  
**Work-Packet Status:** `ECO-WP-13A` (Species Ontology, `.q42` Compilation & Pinned Claims Ledger) and `ECO-WP-13B` (88-part 3-Layer Zoological CAD, Avian PGA Rig, Chiang Feather BSDF, `.emf`/`.qac`, `.hmc` & Native 2048×2048 Orthographic Previews) complete; `ECO-WP-GATE-W3` human domain/visual/rights review pending (`reported_status: "incomplete"`).

---

## 1. Taxonomic Concept & Verified Identifiers

*Dacelo novaeguineae* (Hermann, 1783) (originally *Alcedo novae-guineae* Hermann, 1783; junior synonyms *Dacelo gigas* (Boddaert, 1783) and *Alcedo gigantea* Latham, 1790) is the world's largest kingfisher species (order Coraciiformes, family Alcedinidae, subfamily Halcyoninae / tree kingfishers). Across South-Eastern Australia, native populations correspond to the nominate subspecies *Dacelo novaeguineae novaeguineae*, while *D. n. minor* occurs in north-eastern Queensland.

| Scheme | Identifier / URI | Status | Notes |
|---|---|---|---|
| Qualia Taxon URN | `urn:qualia:taxon:dacelo_novaeguineae` | Asserted | Primary QualiaDB concept URI |
| Q42 DID Locator | `did:q42:taxon:dacelo_novaeguineae` | Asserted | Unallocated mathematical locator |
| Australian Faunal Directory (AFD) | `https://biodiversity.org.au/afd/taxa/1fc76c4d-4830-4129-9b86-1c7e944c3c50` | Verified | Accepted taxon *Dacelo (Dacelo) novaeguineae (Hermann, 1783)* |
| Atlas of Living Australia (ALA) | `https://bie.ala.org.au/species/https://biodiversity.org.au/afd/taxa/1fc76c4d-4830-4129-9b86-1c7e944c3c50` | Verified | Species profile & SE Australian occurrence records |
| GBIF Backbone (Species) | `https://www.gbif.org/species/2475648` (`GBIF:2475648`) | Verified | Accepted species (*Dacelo* genusKey `2475646`, familyKey `2984`) |
| NCBI Taxonomy | `NCBITaxon:8939` | Verified | *Dacelo novaeguineae* (genus *Dacelo* `NCBITaxon:8938`; karyotype `2n=76`) |
| BirdLife Australia | `https://birdlife.org.au/bird-profiles/laughing-kookaburra/` | Verified | Morphology, territorial chorus, cooperative breeding & diet |
| BirdLife DataZone | `https://datazone.birdlife.org/species/factsheet/laughing-kookaburra-dacelo-novaeguineae` | Verified | BirdLife Species ID `22683189` (`LC`) |
| NSW NPWS / BioNet | `https://www.nationalparks.nsw.gov.au/plants-and-animals/kookaburra` | Verified | NSW woodland parks, hollow & termitarium nesting |
| Australian Museum | `https://australian.museum/learn/animals/birds/laughing-kookaburra/` | Verified | Plumage, bill, diet & breeding biology |
| eBird | `https://ebird.org/species/laukoo1` (`laukoo1`) | Verified | Citizen-science checklist & seasonal range |
| Victorian Biodiversity Atlas (DEECA) | `https://vba.biodiversity.vic.gov.au/` | Verified | Victorian distribution & occurrence records |

---

## 2. Anatomical Subsystems (`UBERON`) & Halcyonine Biomechanics

All anatomical subsystems are keyed to `UBERON` identifiers in [`ontology/taxon.ttl`](ontology/taxon.ttl) and [`ontology/index.ttl`](ontology/index.ttl):

- **Subsystem A — Heavy Bicolored Dagger Bill & Crested Head (`UBERON:0000975` / `UBERON:0000168`):**
  - Large blocky halcyonine cranium (`UBERON:0003129`) with reinforced craniofacial hinge for lateral prey-bashing impact absorption (`total body length 42–46 cm`).
  - Erectile creamy-buff crown crest feathers with dark brown median crown stripe, diagnostic **dark chocolate-brown trans-ocular eye-stripe (`loral_auricular_mask`)** and faint malar cheek streak contrasting against the creamy-white head, throat, and nape collar.
  - Large dark-brown iris eyes (`UBERON:0000970`) with pale orbital ring and forward binocular overlap for ground-pounce targeting.
  - Massive **bicolored dagger-shaped bill** (`57.2–77.3 mm` exposed culmen; typical adult `~6.0–6.5 cm`): **slate-black upper mandible (`ramphotheca_maxilla`)** and **pale horn-ivory / flesh-colored lower mandible (`ramphotheca_mandible`)**.
- **Subsystem B — Avian Thorax, Folded Azure-Spangled Wings & 12-Rectrix Barred Tail (`UBERON:0001130` / `UBERON:0000982` / `UBERON:0010364`):**
  - Stocky upright perched torso on a eucalypt branch perch; creamy-white to buff-white underparts with faint wavy brown barring on the flanks; dark chocolate-brown mantle and scapulars.
  - Folded wings (`UBERON:0000023`) displaying diagnostic **iridescent sky-blue / azure mottling on the lesser and median wing-coverts (`wing_covert_azure_patch`)** via spongy medullary keratin structural scattering (`440–485 nm`), dark primaries with white basal speculum.
  - Rufous-brown rump and uppertail coverts (with an iridescent azure-blue central rump patch in adult males, absent/buff in adult females).
  - Broad rounded tail of **12 rectrices** (`UBERON:0010364` / `UBERON:0003999`, `14.5–17.8 cm`) patterned with rich rufous-chestnut and dark-brown transverse bars tipped with bright white.
- **Subsystem C — Syndactyl Perching Feet, 24-Joint `alcedinid_avian` Osteology, Myology & Dual-Voice Syrinx (`UBERON:0002103` / `UBERON:0001434` / `UBERON:0001630` / `UBERON:0010008`):**
  - Coraciiform **syndactylous anisodactyl feet (`syndactyl_digits_iii_iv`)** where outer forward toes III & IV are fused at the proximal phalanges, paired with inner forward toe II and backward hallux I clasping the eucalypt perch branch via tendon-locking digital flexors (`UBERON:0001388`).
  - 24-joint `alcedinid_avian` osteological rig: 14 cervical vertebrae + thoracic notarium/synsacrum (`UBERON:0001130`), keeled sternum/carina (`UBERON:0002204`), furcula/wishbone (`UBERON:0006608`), coracoids (`UBERON:0004743`), avian pelvic girdle (`UBERON:0001271`), tibiotarsus (`UBERON:0007330`), tarsometatarsus (`UBERON:0007331`), and pygostyle (`UBERON:0004775`).
  - Pectoralis/supracoracoideus flight musculature (`UBERON:0002356`), cervical strike/bashing musculature (`UBERON:0003662`), and caudal rectrix fan musculature (`UBERON:0014796`).
  - **Dual-voice tracheobronchial syrinx (`UBERON:0010008`)** generating the territorial dawn/dusk laughing chorus (`0.6–4.2 kHz`, fundamental `~720 Hz`).

---

## 3. Biophysical, Morphometric, Allometric & ROM Parameters

| Parameter | Range / Value | Notes |
|---|---|---|
| Total body length | `0.42 – 0.46 m` (`42–46 cm`) | Upright sit-and-wait perch posture (`~58–68°`) |
| Bill length (exposed culmen) | `0.0572 – 0.0773 m` (typical `~6.0–6.5 cm`) | HANZAB/ABSA range (`L_bill = 0.088 * M^0.31 m`) |
| Wingspan / Wing chord | `0.60 – 0.66 m` / `0.205 – 0.232 m` | `L_wing_chord = 0.305 * M^0.32 m` |
| Adult mass | `0.196 – 0.468 kg` (mean `~0.333 kg`) | Reverse sexual size dimorphism: females `245–468 g`, males `196–450 g` |
| Metabolic rate & Thermoregulation | BMR `1.12 W` (`201 mL O2/h`) | Heterothermic endotherm: active $T_b \approx 39.2^\circ\text{C}$, nocturnal hypothermia down to `28.6 °C` (`ΔT_b` up to `9.1 °C`) |
| Flight & Acoustic Signature | `8.5 – 12.5 m/s` / `0.6 – 4.2 kHz` | Direct flapping/undulating glides; cooperative territorial chorus |

### Joint Range of Motion (`q42:rom:*`, Radians)

| Joint | Healthy Min (rad) | Healthy Max (rad) | Injury Threshold (rad) | Post-Injury Guarding |
|---|---|---|---|---|
| `neck` | `-0.85` | `+0.95` (yaw `±1.85`) | `2.15` | `q42:obligatePerchShelterImmobility` |
| `bill_hinge` | `0.00` | `+0.78` | `0.95` | `q42:obligatePerchShelterImmobility` |
| `wing_shoulder` | `-1.15` | `+1.42` | `1.62` | `q42:obligateWingDroopFlightAvoidance` |
| `wing_elbow` | `-2.25` | `-0.12` | `-2.45` | `q42:obligateWingDroopFlightAvoidance` |
| `wing_wrist` | `-2.10` | `-0.15` | `-2.30` | `q42:obligateWingDroopFlightAvoidance` |
| `spine` | `-0.32` | `+0.45` | `0.62` | `q42:obligatePerchShelterImmobility` |
| `hip` | `-0.45` | `+1.05` | `1.25` | `q42:obligateAsymmetricPerchUnload` |
| `knee` | `-1.72` | `-0.22` | `-1.92` | `q42:obligateAsymmetricPerchUnload` |
| `ankle_intertarsal` | `-0.88` | `+0.92` | `1.12` | `q42:obligateAsymmetricPerchUnload` |
| `perching_hallux` | `-0.25` | `+1.38` | `1.55` | `q42:obligateAsymmetricPerchUnload` |
| `tail_pygostyle` | `-0.55` | `+0.92` (fan `0.68`) | `1.12` | `q42:obligatePerchShelterImmobility` |

### `InstanceState64` Ontogenetic Stages

Deterministic 64-byte per-instance phenotype parameterization (`seed`, `ontogenetic_age_norm`, `height_scale`, `site_vigor`, `environmental_stress[4]`, `sex_dimorphism_flag`, `blue_rump_expression`, `plumage_wear_01`, `crest_erection_01`) spans:
1. `hollow_nestling` (`0.00–0.18`, altricial nestling inside eucalypt hollow/termitarium)
2. `fledgling_short_bill` (`0.18–0.36`, shorter darker mandible & scalloped breast barring)
3. `helper_subadult` (`0.36–0.58`, philopatric family auxiliary helping incubate & provision)
4. `adult_female_buff_rump` (`0.58–1.00`, rufous-buff rump, reverse sexual size dimorphism)
5. `adult_male_blue_rump` (`0.58–1.00`, iridescent azure-blue rump center)

---

## 4. Woodland Ecology & South-Eastern Australian Biocultural Provenance

- **Trophic & Nesting Ecology (`ro:0002470`, `ro:0002503`):** Sit-and-wait woodland predator stooping from perches onto scincid lizards (*Lampropholis*/*Egernia*), large cicadas/orthopterans, earthworms, and small elapid snakes; obligate secondary hollow-nester in *Eucalyptus camaldulensis*, *Eucalyptus melliodora*, and *Eucalyptus dalrympleana*, as well as excavated arboreal *Nasutitermes* termitaria.
- **Biocultural Custodianship (Social Permissive Commons `SPC`):**
  Attributed as ***Gugubarra*** (*Guuguubarra*) in **Wiradjuri Country**, and across **Ngunnawal, Dharawal, Yuin, Bundjalung, Wurundjeri, and Dja Dja Wurrung Country** under Local Contexts TK/BC and CARE Principles.

---

## 5. Repository Artifacts & Verification (`ECO-WP-13A` / `ECO-WP-13B`)

| Artifact | Purpose / Metrics | Bytes | SHA-256 | Status |
|---|---|---|---|---|
| [`synth.project.json`](synth.project.json) | Synth project descriptor (`synth.project/v1`) | `558` | `01b54032d029b99a4298961e3942e0cfcbcb118cb889b324e4b6784a84e10a38` | Authored |
| [`.gitignore`](.gitignore) | Secrets & temporary scratch ignore rules | `140` | `ce872a6db7242e067c998bb7f6018f72518418bf13b73242f263adac7fd2f86f` | Authored |
| [`.synth/bookmarks.json`](.synth/bookmarks.json) | Authoritative AFD, ALA, GBIF, NCBI, BirdLife, NSW NPWS, BioNet, VBA, eBird, TERN & TK/BC URLs | `5,362` | `fe87f7e1cf82f55ed458b92ba308693cc52ba9073409cd0ba99fa8035c93c3fd` | Authored |
| [`.synth/jobs.json`](.synth/jobs.json) | Reproducible Turtle → `.q42` compile job definitions | `1,585` | `e7247672844792f72ce81791e437a4b182df7235044b6f5d6a46e948108fe956` | Executed (`run_count: 1`) |
| [`ontology/taxon.ttl`](ontology/taxon.ttl) | Taxon concept, `UBERON` anatomy, allometry, 11 ROM bounds, `InstanceState64`, ecology & Country graph | `39,796` | `7fcea90c1039b12087c4f9dcbfa2a0e575a37cd92c0cc7c56176f41425958560` | Compiled (`618` quins) |
| [`ontology/index.ttl`](ontology/index.ttl) | DCAT dataset & distribution manifest | `5,905` | `37a2dc9fb30e8a5ae4148dc0720950406cc896693c96c431e4baaf6ac8e14dc6` | Compiled (`70` quins) |
| [`dist/taxon.q42`](dist/taxon.q42) | Sealed NQuin taxon & biophysical ontology | `48,682` | `11245719ea105417692219c7c30107f93002807711c9765f0d0af9c749ad5a9a` | Compiled & SPARQL-verified (`618/618`) |
| [`dist/index.q42`](dist/index.q42) | Sealed NQuin package index | `7,665` | `6bcf3a17e86073abdb5d26b7f59fe9c881851c421cc1e86acd2f01ab92af4819` | Compiled & SPARQL-verified (`70/70`) |
| [`source/dacelo-novaeguineae.vibe`](source/dacelo-novaeguineae.vibe) | 88-part 3-layer halcyonine CAD (20–24 pt cubic lofts, `boolean_3d` narial slits, avian PGA rig, Chiang feather BSDF, eucalypt perch bough) | `290,589` | `92c9aa8fa7005ad05eb5c4ab6f31ae432cd1c5815884d807b69b16b407a2642c` | Produced (`ECO-WP-13B`) |
| [`source/actuation.vibe`](source/actuation.vibe) | `InstanceState64` stages, territorial laugh chorus, prey-bashing strike kinematics & heterothermic/syrinx aura hooks | `7,718` | `58a4a47131064f023c834659d9745e4f0b7a4311dffda140aeb7e34b972cd1c5` | `vibe_check` passed |
| [`dist/dacelo-novaeguineae.hmc`](dist/dacelo-novaeguineae.hmc) | Verified Hypermedia Container (`production16`, `strict_replay_verified: true`, 12 resources, byte-identical CLI reopen) | `2,694,174` | `898e12cb1fb736b440a4cd34de9ad38e9650cee2c89962e4c3ab328c0a3c7fa6` | Produced (`ECO-WP-13B`) |
| [`dist/dacelo-novaeguineae.10d`](dist/dacelo-novaeguineae.10d) | 3-layer avian zoological CAD manifold (`23,046` triangles, `11,767` vertices, grounded `y = 0.0`) | `346,248` | `81eaf882df7cb1aeef8251bf5df1443ae3d402ca3e30473dbd7d7c7f350fc065` | Produced & visually inspected |
| [`dist/dacelo-novaeguineae-pbr.10d`](dist/dacelo-novaeguineae-pbr.10d) | Topology/BVH 10D PBR compilation | `193,136` | `1c5088b2479acebbf091118ef8c9833cc58ec91ce58dfd66f80dafc3afe35830` | Produced (`ECO-WP-13B`) |
| [`dist/dacelo-novaeguineae-field.emf`](dist/dacelo-novaeguineae-field.emf) | Heterothermic endothermic core (`39.2 C` / `1.12 W`) & syrinx/pectoral bioelectric `.emf` field | `528,128` | `ac30af0671bb346069ceade2de550506d19665ad9d00c6a180e694f91c58dc93` | Produced (`ECO-WP-13B`) |
| [`dist/dacelo-novaeguineae-call.qac`](dist/dacelo-novaeguineae-call.qac) | Dual-voice syrinx laugh chorus (`650–3200 Hz`, `720 Hz` / `1440 Hz` / `2680 Hz`) `.qac` v1 audio | `1,041,536` | `774c48e077d89ecb3988ade7781b25c1c636f8a45740a61af3a35aebbbb60513` | Produced (`ECO-WP-13B`) |
| [`dist/rig-packet.json`](dist/rig-packet.json) | Avian PGA behavioral packet (`idle` perch scan, `head_pitch: 0.06`, `tail_pitch: -0.38`) | `308` | `746694c6ba2611237162665088224b1e6d040500cde3af67230b8fc3e8364253` | Produced (`ECO-WP-13B`) |
| [`dist/receipt.json`](dist/receipt.json) | `synth.production-receipt/v1` production & replay receipt | `5,405` | `c1854447bfe942210f3fdb79a25a5ac751bd40befd77b17d099d92e2015a057c` | Produced (`ECO-WP-13B`) |
| [`previews/`](previews/) | Native 2048×2048 orthographic PNGs (`front`, `side`, `three-quarter`), `turnaround.png`, `blueprint.svg`, `spectral-slice.png`, `plumage-*.png`, `feather-bsdf.png`, `review-receipt.json` | — | `review-receipt.json`: `f704c5c8...` | Inspected (`ECO-WP-GATE-W3` pending) |
| [`dossier/claims.json`](dossier/claims.json) | Pinned 193-row base ledger (`2026-10-24.2`) + `VERT-01..VERT-14` | — | — | Updated (`reported_status: "incomplete"`) |
