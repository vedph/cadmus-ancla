# AncLa: Legacy Data Documentation

**Version: 14 December 2026. Working documentation.**

Ancient Landscapes (AncLa) examines historical landscape change in western Sicily between the eighth and fifth centuries BCE. This page documents the collection tables, identifiers, descriptive values and assessment criteria discussed in _Mapping and analysing complex data in the MAS and AncLa projects_, by Stefania De Vido, Valentina Mignosa, Andrea Bertaiola and Daniele Fusi.

The tables support data collection and review. Their relationship to the Cadmus item-and-part architecture is discussed in the article. Table fields do not prescribe a one-to-one mapping to Cadmus parts. See [Open specifications](#13-open-specifications) for conventions still to be defined.

## 1. Sites included in AncLa

The following list contains the 30 sites examined in the study, in alphabetical order. Each site has a unique identifier.

| Site                  | Code      |
| --------------------- | --------- |
| Baucina               | `BAU_001` |
| Byrgi                 | `BYR_002` |
| Caltabellotta         | `CAL_003` |
| Castello della Pietra | `CDP_004` |
| Corleone              | `COR_005` |
| Cozzo Paparina        | `PAP_006` |
| Cozzo Spoletino       | `SPO_007` |
| Entella               | `ENT_008` |
| Erice                 | `ERI_009` |
| Mazara                | `MAZ_010` |
| Montagna dei Cavalli  | `CAV_011` |
| Montagnola di Marineo | `MAR_012` |
| Montagnoli            | `MON_013` |
| Monte Adranone        | `ADR_014` |
| Monte Bonifato        | `BON_015` |
| Monte d’Oro           | `ORO_016` |
| Monte Iato            | `IAT_017` |
| Monte Maranfusa       | `MRF_018` |
| Monte Pietroso        | `PIE_019` |
| Monte Polizzo         | `POL_020` |
| Mozia                 | `MOZ_021` |
| Palermo               | `PAL_022` |
| Pizzo Cannita         | `CAN_023` |
| Pizzo Nicolosi        | `NIC_024` |
| Poggioreale           | `POG_025` |
| Rocca Nadore          | `NAD_026` |
| Salemi                | `SAL_027` |
| Segesta               | `SEG_028` |
| Selinunte             | `SEL_029` |
| Solunto               | `SOL_030` |

## Shared chronological fields

The current table specifications use sixteen 25-year intervals between 800 and 400 BCE. The meaning of `YES` is defined for each table below.

| Field       | Interval    |
| ----------- | ----------- |
| `period_1`  | 800–775 BCE |
| `period_2`  | 775–750 BCE |
| `period_3`  | 750–725 BCE |
| `period_4`  | 725–700 BCE |
| `period_5`  | 700–675 BCE |
| `period_6`  | 675–650 BCE |
| `period_7`  | 650–625 BCE |
| `period_8`  | 625–600 BCE |
| `period_9`  | 600–575 BCE |
| `period_10` | 575–550 BCE |
| `period_11` | 550–525 BCE |
| `period_12` | 525–500 BCE |
| `period_13` | 500–475 BCE |
| `period_14` | 475–450 BCE |
| `period_15` | 450–425 BCE |
| `period_16` | 425–400 BCE |

## 2. Structure of `AncLa_sites`

The AncLa_sites table records the principal archaeological information for the sites under study.

### Site Fields

| Field                  | Definition and documented values                                                                                                                         |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                   | Full alphanumeric site code from the site register (e.g., SEG_028), used to join this table to the other tables.                                         |
| `ancient_name(s)`      | Ancient name of the site.                                                                                                                                |
| `modern_name`          | Modern name of the site.                                                                                                                                 |
| `ycoord`               | Latitude.                                                                                                                                                |
| `xcoord`               | Longitude.                                                                                                                                               |
| `pleiades`             | Link to the site page on Pleiades.                                                                                                                       |
| `geonames`             | Link to the site page on GeoNames.                                                                                                                       |
| `cults`                | Boolean field (YES/NO) indicating whether the site is included in the AncLa_cults table.                                                                 |
| `funerary_data`        | Boolean field (YES/NO) indicating whether the site is included in the AncLa_funerary_data table.                                                         |
| `fortifications`       | Boolean field (YES/NO) indicating whether the site is included in the AncLa_fortifications table.                                                        |
| `kraters`              | Boolean field (YES/NO) indicating whether the site is included in the AncLa_kraters table.                                                               |
| `inscriptions`         | Boolean field (YES/NO) indicating whether the site is included in the AncLa_inscriptions table.                                                          |
| `literary_sources`     | Boolean field (YES/NO) indicating whether the site is included in the AncLa_literary_sources table.                                                      |
| `period_1`–`period_16` | Boolean fields (`YES`/`NO`) indicating whether the site was inhabited during each interval. See [chronological intervals](#shared-chronological-fields). |

## 3. Structure of `AncLa_cults`

The AncLa_cults table records archaeological evidence for ritual and cult activities at the sites under study.

### Cult Fields

| Field                   | Definition and documented values                                                                                                                                                                                                                                                                                                                                                     |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`                    | Full alphanumeric site code from the site register (e.g., SEG_028).                                                                                                                                                                                                                                                                                                                  |
| `site_name`             | Name of the site (ancient name, where applicable).                                                                                                                                                                                                                                                                                                                                   |
| `ycoord`                | Latitude.                                                                                                                                                                                                                                                                                                                                                                            |
| `xcoord`                | Longitude.                                                                                                                                                                                                                                                                                                                                                                           |
| `site_type`             | Classification of archaeological evidence, including sacred buildings, votive deposits, assemblages associated with ritual practices and isolated architectural elements of temples. The provisional values are: `altar`; `bothros`; `round building`; `oikos building`; `peripteral temple`; `religious building (uncertain type)`; `isolated votive deposit`; `secondary deposit`. |
| `divinity`              | The provisional values are: `god(dess) name`; `unknown divinity`; `god`; `goddess`; `ancestors`; `nymphs`; `hero`.                                                                                                                                                                                                                                                                   |
| `animal_sacrifices`     | Boolean field (YES/NO) indicating whether the context provides evidence of animal sacrifice.                                                                                                                                                                                                                                                                                         |
| `food_consumption`      | Boolean field (YES/NO) indicating whether the context provides evidence of food consumption.                                                                                                                                                                                                                                                                                         |
| `beverage_consumption`  | Boolean field (YES/NO) indicating whether the context provides evidence of beverage consumption.                                                                                                                                                                                                                                                                                     |
| `architectural_models`  | Boolean field (YES/NO) indicating whether the context provides evidence of offerings/consumption of architectural models.                                                                                                                                                                                                                                                            |
| `statuettes`            | Boolean field (YES/NO) indicating whether the context provides evidence of statuette offerings/consumption.                                                                                                                                                                                                                                                                          |
| `lamps`                 | Boolean field (YES/NO) indicating whether the context provides evidence of lamp offerings/consumption.                                                                                                                                                                                                                                                                               |
| `weapons`               | Boolean field (YES/NO) indicating whether the context provides evidence of weapon offerings.                                                                                                                                                                                                                                                                                         |
| `epigraphical_evidence` | Boolean field (YES/NO) indicating whether the context provides epigraphic evidence.                                                                                                                                                                                                                                                                                                  |
| `period_1`–`period_16`  | Boolean fields (`YES`/`NO`) indicating whether the feature was in use during, or is dated to, each interval. See [chronological intervals](#shared-chronological-fields).                                                                                                                                                                                                            |

### Fields with certainty indicators

- `xcoord – ycoord`
- `site_type`
- `divinity`

## 4. Structure of `AncLa_funerary_data`

The AncLa_funerary_data table records archaeological information on funerary evidence from the sites under study, with particular emphasis on ritual practices.

### Fields

| Field                   | Definition and documented values                                                                                                                                                                                                       |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                    | Full alphanumeric site code from the site register (e.g., SEG_028).                                                                                                                                                                    |
| `site_name`             | Name of the site (ancient name, where applicable).                                                                                                                                                                                     |
| `ycoord`                | Latitude.                                                                                                                                                                                                                              |
| `xcoord`                | Longitude.                                                                                                                                                                                                                             |
| `site_type`             | Classification based on the number of graves recovered: `isolated tomb`; `cluster of tombs (2-10 graves)`; `small-size cemetery (11-50 graves)`; `medium-size cemetery (51-100 graves)`; `large-size cemetery (more than 100 graves)`. |
| `monosome_inhumation`   | Boolean field (YES/NO) indicating whether graves containing a single inhumation are present in the cemetery.                                                                                                                           |
| `collective_inhumation` | Boolean field (YES/NO) indicating whether collective inhumation graves, typically in grotticella tombs, are present in the cemetery.                                                                                                   |
| `primary_cremation`     | Boolean field (YES/NO) indicating whether primary cremation graves are present in the cemetery.                                                                                                                                        |
| `secondary_cremation`   | Boolean field (YES/NO) indicating whether secondary cremation deposits are present in the cemetery.                                                                                                                                    |
| `semata`                | Boolean field (YES/NO) indicating whether funerary monuments are present in the cemetery.                                                                                                                                              |
| `epigraphical_evidence` | Boolean field (YES/NO) indicating whether the cemetery provides epigraphic evidence.                                                                                                                                                   |
| `period_1`–`period_16`  | Boolean fields (`YES`/`NO`) indicating whether the cemetery was in use during each interval. See [chronological intervals](#shared-chronological-fields).                                                                              |

### Funerary Fields with certainty indicators

- `xcoord – ycoord`
- `site_type`

## 5. Structure of `AncLa_fortifications`

The AncLa_fortifications table is designed to record archaeological information on fortifications at the sites under study. Analysis of the fortified landscape also considers visibility, intervisibility between fortified sites and distance from specific resources (Fachard 2016, Studying Rural Fortifications: A Landscape Approach; Jonasch 2020, The military landscape of Greek Sicily).

### Fortifications Fields

| Field                  | Definition and documented values                                                                                                                                                           |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`                   | Full alphanumeric site code from the site register (e.g., SEG_028).                                                                                                                        |
| `site_name`            | Name of the site (ancient name, where applicable).                                                                                                                                         |
| `site_type`            | Classification based on Fachard 2016, Studying Rural Fortifications: A Landscape Approach: `fortified settlement`; `fortress`; `tower`; `rubble fort and enceinte`; `non-urban long-wall`. |
| `perimeter`            | Numeric value recording the extent of the fortification circuit.                                                                                                                           |
| `area`                 | Numeric value recording the area enclosed by the fortification circuit.                                                                                                                    |
| `period_1`–`period_16` | Boolean fields (`YES`/`NO`) indicating whether the fortification system was in use during each interval. See [chronological intervals](#shared-chronological-fields).                      |

### Fortification Fields with certainty indicators

- `perimeter`
- `area`

## 6. Structure of `AncLa_kraters`

The AncLa_kraters table records archaeological information on imported and locally produced kraters from the sites under study. It supports geographical and contextual analysis of this vessel form to identify patterns of consumption.

### Kraters Fields

| Field                  | Definition and documented values                                                                                                                                                |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                   | Numeric identifier: a unique sequential number for each find.                                                                                                                   |
| `inv`                  | Alphanumeric identifier assigned by the museum holding the find (e.g., SG 16955).                                                                                               |
| `BAPD_id`              | Unique identifier assigned to each find recorded in the Beazley Archive Pottery Database.                                                                                       |
| `site_name`            | Name of the site where the object was found (ancient name, where applicable).                                                                                                   |
| `context`              | Classification by functional and archaeological context: `domestic`; `sacred`; `funerary (urn)`; `funerary (grave good)`; `funerary (unknown)`; `secondary context`; `unknown`. |
| `findspot_type`        | The provisional values listed are: `votive deposit`; `secondary deposit`; `altar`; `bothros`; `temple`; `round building`; `sanctuary`.                                          |
| `fabric`               | Classification by presumed centre of production: `Indigenous`; `Attic`; `Laconian`; `Unknown`.                                                                                  |
| `shape`                | Classification by vessel shape: `column`; `stirrup`; `bell`; `calyx`; `volute`; `unknown`.                                                                                      |
| `technique`            | Classification by decorative technique: `black-figured`; `red-figured`; `white-grounded`; `black-glazed`; `matt-painted`; `unknown`.                                            |
| `painter`              | If the vase has been attributed, the conventional name of the artisan who painted it.                                                                                           |
| `side_A`               | Categorised according to Giudice and Giudice 2009.                                                                                                                              |
| `side_B`               | Categorised according to Giudice and Giudice 2009.                                                                                                                              |
| `period_1`–`period_16` | Boolean fields (`YES`/`NO`) indicating whether the krater is dated to each interval. See [chronological intervals](#shared-chronological-fields).                               |
| `biblio`               | The most recent or principal bibliographic reference for the find.                                                                                                              |

### Kraters Fields with certainty indicators

- `context`
- `findspot_type`
- `fabric`
- `shape`

## 7. Structure of `AncLa_inscriptions`

The AncLa_inscriptions table records epigraphic information on inscriptions from the sites under study. It supports geographical and contextual analysis and is structured to support integration with the TEI EpiDoc model.

### Inscriptions Fields

| Field                  | Definition and documented values                                                                                                                                                                    |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                   | Full alphanumeric site code from the site register (e.g., SEG_028).                                                                                                                                 |
| `inscription_id`       | Unique identifier assigned to each inscription according to the I.Sicily–Crossreads identifier scheme (e.g., ISic000000).                                                                           |
| `cults`                | Definition not yet specified.                                                                                                                                                                       |
| `location_accuracy`    | Qualification of the recorded location. See [Location uncertainty](#11-location-uncertainty) for the provisional spatial-precision classes.                                                         |
| `certainty`            | The degree of confidence in the accuracy, completeness and interpretative clarity of the recorded data. This column applies to any field where relevant. `High`; `Medium`; `Low`.                   |
| `site_name`            | Name of the site where the inscription was found (ancient name, where applicable).                                                                                                                  |
| `object_type`          | Categorised according to EAGLE and FAIR typologies.                                                                                                                                                 |
| `material`             | Categorised according to EAGLE material classifications.                                                                                                                                            |
| `language`             | Assigned according to the EpiDoc language list.                                                                                                                                                     |
| `context`              | Classification by functional and archaeological context. The values listed are: `domestic`; `sacred`; `funerary (urn)`; `funerary (grave good)`; `funerary (unknown)`; `secondary context/unknown`. |
| `findspot_type`        | The provisional values listed are: `votive deposit`; `secondary deposit`; `altar`; `bothros`; `temple`; `round building`; `sanctuary`.                                                              |
| `inscription_type`     | Categorised according to EAGLE and FAIR typologies.                                                                                                                                                 |
| `authority`            | The entity or individual responsible for the inscription (e.g., polis, magistrate, private).                                                                                                        |
| `decision_making`      | Decision-making institutions mentioned in the inscription (e.g., boulē, ekklēsia, stratēgos).                                                                                                       |
| `civic_subdivision`    | References to civic subdivisions (e.g., tribe, deme, phylē).                                                                                                                                        |
| `ISicily_url`          | Direct link to the full inscription record.                                                                                                                                                         |
| `period_1`–`period_16` | Boolean fields (`YES`/`NO`) indicating whether the inscription is dated to each interval. See [chronological intervals](#shared-chronological-fields).                                              |

## 8. Literary-source tables

Literary evidence is recorded at two levels: `AncLa_LiterarySources` provides a Boolean overview by site; `AncLa_SiteLiteraryDetails` records textual evidence and its interpretation.

### 8.1. `AncLa_LiterarySources`: Boolean overview

Each row represents one site. Boolean fields support geospatial queries and comparisons between sites.

| Field                                               | Definition and documented values                                                                                                                                                          |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                | Full alphanumeric site code from the site register (e.g., SEG_028).                                                                                                                       |
| `site_name`                                         | Name of the archaeological site.                                                                                                                                                          |
| `settlement_phases` (according to literary sources) | Boolean fields (`YES`/`NO`) indicating whether the settlement is assigned to each interval on the basis of literary sources. See [chronological intervals](#shared-chronological-fields). |
| `city_walls`                                        | Mention of fortifications (YES/NO).                                                                                                                                                       |
| `refoundations`                                     | Later foundations or reconstructions (YES/NO).                                                                                                                                            |
| `stasis`                                            | Mention of civil conflict or factionalism (YES/NO).                                                                                                                                       |
| `internal_migration`                                | Mention of internal resettlement or population movement (YES/NO).                                                                                                                         |

### 8.2. `AncLa_SiteLiteraryDetails`: detailed textual evidence

Each detailed table covers one site and records textual evidence for its history, political and civic structure, cultural characteristics and territorial dynamics, together with the certainty assigned to that information.

| Field                          | Definition and documented values                                                                                                                                                                                                                                                         |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                           | Unique numeric identifier for each record.                                                                                                                                                                                                                                               |
| `site_id`                      | Full alphanumeric site code linking to the Boolean overview table (e.g., SEG_028).                                                                                                                                                                                                       |
| `source_reference`             | Citation of the literary or epigraphic source (e.g., Thucydides 6.4.2).                                                                                                                                                                                                                  |
| `source_type`                  | Controlled vocabulary with the following values: `Contemporary sources`: Contemporary literary evidence; `Later sources`: Authors such as Diodorus Siculus and Pliny; `Census references`: Authors such as Stephanus of Byzantium; `Early Modern Antiquarian`: Authors such as Fazellus. |
| `period`                       | Chronological reference according to the source (e.g., 700–675 BCE).                                                                                                                                                                                                                     |
| `ethnic`                       | Ethnic designation found in the source.                                                                                                                                                                                                                                                  |
| `site_definition`              | Type of settlement as described in the source (e.g., polis, phrourion).                                                                                                                                                                                                                  |
| `territory`                    | Territorial extent or control as indicated by sources.                                                                                                                                                                                                                                   |
| `cults`                        | Worship practices or specific deities mentioned.                                                                                                                                                                                                                                         |
| `culture_facies`               | Cultural identification (e.g., Elymian, Sicanian, Punic).                                                                                                                                                                                                                                |
| `language`                     | Languages associated with the settlement according to literary sources.                                                                                                                                                                                                                  |
| `political_architecture`       | Political institutions or terminology found in sources.                                                                                                                                                                                                                                  |
| `public_architecture`          | Mentions of specific public structures (e.g., agora, stoa).                                                                                                                                                                                                                              |
| `constitution`                 | Form of government described in the source (e.g., democracy, oligarchy).                                                                                                                                                                                                                 |
| `decision_making_institutions` | Institutions mentioned in the source, such as ekklēsia, boulē and gerousia.                                                                                                                                                                                                              |
| `civic_subdivision`            | Civic subdivisions (dēmoi, tribes, phratries).                                                                                                                                                                                                                                           |
| `textual_passage`              | Specific textual excerpts, taken from Perseus or other texts.                                                                                                                                                                                                                            |
| `certainty`                    | Level of certainty of the recorded information (High, Medium, Low).                                                                                                                                                                                                                      |

## 9. Literary-source classification and certainty

### 9.1. Types of literary source

| Source type (label as recorded)           | Description                                                                                                                                                                  |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Historical narrative                      | Authors recounting events, foundation myths, wars or institutional developments.                                                                                             |
| Geographical                              | Accounts of landscapes or regions, often descriptive or topographical.                                                                                                       |
| Fragmentary evidence/Tradizione indiretta | Indirect transmission.                                                                                                                                                       |
| Tradizione diretta                        | Direct transmission.                                                                                                                                                         |
| Ethnographic/Census                       | Sources listing peoples, cities or demonyms (e.g., Stephanus of Byzantium).                                                                                                  |
| Mythographic/Tradition                    | Myth-based references, origin legends and hero cults.                                                                                                                        |
| Antiquarian (Ancient)                     | Roman authors describing the distant or mythical past, often cataloguing cultural information or offering technical or descriptive interpretations (e.g., Pliny, Vitruvius). |
| Antiquarian (Early Modern)                | Renaissance and Baroque scholars using classical texts, inscriptions and ruins to reconstruct antiquity through pre-scientific methods.                                      |

### 9.2. Basis for assigning certainty

Each field is assigned a certainty level (High / Medium / Low) on the basis of the clarity, context and corroborability of the information. The level is independent of source type or chronology: a Late Antique author may provide information of High certainty, while a contemporary source may provide information of Low certainty, depending on context.

### 9.3. Certainty levels

| Level  | Criteria                                                                                                                                                                                               |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| High   | The information is clearly stated, contextually unambiguous, and consistent with other literary sources. It may also come from a well-preserved and detailed account, even if not contemporary.        |
| Medium | The information is plausible and contextually relevant, but may be imprecise, second-hand, or only partially supported by other sources.                                                               |
| Low    | The information is vague, potentially distorted by time, or embedded in sources with a high degree of mythologisation, late compilation, or ideological bias. Cross-verification is limited or absent. |

## 10. Managing ambiguity in AncLa

### 10.1. Certainty classification

The dataset uses high, medium and low certainty levels for material evidence and epigraphic and literary sources. Assessments concern particular attributes or relationships: confidence in a recorded find context is distinct from confidence in original use. A secondary deposit may be securely documented. Qualifications taken from I.Sicily remain source information and must be distinguished from assessments made within AncLa.

### 10.2. Archaeological data: `AncLa_cults`

#### `1/A/Low`

- **`xcoord – ycoord`**: The original location of the evidence is unknown (e.g., architectural elements of a temple from Entella).

- **`site_type`**: Few data support interpreting the archaeological evidence as relating to cult and ritual activities.

- **`divinity`**: The available data do not allow the cult’s titular deity to be identified.

#### `2/B/Medium`

- **`xcoord – ycoord`**: The location of the evidence is known only in general terms. No plans or drawings are available.

- **`site_type`**: The archaeological evidence is likely related to cult and ritual activities.

- **`divinity`**: The identification of the cult’s titular deity is hypothetical, based on partial or problematic epigraphic documents and archaeological evidence.

#### `3/C/High`

- **`xcoord – ycoord`**: The location of the evidence is well known. Detailed plans and drawings are available.

- **`site_type`**: The archaeological evidence is clearly related to cult and ritual activities.

- **`divinity`**: The cult’s titular deity is identified from epigraphic documents, supported by archaeological evidence.

### 10.3. Archaeological data: `AncLa_funerary_data`

#### `1/A/Low`

- **`xcoord – ycoord`**: The exact location of the cemetery is unknown.

- **`site_type`**: The grave count is demonstrably unreliable or biased because the cemetery has been investigated only partly.

#### `2/B/Medium`

- **`xcoord – ycoord`**: The location of the cemetery is known only in general terms (e.g., 1 km southeast of the settlement). No plans or drawings are available.

- **`site_type`**: The grave count may be reliable, although few archaeological data are available.

#### `3/C/High`

- **`xcoord – ycoord`**: The location of the cemetery is well known. Detailed plans and drawings are available.

- **`site_type`**: The available data derive from regular, well-documented excavations. The dimensions of the cemetery are reliable.

### 10.4. Archaeological data: `AncLa_fortifications`

#### `1/A/Low`

- **`perimeter/area`**: The layout of the fortifications is hypothetical and based on preliminary observations (survey, aerial photographs).

#### `2/B/Medium`

- **`perimeter/area`**: The layout of the fortifications is partially known, but there are many uncertainties.

#### `3/C/High`

- **`perimeter/area`**: The layout of the fortifications is known, with no uncertainties or only minor ones.

### 10.5. Archaeological data: `AncLa_kraters`

#### `1/A/Low`

- **`context`**: The function and/or the provenance of the find are unclear.

- **`findspot_type`**: The exact findspot is unknown, or the object was recovered in secondary use with no connection to its original context.

- **`fabric`**: The fabric is either unspecified or impossible to determine.

- **`shape`**: The shape is either unspecified or impossible to determine due to the poor state of preservation of the find.

#### `2/B/Medium`

- **`context`**: The archaeological context of the find can be inferred from indirect evidence (e.g., an intact krater is likely to come from a grave).

- **`findspot_type`**: The find does not come from a stratigraphic excavation; its findspot has been reconstructed retrospectively. The reconstruction is reasonably reliable.

- **`fabric`**: The typological and/or stylistic features of the find suggest a probable attribution to a fabric, though complete certainty is lacking.

- **`shape`**: The shape can be inferred from the state of preservation of the find, although complete certainty is lacking.

#### `3/C/High`

- **`context`**: The archaeological context of the find is certain and well-documented. There is no doubt regarding the interpretation of the archaeological evidence.

- **`findspot_type`**: The find was discovered in its original location or a secure archaeological context, fully confirmed by stratigraphic evidence and documented excavation records.

- **`fabric`**: Archaeometric, typological and/or stylistic characteristics allow the find to be attributed to a specific fabric.

- **`shape`**: The state of preservation leaves no doubt about the shape of the find.

### 10.6. Epigraphic evidence

#### `1/A/Low`

- **`object_type`**: Uncertain or inferred from highly fragmentary remains. The original function is unclear, and no direct parallels exist.

- **`language`**: The language is impossible to determine due to missing or highly damaged text, making linguistic attribution speculative.

- **`context`**: The function or purpose of the inscription is unclear or debated. No clear archaeological evidence supports a definitive classification.

- **`site_type`**: The exact findspot is unknown, or the inscription was found in secondary use with no connection to its original context. The archaeological association is highly uncertain.

- **`inscription_type`**: The text is too fragmentary to classify within standard epigraphic typologies. No external parallels support a clear classification.

- **`authority`**: No clear mention of an issuing authority. The text is too incomplete.

#### `2/B/Medium`

- **`object_type`**: A primary classification is given, but an alternative possibility is recorded (e.g., the fragment could belong to either a stele or an altar). The interpretation is based on typological features, but complete certainty is lacking.

- **`language`**: The inscription suggests two possible linguistic attributions (e.g., Greek and an indigenous language in a bilingual context, but the primary language is not conclusively determined).

- **`context`**: The inscription’s function can be inferred but has not been definitively established; for example, a votive inscription lacking direct cultic markers but found in a sanctuary context.

- **`site_type`**: The inscription’s site attribution is based on indirect evidence (e.g., recorded findspot, typological parallels) but has not been confirmed by archaeological documentation.

- **`inscription_type`**: The classification follows parallels, but some elements remain uncertain due to gaps in the text or inconsistencies with known types.

- **`authority`**: The issuing entity is not explicitly named but can be tentatively inferred from the text’s content or formulaic structure.

#### `3/C/High`

- **`object_type`**: The inscription’s material and form are well-preserved, and its classification is secure based on direct archaeological evidence or established epigraphic parallels.

- **`language`**: The language is clearly identifiable, with no ambiguity in script, vocabulary, or structure.

- **`context`**: The inscription’s function is well-defined, with archaeological and textual evidence supporting a clear contextual attribution (e.g., a dedicatory text found in a sanctuary with explicit mention of a deity).

- **`site_type`**: The inscription was discovered in its original location or a secure archaeological context, fully confirmed by stratigraphic evidence and documented excavation records.

- **`inscription_type`**: The text follows a well-established epigraphic category, supported by multiple examples of similar inscriptions from the same or related sites.

- **`authority`**: The issuing entity is clearly stated in the text or can be explicitly inferred from its content (e.g., a decree mentioning the boulē and dēmos of a polis or an individual magistrate named in an official formula).

## 11. Location uncertainty

Provisional classes for the spatial precision of a recorded location:

- **`exact`**: Within 1 km of the actual location.

- **`approximate`**: Within 5 km.

- **`hypothetical or unknown`**: Within 10 km or completely uncertain.

## 12. Archaeological data accuracy

The Accuracy parameter assesses the reliability of the available information on the basis of the quality of archaeological documentation and contextual analysis.

### `1/A/Low`

Information is preliminary (e.g., brief reports, news mentions, or general references to findings).

The data are characterised by significant uncertainty about the extent, precise location and chronological framework of the evidence.

### `2/B/Medium`

The information does not derive from stratigraphic excavation or survey conducted to modern standards.

The available data are nevertheless reasonably reliable. They may consist of preliminary publications lacking some contextual details, or may be based on reinterpretation of older excavations.

### `3/C/High`

The information derives from stratigraphic excavation or systematic survey conducted to current archaeological standards as part of a structured research project.

The data are well contextualised, with only a few remaining uncertainties.

## 13. Open specifications

The following specifications remain to be completed:

- **Identifiers and joins.** Separate record keys are not specified for every cult attestation, funerary context or fortification. The krater specification defines an object-level `id` and `site_name`, but does not name its site-code column. The variants `AncLa_literary_sources` and `AncLa_LiterarySources` also need to be checked against the actual file or table names.
- **Missing and negative values.** `YES` and `NO` are documented, but blanks, unknown values and non-applicable fields do not have a general encoding convention. A table-membership flag, a flag for documentary evidence and a chronological flag have different meanings. Their negative values cannot be treated as a general statement of ancient absence.
- **Dates.** Rules for interval boundaries and for dates spanning several intervals are not specified. The article distinguishes original dating expressions from normalised bounds, and the date of a literary text from the time of its subject; the corresponding column names need to be identified.
- **Locations and measurements.** The coordinate reference system and units for `perimeter` and `area` are not specified. Confidence in identifying a place and the spatial precision of its recorded position need distinct definitions. A bounded estimate and a wholly unknown location also require different treatment. The list of textually attested but unlocated sites possibly belonging to western Sicily, and their relationship to the 30-site register, remain to be documented.
- **Qualification fields.** The storage and field-specific naming of `certainty`, `location_accuracy` and the general label `Accuracy` are not fully defined. The labels `1/A/Low`, `2/B/Medium` and `3/C/High` do not establish which representation is stored.
- **Context and function.** The labels `findspot_site`, `findspot_type` and `site_type` require comparison with the actual headers. Some epigraphic `context` criteria concern inscription function rather than archaeological context; the target of each assessment must be identified.
- **Vocabularies and provenance.** Provisional or illustrative lists are not complete enumerations. Selected external terms and vocabulary versions, the undefined inscription field `cults`, and the treatment of original source wording need to be documented. The storage of `source_type` remains unresolved: it is listed as a field in the detailed literary table, but is also described as separately recorded metadata. Fields recording references, editorial responsibility and the provenance of assessments are not specified for every evidence category.

## 14. References and external resources

Bibliographic details and resource links were checked on 13 December 2026.

### Publications

- Fachard, S. (2016). “Studying Rural Fortifications: A Landscape Approach.” In S. Müth, P. I. Schneider, M. Schnelle and P. D. De Staebler (eds.), _Ancient Fortifications: A Compendium of Theory and Practice_. Fokus Fortifikation Studies 1. Oxford and Philadelphia: Oxbow Books, 207–230. [Publisher](https://www.oxbowbooks.com/9781785701399/ancient-fortifications/); [publisher preview and contents](https://api.pageplace.de/preview/DT0400.9781785701429_A29002663/preview-9781785701429_A29002663.pdf).
- Giudice, F. and Giudice, I. (2009). “Seeing the Image: Constructing a Data-Base of the Imagery on Attic Pottery from 635 to 300 BC.” In J. H. Oakley and O. Palagia (eds.), _Athenian Potters and Painters_, II. Oxford: Oxbow Books, 48–62. [Chapter record](https://www.jstor.org/stable/j.ctt1cfr7pd.9).
- Jonasch, M. (2020). “The Military Landscape of Greek Sicily.” In M. Jonasch (ed.), _The Fight for Greek Sicily: Society, Politics, and Landscape_. Oxford and Philadelphia: Oxbow Books, 183–212. [Chapter record and DOI](https://doi.org/10.2307/j.ctv13pk674.18).

### Controlled vocabularies

- [EAGLE Vocabularies](https://www.eagle-network.eu/resources/vocabularies/): Vocabularies for material, object type and inscription type.
- [FAIR Epigraphic Vocabularies](https://ontology.inscriptiones.org/).

### Related resources

- [Cadmus documentation](https://vedph.github.io/cadmus-doc/).
- [I.Sicily](https://sicily.classics.ox.ac.uk/).
- [Pleiades](https://pleiades.stoa.org/).

Additional resources: GeoNames, the Beazley Archive Pottery Database and EpiDoc.
