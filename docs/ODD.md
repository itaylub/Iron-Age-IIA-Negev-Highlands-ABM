# Iron Age IIA Negev Highlands ABM: ODD model description

The model description follows the ODD (Overview, Design concepts, Details) protocol for describing individual- and agent-based models (Grimm et al. 2006), as updated by Grimm et al. (2020).

## Overview

### 1. Purpose and patterns

#### 1.1 Purpose

Following the classification of Lake (2014), the model is of the hypothesis-testing type. It assesses the plausibility of the palimpsest hypothesis, testing whether a proposed mechanism can produce the observed archaeological pattern.

The palimpsest hypothesis, as tested here, holds that the stone-built sites of the Negev Highlands accumulated over decades during the economic intensification of the Iron Age IIA (Lubel and Davidovich, in press). Both site types, the enclosed compounds and the other sites, represent the repeated seasonal returns of a few mobile pastoral households. They therefore do not record a single horizon of contemporaneous sedentary settlement. The model asks whether such local households, moving each year in response to the environment and to their own past use of the land, can generate a regional distribution of sites and a share of enclosed compounds similar to those observed.

This is a test of plausibility rather than of validity. Reproducing the patterns would show that the mechanisms can generate them, but would not rule out other explanations. A secondary purpose is to estimate, through calibration, the relative importance of the environmental and historical factors that shaped where households camped.

#### 1.2 Patterns

Two patterns in the observed record serve as criteria for judging whether the model suits its purpose. Both are regional, so the model is not judged on where any single site lies.

The observed record comprises 463 Iron Age IIA sites, 32 of them enclosed compounds, taken from the sites table of the Negev Highlands (Lubel, 2026). The table lists 510 sites, and the other 47 lie outside the model area. Most of them lie just across the border in Egypt, where the geological, rainfall and other environmental data the model needs are insufficient. The rest lie south and east of the Negev Highlands, close to them but outside their ecological zone.

**Pattern 1: the regional distribution of all sites.** The sites are clustered at every scale tested, with no sign of regular spacing, and they concentrate in an east–west band about 4–8 km wide that runs from the Avdat–Ramat Matred area through Ramat Barnea towards Tell el-Qudeirat (Lubel and Davidovich, in press). Secondary concentrations lie in the north-east (the Yeroham–Dimona syncline) and the south-west (the Horsha–Lotz area). The band coincides with the least-cost passage from the northern Arabah, through the Zin Valley and the central Negev Highlands, to Tell el-Qudeirat. Within it, site densities would exceed what the region could sustain at any one time (compare Rosen and Finkelstein, 1992). The palimpsest hypothesis explains this density as repeated, largely seasonal occupations, with favoured places revisited across generations. If the hypothesis holds, the households' accumulated occupation should concentrate in the same area and along the same axis.

The pattern is measured with a standard deviational ellipse, centred on the mean of the sites, with its two axes scaled to two standard deviations of their spread along the directions of greatest and least dispersion (Yuill, 1971). Its size, elongation and orientation describe where the sites concentrate and along which axis they are drawn out. The observed ellipse is 2.2 times as long as it is wide because of the east–west band, and the sites in the north-east turn its long axis northward, to 55.7° from east.

**Pattern 2: the site-type ratio.** Enclosed compounds, structures with a central courtyard enclosed by a casemate wall, are thought in the literature to be the central nodes of this phenomenon (e.g. Aharoni et al., 1960; Rothenberg, 1967; Meshel, 1974; Haiman, 1992; Cohen and Cohen Amin, 2004; Finkelstein, 2014). Sites with an enclosed compound are a small minority, and they may also include circular structures, rectangular structures, towers, four-room houses or unclassified structures. The other sites have no enclosed compound and consist of these structure types alone, singly or in combination. The site classification follows Lubel (2026). The two types are hypothesized to contribute to the archaeological record differently: the other sites record frequent, short-lived repositioning of small social units (e.g. nuclear families), whereas the enclosed compounds were probably reoccupied and reused over longer intervals (Ben-Yosef, 2026; Lubel and Davidovich, in press). The palimpsest hypothesis takes the enclosed compounds to be communal, kin-based, multi-purpose territorial centres, built from accumulated household surplus and reused over the years. The ratio of enclosed compounds to other sites therefore tests whether the households' decisions to build and reuse enclosed compounds produce them at a frequency resembling the observed one.

**Table S1.** The two patterns: observed values and tests.

| Pattern | Observed value (463 sites) | Test |
|---|---|---|
| 1. Regional distribution of all sites | Standard deviational ellipse at 2 SD: mean centre 168,385 E, 515,557 N (ITM); semi-axes 33.3 and 15.2 km (2.2:1); area 1,589 km²; long axis 55.7° anticlockwise from east | Overlap of the observed and simulated ellipses, as intersection over union (IoU) |
| 2. Site-type ratio | 32 enclosed compounds to 431 other sites: a ratio of 0.074 (1:13.5); 6.91% of all sites | Absolute difference between the observed and simulated ratios of enclosed compounds to other sites |

Matching both patterns at once reduces equifinality, since many parameter sets may reproduce one of them but far fewer reproduce both (Grimm et al., 2005; Gallagher et al., 2021). The simulated record is measured in the same way, from the sites that the households' accumulated occupation leaves on the grid (4.11 Observation; 7.10 Site classification). The calibration combines the two tests into one error (8.2).

The observed and simulated records are not symmetrical. The observed record is an accumulation of seasonal activity across the period, filtered further by differential preservation, variable survey coverage and post-depositional processes; the simulated record holds every household position and enclosed compound over the run. The model is therefore judged realistic enough not when it matches the observed patterns exactly, but when the remaining differences could plausibly be attributed to this asymmetry.

### 2. Entities, state variables, and scales

#### 2.1 Entities

The model contains three types of entities: Households, Environment (represented as a raster grid) and Enclosed compounds. Each of the following entities has distinct attributes and roles in the model, as detailed below:

- **Households:** The only agent type, representing an aggregation of closely related families, implemented as 10 nuclear families, each about 5-6 people. The families are not agents: they have no state of their own and appear in the model only as camps, the household's main camp and nine family camps placed within its territory each year. One of those families acts as the main branch of the household which stands for the leader of such social unit. The household communally manages its herd and all its sub-units revolve around the main household camp, bounded in a territory around it. The households are taken to represent the social level where decisions on where to move and camp, whether to build or reuse an enclosed compound and when to sell animals were taken (Khazanov, 1984; Salzman, 2004; Hammer, 2025), and thus are key for the emergence of the palimpsest pattern. The household is a modelling simplification, not a reconstruction of any specific tribal organisation. The model holds a stable population of nine households throughout a run; a household that fails is replaced by a new one (7.9). Nine is half the roughly 18 households the study area could support at carrying capacity: if the palimpsest forms from so few households, a larger population is expected to reinforce it (5).
- **Environment:** The model's environment is represented as a raster grid of 318 × 280 cells, whose main variable (`suitability_raster`) is the composite score of the following environmental variables:
  - Proximity to the Tell el-Qudeirat–Faynan corridor (permanent): walking-time cost-distance to the least-cost route between Tell el-Qudeirat and the Faynan copper district.
  - Proximity to permanent water (permanent): walking-time cost-distance to springs and wells.
  - Mean annual rainfall (permanent): the long-term mean, interpolated from IMS station records.
  - Slope (permanent): from the ALOS PALSAR DEM; cells too steep for camping (slope suitability below 1) are set to zero in the composite.
  - Current-year rainfall (annual): the rainfall of one year at a time, interpolated in the same way. The 75 years of the yearly stack come in a random order, each used once per run; some observed years are included in the stack more than once (6; Table S11).
  - Resource exhaustion (dynamic): the degradation that past occupation has accumulated around each cell, recent occupation weighing more.
  - Reuse potential (dynamic): the accumulated occupation of each cell, which draws households back to used locations, above all to enclosed compounds.

  Those variables are taken to represent the set of considerations that guided the locational decisions of the agents as well as their ability to invest in non-essential building (enclosed compounds). The environment is dynamic and updates landscape-wide once a year (according to the year's rainfall and the occupation history) and locally in relation to the agents' actions (e.g. a camp lowers the suitability of the cells around it for the rest of the year (7.5)). This dynamic representation of the environment is meant to capture the temporal dimension and considerations that led the agents' locational decisions. The environment records the agents' camps and enclosed compounds through the yearly occupation raster (`target_raster`), added each year to the occupation history (`return_raster`), which in turn alters the environmental values.

  Besides the composite, the grid holds two yearly variables that are kept out of it: the year's pasture and cultivable land. Both derive from that year's rainfall, so weighting them beside it would count rainfall twice. The households read them directly instead: pasture, reduced where resources are exhausted, sets what the herds can graze; cultivable land lowers the herd a household needs; and both help rank the sites for enclosed compounds (7.6, 7.7, 7.8).
- **Enclosed compounds:** Built structures that represent the enclosed compounds of the archaeological record (1.2), an architectural type that has been attributed significant importance throughout the research history (1.2). In the model, following the palimpsest hypothesis, they are taken to be communal infrastructure built from accumulated household surplus, rather than fortresses or seats of authority, and they are hypothesized to have served for seasonal storage, social gatherings and perhaps also exchange (Lubel and Davidovich, in press). They are the model's only lasting trace of household wealth, and through them the yearly decisions of a few households can fix places in the landscape for decades. No enclosed compounds exist at the start of a run; their number is an outcome of the households' prosperity rather than a parameter (7.8). Enclosed compounds have no behaviour of their own. Each occupies a single cell and holds a history of use, the year and household of every build or reuse, so one enclosed compound can record many visits by several households. A build or reuse is assumed to weigh more in the occupation history than a camp, so standing enclosed compounds draw households back (7.2), and in the output every cell that has held one becomes an enclosed compound site (7.10).

#### 2.2 State variables

The state variables in the model are split for convenience of presentation by entity: households, environment and enclosed compounds.

**Table S2.** Households (`Household_Agent`; values from `Code/model.py` at `b5a951f`)

| Variable (code) | Type and units | Static or dynamic | Initial value | Meaning |
|---|---|---|---|---|
| Herd size (`flock_head`) | integer; goats (all animals counted as goats) | dynamic, yearly | sum of ten draws of ⌊N(105, 15)⌋, one per family; a replacement inherits the failed household's herd plus ten draws of ⌊N(90, 15)⌋ | the household's main productive asset |
| Manpower (`manpower`) | integer; people | dynamic, yearly | max(35, ⌊herd / 20⌋) | the people available for herding, moving and building |
| Surplus (`surplus`) | real number; surplus units (a model unit with no real-world equivalent) | dynamic, yearly | 0; a replacement inherits the failed household's surplus | accumulated wealth, drawn on in lean years and spent on enclosed compounds |
| Main camp (`pos`) | grid cell, (x, y) integers | dynamic, drawn each year | drawn on the shared suitability surface alone at Year 0 | where the household camps this year |
| Last camp (`last_camp`) | grid cell, (x, y) integers | dynamic | none until the first year ends | last year's main camp, kept to move the home-range centre |
| Home-range centre (`general_territory_center`) | (x, y) real numbers; grid cells | dynamic | the first camp | the centre of the area the household returns to; moved a tenth of the way towards each year's camp |
| Territory (`territory`) | set of grid cells, each (x, y) integers | dynamic, set each year | radius 25 around the camp at Year 0 | the cells within 20, 25 or 30 cells of the main camp, the radius larger where local suitability is low; the family camps lie inside it |
| Camp memory (`memory`) | list of (cell, (x, y) integers; local mean suitability, real number on the 0–10 scale; year, integer) | dynamic | the Year-0 main and family camps | past main and family camps; each entry is forgotten at random, the more likely the older it is |
| Enclosure memory (`enc_memory`) | list of (cell, (x, y) integers; year, integer) | dynamic | empty | the enclosed compounds the household has built or reused |
| Prosperity index (`prosperity_index`) | real number; dimensionless | derived, each year | none | surplus per worker × Q; gates enclosed compound building and reuse |
| Environmental quality, Q (`env_quality`) | real number; dimensionless | derived, each year | none | mean shared suitability within 20 cells of the camp ÷ 10 |
| Personal suitability surface (`own_suitability_raster`, `home_memory_bonus`) | 318 × 280 grid of real numbers; suitability scale | derived, rebuilt each year | none | the shared surface plus the household's home-range, camp-memory and territory bonuses; the household draws its camps from it |

**Table S3.** Environment: global variables (`NomadModel`)

| Variable (code) | Type and units | Static or dynamic | Meaning |
|---|---|---|---|
| Year (`year`) | integer; years | dynamic | the current year, counted from 0; a run lasts 75 years |
| Rainfall order (`inds`) | list of integers; indices of the rainfall years | static within a run | the order of the 75 rainfall years of the yearly stack, shuffled once per run so that each is used once; some observed years are included in the stack more than once (6) |
| Suitability weights (`weights`) | seven real numbers summing to 1; dimensionless | static | the weights of the seven variables in the composite, and the only parameters fitted in the calibration |
| Territories this year (`territories`) | list of sets of grid cells, each (x, y) integers | dynamic, reset each year | the territories already set this year, which later households avoid overlapping |
| Enclosed compound events (`enclosures`) | list of (cell, (x, y) integers; year, integer; household) | dynamic | every build and reuse so far; this list is the state of the enclosed compounds |
| Waiting replacements (`scheduled_new_agents`) | list of (herd, integer goats; surplus, real number in surplus units) | dynamic | the herd and surplus of households that failed this year, handed to their replacements at the start of the next |

**Table S4.** Environment: grid variables (318 × 280 cells)

| Variable (code) | Type and scale | Static or dynamic | Meaning |
|---|---|---|---|
| Corridor proximity (`kb_suitability_raster`) | real number, 0–10 | static | walking-time cost-distance to the least-cost route between Tell el-Qudeirat and the Faynan copper district (2.1) |
| Permanent water (`pw_suitability_raster`) | real number, 0–10 | static | walking-time cost-distance to springs and wells (2.1) |
| Mean annual rainfall (`rain_suitability_raster`) | real number, 0–10 | static | the long-term mean, interpolated from IMS station records (2.1) |
| Slope (`slp_suitability_raster`) | real number, 0–10 | static | from the ALOS PALSAR DEM; where it is below 1 the composite is set to 0 (2.1) |
| Current-year rainfall (`YrainFuzzyMember_calc`) | real number, 0–10 | yearly | the rainfall of the year in turn |
| Resource exhaustion (`yi_hu_stressed_z`, kept as `stress_ras`) | real number, 0–10 | yearly | the occupation history smoothed over a 20-cell radius and rescaled: 10 where the surroundings are unused, falling to 0 where they are heavily used |
| Reuse potential (`return_ras`) | real number, 0 upwards, no upper bound | yearly | the occupation history × 5, cell by cell |
| Shared suitability (`suitability_raster`) | real number, 0–10, higher only where reuse potential is high | yearly, and lowered within the year around each camp | the weighted sum of the seven variables, set to 0 on slopes too steep for camping and outside the Negev Highlands outline |
| Occupation history (`return_raster`) | real number, 0 upwards | yearly | halved each year, with last year's occupation added (cells at 2 or more weighted × 1.5) |
| Occupation this year (`target_raster`) | real number, 0 upwards | within the year, reset each year | +0.5 per main camp, +0.25 per family camp, +1 per enclosed compound reuse, +(1 + 2 × prosperity index) per new enclosed compound |
| Pasture (`veg_ras`) and grazable pasture (`veg_map`) | real number, 0–10 | yearly | the year's pasture, and the same reduced where resources are exhausted |
| Cultivable land (`ag_ras`) | real number, 0–10 | yearly | the year's cultivable land |
| Negev Highlands outline (`ext_raster`) | integer, 0 or 1 | static | suitability is 0 outside it |
| Placement area (`place_raster`) | integer, 0 or 1 | static | where camps may be placed; the band between it and the outline is the buffer |

**Table S5.** Enclosed compounds (records in `enclosures`)

| Variable | Type and units | Static or dynamic | Meaning |
|---|---|---|---|
| Location | grid cell, (x, y) integers | static once built | the cell the enclosed compound occupies |
| History of use | list of (year, integer; household) | dynamic | one entry per build or reuse at that cell |
| Time since last use | integer; years | derived | sets whether a household may reuse it: its own within 35 years, others' within 25 (7.8) |

#### 2.3 Scales

The model's space is a discrete grid of 318 × 280 square cells, each 250 × 250 m, covering 79.5 km from north to south and 70 km from east to west. All spatial data share the Israel Transverse Mercator projection (EPSG:2039), consistent with the sites database (Lubel, 2026) and with the spatial analysis (Lubel and Davidovich, in press). The cell size balances computational cost against two spatial limits. The positional error of survey coordinates can be roughly 100–500 m, as most were taken by hand (Sion, 2014; Davidovich, 2014). Moreover, the remains of a site can often extend over some 400 m (e.g. Rothenberg, 1967; Bruins et al., 2012). A finer cell size would therefore suggest more precise site locations than the recorded coordinates and their own spread represent.

The modelled area follows the natural topographic limits of the Negev Highlands, except in the west, where the placement area is cut at the modern Israel–Egypt border for lack of comparable environmental data (1.2). The Negev Highlands outline (3,251 km²) bounds the suitable landscape, and the placement area (2,347 km²) confines camps to the Israeli part. Space is bounded, not toroidal (Lake, 2020). The band between the masks acts as a buffer: degradation and resource availability are computed across it, but no camp is placed in it, which is meant to keep the region's edge from leaving an artefact in the simulated record. At this scale, the households' working distances of 5–7.5 km for territories and 5 km for Q and the enclosed compound search tie each decision to a local neighbourhood, while the pattern the model is judged on is regional (1.2).

Time advances in annual steps; each step is one episode of occupation in the Negev Highlands, in which every household sets a main camp and its family camps. The model does not specify where a move begins (the Arabah, the previous camp or elsewhere). One move a year simplifies an unknown and diverse rhythm of movement. Annual steps are fine enough to simulate the decisions hypothesized to generate the record, and a finer resolution would add uncertainty and computational cost without need (KISS; Romanowska et al., 2021). The order of the processes within a year is given in section 3.

A run lasts 75 steps (Years 0–74), and each step uses one of the 75 rainfall years of the yearly stack, drawn in a random order so that each is used once (2.2); some observed years are included in the stack more than once (6). Seventy-five years is the minimum duration attributed to the Iron Age IIA activity under the low chronology (Boaretto et al., 2010; Finkelstein and Piasetzky, 2011), although radiocarbon dates suggest it persisted considerably longer (Bruins and van der Plicht, 2007; Mamalya and Erickson-Gini, 2019). The minimal span is a deliberate choice: if the palimpsest can emerge within the shortest span the record allows, a longer duration is expected to reinforce it.

### 3. Process overview and scheduling

#### 3.1 Schedule

Each simulated year runs four phases in a fixed order: an environment update, the placement of the households' camps, the households' economy, and bookkeeping. The households run placement and economy phases as two separate passes, so every household places its camps before any household updates its herd. Each pass takes the households in a random order, drawn anew for every pass and every year from the run's seeded random number generator (4.9).

1. **Environment update phase** (the model, once a year)
   1. Each household's main camp is kept as its last camp, and all households leave the grid.
   2. The list of this year's territories is emptied.
   3. Last year's occupation is added to the occupation history, from which reuse potential and resource exhaustion are recomputed (7.2).
   4. The next rainfall year in the run's order is read, and the shared suitability is recomputed from the seven weighted variables (7.1).
   5. The year's pasture and cultivable land are read, and grazable pasture is pasture reduced where resources are exhausted (7.6).
   6. This year's occupation is set to zero.
   7. Each household that failed in the previous year is replaced by a new one, which inherits its herd and surplus (7.9). Replacements place their camps in the same year.
2. **Placement phase** (each household once, in random order)
   1. The household forgets part of its camp memory at random, older entries being more likely to go, and moves its home-range centre a tenth of the way towards last year's camp (7.3).
   2. It draws its main camp from its personal suitability surface, and draws again if the area around the camp is crowded by the territories already set this year or too poor (7.4).
   3. It sets its territory around the main camp, and the territory joins this year's list (7.4).
   4. It draws nine family camps inside the territory, one after another, and each lowers the shared suitability around it (7.4, 7.5).
   5. Its main camp lowers the shared suitability across the territory (7.5).
   6. The main camp and the family camps enter the household's camp memory and this year's occupation raster.
3. **Economy phase** (each household once, in a new random order)
   1. The household updates its herd from the grazable pasture and the resource exhaustion in its territory (7.6).
   2. It calculates its surplus from culling and herd products, less consumption and the decay of stored surplus (7.7).
   3. It computes the environmental quality around its camp (Q) and its prosperity index (7.8).
   4. From Year 4, the fifth year of a run, a household that is prosperous enough reuses a recent enclosed compound nearby or builds a new one, either of which enters this year's occupation raster (7.8).
   5. If its surplus runs short, the household sells animals. If it still fails, it leaves the grid and the schedule at once, and its herd and surplus are kept for its replacement (7.9).
   6. A household with ample surplus and a small herd buys livestock (7.7).
   7. Its manpower changes at random, and its stored surplus decays (7.7).
4. **Bookkeeping phase** (the model, once a year): this year's occupation raster is stored, the year advances by one, and the households' state is recorded (4.11).

Year 0 differs. Its environment and placement are part of initialisation (5), where the households place in the order they were created; Year 0 then runs the economy and bookkeeping. Years 1 to 74 run all four phases, and the run ends after the bookkeeping of Year 74, with no further environment update.

Both placement and economy phases update shared variables asynchronously. In the placement phase, each household lowers the shared suitability and claims its territory as it sets its camps, so later households draw from a lowered suitability surface and avoid other, already placed, households' territories. In the economy phase, each enclosed compound build or reuse is recorded at once, and an enclosed compound another household occupies this year cannot be reused (7.8). Pasture, resource exhaustion and suitability stay fixed during the economy phase. The suitability lowered around camps is recomputed at the next environment update; occupation carries forward only through the occupation history (7.2).

#### 3.2 Rationale for the processes

The yearly environment update represents the variability of rainfall in the Negev Highlands. Annual rainfall in the region ranges from roughly 30 to 160 mm (Armon et al., 2019), and both its spatial and its interannual variability are high (Avni et al., 2019). This variability, more than the long-term average, is hypothesized to be one of the drivers behind the short-term movement at the base of the palimpsest hypothesis (Lubel and Davidovich, in press). Rainfall governs pasture and short-lived cultivation, both exploited opportunistically by mobile groups for subsistence needs (Rosen, 2017). Each year's rainfall therefore offers a different spread of pasture and cultivable land, while the permanent variables hold the region's stable environment constant (2.1). To ensure that the rainfall years are realistic, we use modern rainfall years, on the assumption that the Iron Age IIA climate was similar to the present (Goldsmith et al., 2023; Langgut and Finkelstein, 2023).

The yearly choice of a main camp represents a household's seasonal return to the Negev Highlands, or its relocation within the region (2.3). Under the palimpsest hypothesis, the record accumulated from such repeated short-term occupations, and the yearly re-selection of camps is therefore hypothesized to be the process that generates the record's spatial pattern (Lubel and Davidovich, in press). Each household chooses on the year's shared suitability, adjusted by its own experience (7.3). The choice itself is probabilistic: more suitable cells are likelier to be chosen, but not certain to be. To represent the coordination between neighbouring households, a household rejects a candidate camp in an area crowded by the territories already set that year (7.4, 7.11), or if the area's shared suitability is too poor to support it (7.4). Over a run, favourable cells are expected to be revisited in many years, consecutive or not, and to accumulate dense remains, while unattractive cells, used only occasionally, will accumulate sparse traces only.

The territory represents the area a household's herds range over during the year's occupation, and the dispersal of the family camps within it represents the household's presence spread across that area rather than fixed at one point. Setting a loose territory around the main camp reflects the kin-based territorial behaviour common among pastoral nomadic groups (Salzman, 2004). The territory widens where local suitability is low, so that a household ranges more widely when resources are thin (7.4), and its cells set the pasture on which the herd depends (7.6). Under the palimpsest hypothesis, the other sites record the frequent, short-lived repositioning of small social units such as nuclear families (Ben-Yosef, 2026; Lubel and Davidovich, in press). The family camps scattered around each main camp are therefore expected to produce the clustering of sites at short distances found in the record (1.2).

Degradation around camps represents the depletion of a camp's surroundings by grazing, trampling and the gathering of wood and water. Overgrazing in particular can exhaust the vegetation of such an arid environment, which then recovers only slowly (compare Boles et al., 2019; Meroz et al., 2023). The model therefore lowers the shared suitability around each main and family camp as soon as it is placed, most at the camp and less with distance from it (7.5). Households placed later in the same year thus face an already degraded landscape, so that the coordination between neighbours also arises through environmental limitation. To represent the slow recovery, each year's occupation also enters the occupation history, in which recent years weigh more than earlier ones and whose effect fades over several years (7.2). This shifting patchwork of depleted and recovered locations is hypothesized to be one of the temporal mechanisms at the core of the palimpsest hypothesis. Both functions are deliberately simple, as full ecological models lie beyond the scope of this work.

Camp memory and attachment to a home range represent the experience a household brings to its yearly choice. Spatial inertia is widely reported in pastoral systems, where a group's camps recur on the same ground, or close to it, from one year to the next (Avni, 1996; Galilee et al., 2013; Hammer, 2014; Meraiot et al., 2021). To represent it, each household's suitability carries a pull towards the general area of its past activity and towards last year's territory (7.3). Its memory of individual camps draws it back to those that were good in the year of occupation and away from poor ones. As memories get older they fade and have a higher probability of being forgotten (7.3). Past occupation also raises the reuse potential of each used cell, as each visit is assumed to add to the built infrastructure there, above all at enclosed compounds (7.2). Under the palimpsest hypothesis, the density of sites reflects repeated, largely seasonal occupations, with favoured places revisited across generations (Lubel and Davidovich, in press). These attachments are therefore expected to concentrate the households' occupation over a run, while degradation (7.5) works against them.

The herd and surplus represent the household's economic assets, which link the quality of its environment to what it can invest (in the simplified model, by building). Subsistence is taken to have been multi-resourced nomadism (compare Salzman, 2004; Rosen, 2017), relying primarily on pastoralism, copper manufacture and trade, and opportunistic agriculture. The herd therefore grows or contracts with the pasture in the household's territory (7.6), and cultivable land in the territory lowers the household's reliance on livestock, as in models of similar systems (compare Rosen and Finkelstein, 1992; Günther et al., 2021). Surplus represents the stored wealth a household accumulates beyond its subsistence needs and livestock, held as an abstract quantity rather than in any one commodity (7.7). It stands for the household's liquid resources, although in the model it is drawn from the herd alone. Because the model covers only the Negev Highlands part of the system, activities outside the region, such as copper production and trade, are not simulated; they are assumed instead to lower the herd a household needs (compare Rosen and Finkelstein, 1992) (7.7). A household draws on its surplus to build and maintain enclosed compounds and to weather poor years (7.8, 7.9). In the model, the enclosed compounds are built from accumulated household surplus, a simplification that lets their number emerge from the households' prosperity rather than be set as a parameter (2.1). To represent the difficulty of storage and the social pressure to redistribute, surplus decays each year and large holdings are capped (7.7).

Building or reusing an enclosed compound represents a household's investment of its surplus in communal infrastructure (2.1). Building is therefore treated as a non-essential investment: a household commits part of its surplus only when it is both prosperous enough to spare the resources and in an area attractive enough to be worth anchoring to, two conditions joined in a single prosperity index (7.8). A household becomes eligible only from the fifth year of a run, when it has had time to accumulate surplus and attach to a territory. A prosperous household first looks for an existing, unoccupied enclosed compound to reuse, its own before those of others, since reuse costs far less than raising a new one (7.8). Under the palimpsest hypothesis, the enclosed compounds were probably reoccupied and reused over longer intervals than the other sites (Ben-Yosef, 2026; Lubel and Davidovich, in press). Because each build or reuse weighs heavily in the occupation history, a standing enclosed compound is expected to become a lasting focus of activity in its surroundings (7.2). The thresholds of this process were set during model construction as plausible working values; they stand in for a process the archaeological record cannot specify and are deliberately kept simple (7.11).

Crisis and replacement represent how households weather, and sometimes fail to weather, times of shortage. A run of poor years can empty a household's reserve faster than it is refilled: the pasture contracts and the herd stops growing, while consumption and storage losses continue (7.6, 7.7). When its surplus falls below a tentative floor, beneath which a household can no longer sustain itself within the model's simplified system, it sells animals at a lower return than in a normal year, reflecting a sale under pressure (7.9). In easier times the reverse occurs, as a secure household with a small herd converts part of its surplus back into livestock (7.7). A household that still cannot meet its needs fails and is replaced before the next year's placement by a new one, which inherits its remaining herd and surplus; this represents, in a very simplified way, the remnants of an expired household seeding a new one (7.9). Replacement is one-for-one, keeping the population constant (2.1). Turnover may therefore be uneven over a run, and can cluster after runs of poor years that push several households into crisis at once.

Like all models, this one is a simplified representation of the real-world system (Romanowska et al., 2021), and some processes are left out. The model does not represent the demography of the households or the internal tensions within them, although these surely influenced where groups camped and how clustered they chose to be. Demography is represented very simply, by random changes in each household's manpower, only to introduce some variation into the system (7.7). Other processes are simplified rather than left out, for the reasons given above or in earlier sections: movement within the year is reduced to one move (2.3), the population is held constant (2.1), the climate is taken to be similar to the present, environmental change follows simple functions rather than full ecological models, and activities outside the Negev Highlands only lower the herd a household needs.

#### 3.3 Rationale for the schedule

The phases run in the order in which each depends on the last. The environment is updated first, so all households choose their camps on the current year's conditions (7.1, 7.2), and failed households are replaced before placement (2.1, 7.9). Placement precedes the economy phase, as each household's placement degrades the environment, and the herd grows on this year's settings (7.6). The enclosed compound decision follows the surplus update, and its environmental quality (Q) is read only after all camps are placed, so it does not depend on the household's position in the economy order (7.8). Both passes update shared variables asynchronously (3.1): early households face a less degraded surface and fewer territories, and the first to reach an unoccupied enclosed compound reuses it. We therefore randomise the order of the households for every pass and every year (Grimm et al., 2020). The longer-term effect of degradation passes through the yearly occupation history (7.2, 7.5).

## Design concepts

### 4.1 Basic principles

The model is of the hypothesis-testing type (following Lake, 2014) and tests the plausibility of the palimpsest hypothesis (1.1). The short-term movement, characteristic of pastoral mobility, from which the palimpsest emerges lies below the resolution of radiocarbon and ceramic dating (Cribb, 1991; Hammer, 2025). ABM suits a test of this hypothesis, as a regional record emerging from the yearly decisions of individual households is hypothesized, taking advantage of the method's focus on individuals (Lake, 2015; Romanowska et al., 2021). The model results are evaluated by a pattern-oriented approach (POM; Grimm et al., 2005), using two patterns (1.2). The model's basic principles are given and are not tested, as it tests only whether the processes they describe can generate patterns similar to the record's.

The households' behavioural rules rest on existing ethnographic and archaeological descriptions of pastoral nomadism, cited with each process in 3.2. The rules are general, simplified and tentative: they are meant to be broadly consistent with the palimpsest hypothesis, and do not aspire to replicate exactly how the Iron Age IIA population behaved. Several rules rest on the concept of carrying capacity, defined as 'the population that a given area can support' (Hartvigsen, 2013; on its complicated use in archaeology see e.g. Glassow, 1978; Caple and Løvschal, 2025). The model uses carrying capacity in a generalised sense. The suitability of each cell combines permanent and dynamic variables (2.1, 7.1, 7.2). Households weigh these factors through one weighted suitability score. The weights are calibrated, as the balance between the factors is not assumed, and estimating that balance, which represents households' priorities, is the model's secondary purpose (1.1, 7.1). Carrying capacity also sets the number of households, the rejection of camps whose surroundings are too poor, and the herd a territory can support (2.1, 7.4, 7.6). The number of households and the herd size capacity are derived from Rosen and Finkelstein (1992; following Seligman et al., 1962) with adaptations (2.1, 7.6).

### 4.2 Emergence

The model has two emergent patterns - regional distribution of sites and ratio of enclosed compounds to other sites (1.2), which are used to evaluate the model's performance. Both accumulate from the households' yearly decisions over a run. The distribution of sites emerges from households' camp choices each year (7.1–7.5). The enclosed compounds to other sites ratio (ec-os ratio) emerges from households' economy (7.6–7.8). Both patterns also depend on the occupation history, the record of the households' past use of the land (7.2).

The translation of the simulated record into sites is imposed by an observation rule: a cell becomes a site once its accumulated occupation reaches a threshold, and every cell that held an enclosed compound becomes an enclosed compound site (4.11, 7.10).

### 4.3 Adaptation

Households make the adaptive decisions below each year (Table S6). Choices among locations are direct objective-seeking: each candidate is scored by an objective measure and drawn at random, with a probability that rises with its score (4.4). The other decisions are indirect objective-seeking: they follow threshold rules assumed to convey success.

**Table S6.** Households' adaptive decisions.

| Decision | Alternatives | Inputs | How it is made |
|---|---|---|---|
| Main camp location | The cells of the placement raster (2.2) | The personal suitability surface (7.3): shared suitability adjusted by the household's own past experience; this year's territories; local capacity (7.4) | Weighted random draw by the objective measure (4.4); an overcrowded or poor area is rejected by thresholds. |
| Territory size | Three radii | The suitability around the main camp  | Threshold rule: territory widens as suitability is lower (7.4) |
| Family camps location | The cells of the household territory | The household personal suitability surface (7.4, 7.5) | Weighted random draw by the objective measure (4.4) |
| Use an enclosed compound | Reuse, build, or neither | Prosperity index, manpower, surplus and year; whether a recent unoccupied enclosed compound is nearby | Threshold rules; build only if none is available to reuse (7.8) |
| Which enclosed compound to reuse | The recent unoccupied enclosed compounds nearby | Time since last use, ownership, and the pasture and cultivable land at each | Weighted random draw by the objective measure (4.4, 7.8) |
| Where to build a new enclosed compound  | Earlier enclosed compounds in the territory, and cells of the territory more suitable than the camp's surroundings | Suitability, pasture and cultivable land; the age and ownership of earlier enclosed compounds | Weighted random draw by the objective measure (4.4, 7.8) |
| Herd size | Cull, sell, buy, or keep | The herd size needed, surplus and herd size (7.7, 7.9) | Threshold rules |

### 4.4 Objectives

Camp choice is direct objective-seeking. Its objective measure is the personal suitability score of each cell, which estimates how productive the cell and its surroundings would be for the household, given the shared environment and the household's own experience (7.3). The household draws its main and family camps at random in proportion to the cube of this score, so more productive cells are likelier, but not certain, to be chosen (7.4). The choice of which enclosed compound to reuse, or of a site for a new one, scores its candidates in the same way (7.8). The other decisions follow threshold rules on the household's current state, such as the prosperity index, and use no objective measure (4.3).

### 4.5 Learning

Learning is not implemented, as the rules by which households decide do not change over a run (Grimm et al., 2020). A household's experience enters its decisions through its camp memory and home-range attachment, which adjust its personal suitability score, the objective measure of camp choice (4.4, 7.3).

### 4.6 Prediction

Households make no explicit predictions, they estimate neither future conditions nor the consequences of their decisions. Camp choice rests on an implicit prediction, that a cell's current suitability and the household's past experience of it indicate how productive it will be during the year's occupation (4.4, 7.3). This is a simple way to produce plausible camp choices; the model does not aim to represent how households forecast the consequences of these decisions.

### 4.7 Sensing

Households know their own state exactly (2.2) and sense their environment and other households as listed below (Table S7). Sensed values are known exactly, with no noise. A household's better knowledge of areas it had previously used, and its experience in them, enter through its personal suitability score, which adjusts the shared suitability around its home range, last year's territory and past camps (7.3). This assumes that households knew well the region they return to year after year (e.g. Avni, 1996; Galilee et al., 2013; Hammer, 2014; Meraiot et al., 2021).

**Table S7.** What households sense.

| What is sensed | Range | Used for |
|---|---|---|
| Shared suitability, adjusted into the personal suitability score by the household's knowledge and experience | Every cell of the placement area | Main camp location (7.4) |
| Other households' territories and camps set this year; the area's suitability | 20 cells around a candidate camp | Rejecting an overcrowded or poor area (7.4) |
| Mean shared suitability | 20 cells around the camp | Territory size; Q (7.4, 7.8) |
| Personal suitability score | The territory | Family camps location (7.4) |
| Pasture, resource exhaustion and cultivable land | The territory | Herd size and surplus (7.6, 7.7) |
| Mean suitability around a camp, after it is placed | 5 cells around a family camp; the territory for the main camp | Camp memory (7.3) |
| Enclosed compounds: age, ownership, occupation this year; pasture, cultivable land and suitability at each site | 20 cells around the camp (reuse); the territory (build) | Which enclosed compound to reuse; where to build a new one (7.8) |

### 4.8 Interaction

Households interact only through shared resources; they never act on one another directly and do not communicate (Table S8). Coordination between neighbouring households is thus represented through the environment (3.2).

**Table S8.** Interactions between households.

| Interaction | Through | Range | Who with whom |
|---|---|---|---|
| Degradation | The shared suitability, lowered around each camp as it is placed (7.5) | Around each camp; the rest of the year | Each household with those placed after it that year |
| Crowding | The territories and camps already set that year (7.4) | 20 cells around a candidate camp; the year | Each household with those placed before it that year |
| Resource exhaustion | Resource exhaustion around the cells used by all households, from past camps and enclosed compound events (7.2) | 20 cells around each used cell; fading over the following years | All households, across years |
| Reuse of places | Reuse potential, which draws every household to cells any household has used, above all enclosed compounds (7.2); and the reuse of another household's recent enclosed compound, unless another household occupies it that year (7.8) | Each used cell, fading over the following years; enclosed compounds within 20 cells of the camp | Households using the same places, across years |

### 4.9 Stochasticity

Random draws are used to introduce variation, between households or from year to year, whose causes are not modelled explicitly, and ensure no household is favoured (Table S9). Probabilities and ranges of variation are assumed.

**Table S9.** Random draws.

| Process | What is drawn | Why |
|---|---|---|
| Rainfall years (3.2) | The order of the 75 rainfall years of the yearly stack, once per run; each is used once (6) | Interannual variation in rainfall (3.2) |
| Household order (3.3) | The order of the households, anew for each pass and every year | To ensure no household gains from its place in the order (3.3) |
| Herds of new households (5, 7.9) | Each initial household's herd, as the sum of one draw per nuclear family | To introduce variability to the households' herd dynamics |
| Camp memory (7.3) | Whether each camp older than 15 years is forgotten, more likely the older it is | Imperfect memory of past camps, without representing how forgetting works |
| Camp locations (7.4) | The main camp and the nine family camps, each drawn at random, weighted by its personal suitability score (7.4), every year from Year 0 | Better cells are more likely to be selected, though not certain; the draw stands for household considerations which are not modelled or are unknown |
| Herd growth and decline (7.6) | A random factor on the year's rate of growth or decline | Variation in herd demography from causes which are not modelled |
| Enclosed compound choice (7.8) | Which enclosed compound to reuse, or where to build a new one: each candidate's score is varied at random and one is drawn in proportion to its score; also whether new cells are considered at all | As for camp locations |
| Manpower (7.7) | Random gains and losses each year | Variation in household size, the model's only representation of demography (3.2) |
| Random numbers (5) | All of the above, from random number generators derived from one seed per run | To make each run reproducible from its seed |

### 4.10 Collectives

The model has no collectives.

### 4.11 Observation

The key output of a run is a simulated record of sites, as both patterns are regional (1.2). Each year's occupation raster (2.2) is stored in the bookkeeping phase (3.1), and at the end of the run the stored rasters are summed and translated into sites by an observation rule (4.2, 7.10). The two patterns are measured on the simulated record as on the observed one (1.2).

To check the households' dynamics, each household's manpower, herd, surplus, prosperity index, position, enclosed compounds and the environmental quality around its camp (Q) (2.2) are recorded at initialisation and in every bookkeeping phase.

## Details

### 5. Initialization

Each run is initialised from a single seed, from which all its random number generators are derived (4.9). The sensitivity analysis also varies the number of households. The model is spatially explicit, built from actual data from the Negev Highlands: four permanent variables and two masks (Table S10). These variables are separated from the yearly variables, which are input data (6), and from the dynamic variables, computed during the run (7.2), only for technical reasons. The order of the rainfall years of the yearly stack (6) is drawn at the start of the run, and Year 0 uses the first of them (4.9). The run starts from an unoccupied landscape.

**Table S10.** The permanent variables and masks that create the model world. The variables were rescaled to the 0–10 suitability scale by fuzzy membership functions in ArcGIS Pro (Fusco and de Runz, 2020).

| Variable | Source | Processing | Rescaling to 0–10 |
|---|---|---|---|
| Tell el-Qudeirat–Faynan corridor | Locations of Tell el-Qudeirat and the Faynan copper district | Walking-time cost-distance to the least-cost route between them, by Tobler's hiking function (Tobler, 1993; Herzog, 2020) | Decreasing fuzzy function; midpoint 4 h walking, spread 1 |
| Permanent water | Springs and wells, from topographic maps and other sources. Man-made sources, such as cisterns, are left out, as it is unknown which of them date to the Iron Age and which are later | Walking-time cost-distance, by Tobler's hiking function | Decreasing fuzzy function; midpoint 3 h walking, spread 1 |
| Mean annual rainfall | IMS station records | Inverse distance weighting (IDW); less reliable far from any station | Linear, 0 to 100 mm |
| Slope | JAXA ALOS PALSAR DEM, 12.5 m | Slope in degrees | Decreasing fuzzy function; midpoint 15°, spread 3. Cells below 1 (very steep ground, such as cliffs) are set to 0 in the composite (7.1) |
| Outline (`ext_raster`) | The natural topographic limits of the Negev Highlands, cut at the Israel–Egypt border | Binary mask, about 3,251 km², buffer included; suitability is 0 outside it | — |
| Placement area (`place_raster`) | The Israeli Negev Highlands | Binary mask, about 2,347 km², leaving out the Egyptian side and the eastern lowlands; camps are placed only inside it | — |

Nine households are created at the start of each run (2.1). Each household's herd H, in goats, is the sum of one random draw for each of its ten nuclear families, around a mean derived from Rosen and Finkelstein (1992) with adaptations (Eq. S1; 4.9). Its manpower M, in people, follows from the herd (Eq. S2). Its surplus starts at zero, and its camp memory, enclosed compound memory, territory and home-range centre are empty (2.2). Year 0's placement is part of initialisation (3.1). The households place one after another, in the order in which they were created. Each draws its main camp from the shared suitability alone, as it has no experience yet (7.3), and then sets its territory and nine family camps (7.4, 7.5).

$$H = \sum_{f=1}^{10} \lfloor X_f \rfloor, \quad X_f \sim N(105,\ 15^2) \qquad \text{(Eq. S1)}$$

$$M = \max\left(35,\ \lfloor H / 20 \rfloor\right) \qquad \text{(Eq. S2)}$$

### 6. Input data

The model is driven by one input, a yearly stack of three variables: the year's rainfall and, derived from it, pasture and cultivable land (Table S11; 2.1). The stack holds 75 rainfall years, one for each year of a run (2.3). Year 0 reads the first year in the run's random order at initialisation (5), and every later year reads the next in the environment update (3.1), so each of the 75 is used once (4.9). The variables were prepared by GIS processing in ArcGIS Pro before the model runs.

**Table S11.** The yearly variables that drive the model, on the 0–10 suitability scale as in Table S10.

| Variable | Source | Processing | Rescaling to 0–10 |
|---|---|---|---|
| Current-year rainfall (7.1) | IMS station records for the hydrological years (August–July) 1957/58 to 2020/21 with at least 20 stations reporting; some years are included more than once, to make up 75 | IDW, as for mean annual rainfall (Table S10) | Linear, 0 to 100 mm |
| Pasture (7.6, 7.7, 7.8) | Vegetation types (Danin, 1983; Ron et al., 2024) and the year's rainfall | Each cell's pastoral value, set by its vegetation type (0–10), multiplied by the year's rainfall and divided by 10 | None: the product is already on 0–10 |
| Cultivable land (7.7, 7.8) | Loess and Hatzeva Formation patches (Geological Survey of Israel); drainage basins from the JAXA ALOS PALSAR DEM | Basins by D8 flow accumulation. A patch is cultivable in a year when its basin's rainfall has a mean above 75 mm and a 25th percentile above 60 mm. Walking-time cost-distance to the cultivable patches, by Tobler's hiking function | Decreasing fuzzy function; midpoint 3 h walking, spread 1; the cells of a patch itself get 3.33, as camping on the patch is not ideal |

Opportunistic cultivation in the region relied on runoff from the slopes above the fields (Bruins, 2012; Garty et al., 2025). The model therefore reads the year's rainfall across the whole basin draining into each patch (Table S11). The two rainfall thresholds that mark a patch as cultivable are model-design choices, set around the drought level at which cultivation models treat the crop as failing (Garty et al., 2025); the other limitations are given in Table S10 and 3.2.

### 7. Submodels

#### 7.1 Suitability surface

The shared suitability S of each cell is the weighted sum of seven variables on 0–10 scale (four permanent variables (Table S10), current-year rainfall (Table S11), and resource exhaustion and reuse potential (7.2)). The sum is multiplied by two masks, which set S to 0 where slope suitability is below 1 or the cell lies outside the Negev Highlands outline (Table S10; Eq. S3). S therefore stays on the 0–10 scale, except where reuse potential, which has no upper bound, is high (2.2). The variables are added, as the simplest way to combine them (KISS), and are therefore all brought to the same scale. The weights are dimensionless and sum to 1. In the calibration, each weight was drawn as an integer from 0 to 7 and the seven were divided by their sum; the calibrated values are in 7.11. S is computed for Year 0 at initialisation (5) and again in each environment update (3.1); within the year it is lowered around each camp (7.5) and rebuilt at the next update.

$$S(x,y) = m_{slope}(x,y)\, m_{ext}(x,y) \sum_{i=1}^{7} W_i V_i(x,y), \qquad \sum_{i=1}^{7} W_i = 1 \qquad \text{(Eq. S3)}$$

where Vᵢ are the seven variables and Wᵢ their weights; m\_slope is 0 where slope suitability is below 1 and 1 elsewhere; m\_ext is 1 inside the Negev Highlands outline and 0 outside it.

#### 7.2 Occupation history

Each cell holds an occupation history A, the record of its past occupation. In each environment update (3.1), A is halved, representing slow recovery (3.2), and the occupation raster of the last year (Table S4) is added to it (Eq. S4). Cells whose occupation reached 2 or more in that year are weighted × 1.5, marking cells that have been heavily invested in, whether by repeated visits of households and their families or by the building of enclosed compounds. Two variables of the suitability surface (7.1) are derived from A. Reuse potential is A × 5, cell by cell (Eq. S5). Resource exhaustion, standing for long-term environmental degradation, smooths A over a circle of 20 cells (5 km) and rescales it from 10 down to 0 (Eq. S6). Reuse stays in its cell, as occupation adds to the infrastructure of that cell, while exhaustion spreads, as occupation degrades the cells around it as well. The factor of 5 and the limit of 2 in Eq. S6 were set by face validation in preliminary runs. At Year 0 the history is empty, so reuse potential is 0 and resource exhaustion 10 everywhere.

$$A_t(x,y) = 0.5\,A_{t-1}(x,y) + \begin{cases} 1.5\,O_{t-1}(x,y) & \text{if } O_{t-1}(x,y) \ge 2 \\ O_{t-1}(x,y) & \text{otherwise} \end{cases} \qquad \text{(Eq. S4)}$$

$$R_t(x,y) = 5\,A_t(x,y) \qquad \text{(Eq. S5)}$$

$$E_t(x,y) = 10 \cdot \min\!\left(1,\ \max\!\left(0,\ 1 - \tfrac{(K \ast A_t)(x,y)}{2}\right)\right) \qquad \text{(Eq. S6)}$$

where t is the year, O the occupation raster (Table S4), R reuse potential, E resource exhaustion, ∗ convolution, and K the smoothing kernel: each cell within 20 cells weighted 1/(d + 1)², d being its distance in cells, with the weights normalised to sum to 1.

#### 7.3 Memory and territorial attachment

A household's memory of past experiences is represented by a memory of past encampments (both the main camp and the families), a general sense of territorial home-range attachment, both factoring into the household's personal suitability surface. Encampments enter the household's camp memory as a record of the cell, its year and its quality q (the mean shared suitability around the camp after its own degradation; within the territory for a main camp, within 5 cells for a family camp). The quality is measured after the stay, as that is when the household's memory of the camp begins. Memories up to 15 years old are always kept; older ones may be forgotten, and the older a memory, the more likely it is to go (Table S9). The household's home-range centre is set by its first camp, and each year it moves a tenth of the way towards last year's main camp. Those two factor into the household's personal suitability surface, P (7.4), which is the shared suitability surface with three bonuses added once a year (Eq. S7):

1. a pull towards the home-range centre (Eq. S8);
2. the camp memory, in which a remembered camp of quality 5 or more raises its cell and a poorer one lowers it (Eq. S9; 5 is the middle of the 0–10 scale, so a camp above it counts as a good experience and one below it as a bad one);
3. a bonus around last year's territory (Eq. S10).

A poor camp can lower its cell by no more than a good camp can raise it. The sizes and ranges of the bonuses, the fading of memories with the square root of their age, and the 15-year limit are assumed.

$$P(x,y) = \max\!\big(0,\ S(x,y) + B(x,y) + M(x,y) + T(x,y)\big) \qquad \text{(Eq. S7)}$$

$$B(x,y) = 5\,\exp\!\left(-\frac{D(x,y)^2}{2 \cdot 50^2}\right) \qquad \text{(Eq. S8)}$$

$$M(x,y) = \sum_{\text{memories at } (x,y)} A, \qquad A = \begin{cases} 0.5\,q\,w & \text{if } q \ge 5 \\ -0.5\,w / \max(q,\,0.1) & \text{if } 0 < q < 5 \end{cases}, \qquad w = \frac{1}{\sqrt{t - t_c}} \qquad \text{(Eq. S9)}$$

$$T(x,y) = \begin{cases} 2.5/(d(x,y) + 1) & \text{if } d(x,y) \le 20 \\ 0 & \text{otherwise} \end{cases} \qquad \text{(Eq. S10)}$$

where S is the shared suitability (Eq. S3), B the home-range bonus, D the distance in cells from the home-range centre, d the distance in cells from last year's territory (0 inside it), M the memory term, the sum of the adjustments A of the camps remembered at a cell, w a memory's weight, q a remembered camp's quality and t\_c its year; t is the current year.

#### 7.4 Camp and territory placement

The placement represents a household's yearly choice of where to camp and of the area its herds range over during the occupation (3.2). The main camp is drawn from the household's personal suitability surface (7.3), each cell with a chance proportional to its value cubed (Eq. S11): better cells are much likelier to be chosen, but not certain to be. Camps are kept within the placement area and at least 20 cells from the edge of the grid, so that their surroundings fit inside it. A selected camp is rejected, and drawn again, if its surroundings within 20 cells are either:

1. crowded: 25% or more of their cells already lie in territories other households set this year;
2. too poor: the total suitability does not cover the household's needs, at 35 suitability units per person.

If no draw passes both tests in 100 tries, the household takes the least crowded candidate, preferring those that passed the second test. Its territory is the square around the main camp, reaching 20 cells to each side (41 × 41 cells) where the mean shared suitability within 20 cells is 5 or more, 25 cells where it is between 3.5 and 5, and 30 cells below 3.5, so that the household ranges more widely where resources are thin (3.2). Nine family camps are then drawn one after another from the territory, each cell with a chance proportional to the cube of its current shared suitability plus the household's home-range and memory bonuses and a bonus for lying in the territory (Eq. S12). A cell already chosen that year is lowered for the later draws. Each camp then degrades its surroundings (7.5). The exponent 3 was set by face validation in preliminary runs; the other values are assumed.

$$p_{\text{main}}(x,y) = \frac{P(x,y)^3}{\sum_{\text{placement area}} P^3} \qquad \text{(Eq. S11)}$$

$$p_{\text{family}}(x,y) = \frac{\max\!\big(0,\ S(x,y) + B(x,y) + M(x,y) + 2.5\big)^3}{\sum_{\text{territory}} \max(0,\ S + B + M + 2.5)^3} \qquad \text{(Eq. S12)}$$

where p is a cell's chance of being chosen, P the personal suitability surface (Eq. S7), S the shared suitability (Eq. S3), and B and M the home-range bonus and the memory term (Eqs. S8, S9).

#### 7.5 Within-year degradation

Within-year degradation represents the depletion of a camp's surroundings caused by the presence of its occupants during the year (3.2). Each camp lowers the shared suitability in a square window around it, most beside the camp and less with distance from it, while the camp cell itself loses a fixed amount (Eq. S13). To ensure every cell keeps a small value, suitability never drops below 0.0001. A main camp causes more degradation than a family camp, at its own cell (C = 0.9 against 0.5) and around it (I = 0.5 against 0.3), and over a larger area: its whole territory, the area its herds range over (7.4), against 11 cells around a family camp. The difference reflects that a household affects more ground than a single nuclear family; the values themselves are assumed, set in preliminary runs.

Each family camp degrades its surroundings as soon as it is drawn, so the household's later family camps face that loss. The main camp degrades its surroundings after all nine, as it stands for the activity of the main camp, central to the household's families. The lowered surface is read for the rest of the year by later camp draws and territory sizes (7.4), by the quality of each camp in memory (7.3) and by Q in the economy phase (7.7, 7.8). It lasts until the next environment update rebuilds the shared suitability (7.1); the multi-year effect of occupation runs through the occupation history (7.2).

$$S'(x,y) = \begin{cases} \max\!\big(S(x,y) - C,\ 0.0001\big) & \text{at the camp cell} \\ \max\!\Big(S(x,y) - \dfrac{I}{\delta(x,y) + 0.001},\ 0.0001\Big) & \text{if } |\Delta x|, |\Delta y| \le r \\ S(x,y) & \text{otherwise} \end{cases}, \qquad \delta(x,y) = \frac{|\Delta x| + |\Delta y|}{2} \qquad \text{(Eq. S13)}$$

where S and S′ are the shared suitability (Eq. S3) before and after the camp's degradation, Δx and Δy a cell's offsets from the camp in cells, δ half the Manhattan distance from the camp, r the window's half-width, I the degradation intensity around the camp and C the loss at the camp cell.

#### 7.6 Herd dynamics

Herd dynamics represents the yearly growth or decline of a household's livestock in accordance with its territory's pasture (3.2). The herd grazes the year's pasture, lowered where past occupation has exhausted resources (7.2), to no less than a tenth of it (grazable pasture; Eq. S14). The territory, the area the herds range over (7.4), sets the herd's carrying capacity, the number of goats its grazable pasture can sustain. Capacity is 1.125 goats per cell at medium pasture (5), adapted from Rosen and Finkelstein (1992) (4.1), and scales with the territory's size and mean grazable pasture (Eq. S15).

$$G(x,y) = V(x,y)\,\max\!\Big(0.1,\ 1.1 - \frac{1}{E(x,y)}\Big) \qquad \text{(Eq. S14)}$$

where V is the year's pasture (Table S11), E resource exhaustion (Eq. S6) and G grazable pasture; where E = 0, G = 0.1 V.

$$K = 1.125\, n\, \frac{\bar{G}}{5} \qquad \text{(Eq. S15)}$$

where K is carrying capacity in goats, n the number of cells in the territory and Ḡ their mean grazable pasture.

The herd grows when its territory's carrying capacity is larger than the herd by more than a tenth, declines when it falls more than a tenth short, and holds steady in between (Eq. S16). Growth rises with the margin of carrying capacity over the herd, until carrying capacity is twice the herd, and is at most 20% a year. Herds below 500 grow faster, as they are easier to manage, while growth slows as the herd grows and stops at 1,500, as very large herds are unwieldy. Growth never takes the herd beyond 1.2 times its territory's carrying capacity. Decline steepens with the shortfall, typically 10–30% a year and at most 30%, and is gentler for herds under 100. Heavily used ground slows growth and speeds decline, each by up to half, as the territory's resources are exhausted (7.2). A random factor varies each year's rate (Table S9). All values are assumed.

$$H' = \begin{cases} \big\lfloor H + \max\!\big(0,\ \min(gH,\ 1.2K - H)\big) \big\rfloor & \text{if } K/H > 1.1 \\ \lfloor H\,(1 - d) \rfloor & \text{if } K/H < 0.9 \\ H & \text{otherwise} \end{cases} \qquad \text{(Eq. S16)}$$

where H and H′ are the herd in goats before and after the update, and g and d the year's rates of growth and decline.

#### 7.7 Household economy

The household economy phase represents how a household turns its herd into surplus, the stored wealth it lives on and invests (3.2). A household needs a set number of goats per person, about half that of a purely pastoral economy (Dahl and Hjort, 1976; Rosen and Finkelstein, 1992), as it also has other economic occupations (such as copper trade) (3.2). Cultivable land in its territory lowers this need (3.2). The household keeps a working herd, a herd larger than its need, as a buffer against bad years, as pastoral households keep reserve herds beyond their subsistence herd (compare Dahl and Hjort, 1976). The working herd is larger still when the herd exceeds its territory's carrying capacity (7.6).

The herd yields surplus in two ways each year (Eq. S17). Most of the herd beyond the working herd is culled, each animal yielding surplus, and the culled animals are deducted from the herd. The herd left after culling yields surplus in secondary products such as milk and wool. Stored surplus loses part of its value each year, and the household consumes surplus in proportion to its manpower, and more when its surplus is abundant. Surplus never falls below zero and is capped in proportion to the household's manpower (3.2). Setting the main camp costs a small amount of surplus each year.

$$X = 0.8\,\max(0,\ H - W), \qquad Y = 0.35\,X + 0.15\,(H - X) \qquad \text{(Eq. S17)}$$

where H is the herd after its update (Eq. S16), W the working herd, X the number of animals culled and Y the year's surplus from culling and products, in surplus units.

Later in the economy phase (3.1), a household with ample surplus and a small herd spends part of its surplus on livestock, rebuilding its herd as the mirror image of a crisis sale (7.9). Its manpower changes at random each year: gains and losses are equally likely, with an extra chance of gain when its surplus is abundant. The population thus stays more or less stable and grows slightly in good times (3.2; Table S9). During the enclosed compound decision loop and the crisis test, to check that a household has sufficient manpower for its needs, part of the manpower is set aside for the yearly migration and for herding, the herders in proportion to the herd, and it rejoins the household afterwards (7.8, 7.9). Finally, stored surplus decays again, faster the larger the holding. The values are in Table S13; unless cited, they are assumed.

#### 7.8 Enclosed compound building and reuse

Building or reusing an enclosed compound represents a household's investment of its surplus in communal infrastructure (2.1, 3.2). The decision rests on the household's prosperity index, which joins its surplus per person with the environmental quality around its camp, Q, so a household must be both wealthy and in an attractive area (Eq. S18). Q is the mean shared suitability within 20 cells of the camp divided by 10. From Year 4 (3.2), a household whose prosperity index exceeds a threshold is eligible to reuse or build an enclosed compound.

$$\text{Prosperity} = \frac{\text{Surplus}}{2\,M}\, Q \qquad \text{(Eq. S18)}$$

where M is the household's full manpower, including the manpower set aside (7.7), and Q the environmental quality around its camp.

An eligible household first looks for an enclosed compound to reuse, since reuse costs far less than building a new one. It can do so only if it has enough free manpower (7.7) and enough surplus not to be driven into crisis (7.9). The search covers the area within 20 cells of its camp and skips any enclosed compound another household occupies this year. It begins with the household's own enclosed compounds, those it has used within the last few decades, which appeal to it most, as it has a connection to them. It then extends to enclosed compounds other households have used within a shorter span, which are a lesser choice. An enclosed compound used more recently, or with more pasture and cultivable land near it, is more likely to be chosen: the household picks one at random, weighted in this way. Reuse costs manpower and surplus, and most of the manpower returns to the household afterwards.

A household that finds nothing to reuse may build a new enclosed compound instead. Building is a larger investment: it requires a higher prosperity index and more free manpower and surplus than reuse, and it costs more. The household chooses the site within its territory. It prefers its own earlier enclosed compounds, of any age. It may also build on an enclosed compound of another household left unused for some time, as reuse after so long requires more resources. If these are poor sites, or by chance, it also considers new cells whose suitability, pasture and cultivable land are clearly better than those around its camp. As in reuse, it picks one site at random, the better sites being more likely. If it finds no site at all, it builds the enclosed compound at its camp, on the assumption that without a clearly better place there is no reason to move. A new enclosed compound adds more to the year's occupation raster than a reuse, the more so the more prosperous the household (Table S4), so it weighs heavily in the occupation history (7.2). The values are in Table S13; they are assumed or set by face validation in preliminary runs.

#### 7.9 Crisis and replacement

Crisis and replacement represent how a household weathers, or fails to weather, a run of poor years (3.2). A household enters a crisis if, after the enclosed compound decision, its surplus falls below a floor of 10 units. To refill its reserve, it can sell animals at 0.3 surplus units each. This price is below the 0.35 of orderly culling (7.7), as it stands for a sale under pressure (3.2). The household keeps a reserve herd of 18 animals per free person (7.7), but no more than 100, as 100 goats is a herd big enough for a household to work with in future years. It fails if, after the sale, its surplus is still zero or less, its herd is under 15 animals, or its free manpower is zero or less, so that it lacks the people for its chores. It then leaves the grid at once.

Its surplus and herd are kept for a successor, created at the next environment update (3.1), which stands for the failed household's remnants seeding a new one (3.2). The successor inherits the surplus and herd and adds a fresh herd, drawn as in Eq. S1 but around 90 goats per nuclear family. Its manpower follows from its herd as for a new household (Eq. S2). It places its camps that year like any other household, so the number of households stays constant (2.1). The values are assumed.

#### 7.10 Site classification

Site classification translates the simulated occupation into a record of sites comparable with the archaeological record (4.2, 4.11). It runs in two steps at the end of a run. First, each cell's yearly occupation rasters are summed over the 75 years, and a cell counts as a site once its sum reaches 0.6. Each year a main camp adds 0.5 to its cell and a family camp 0.25 (Table S4). A single visit falls below the threshold, as it is almost unidentifiable in the record; only a few repeated visits make a site. Above the threshold, a cell counts as a site however briefly or intensively it was used, as a site is recorded by the presence of stone-built structures. Second, every cell where an enclosed compound was built or reused becomes an enclosed compound site, whatever its sum. The two patterns are then measured on these sites as on the observed ones (1.2). The threshold was set by face validation in preliminary runs.

#### 7.11 Parameters

Table S12 gives the calibrated weights of the suitability surface (7.1), and Table S13 every fixed parameter, by submodel. Each weight was calibrated as an integer importance score from 0 to 7, with its normalised value entering the model (7.1). Unless a source is given, a value is assumed or set by face validation in preliminary runs (3.2).

**Table S12.** The calibrated weights of the suitability surface (7.1).

| Variable | Weight, integer (normalised) |
|---|---|
| Tell el-Qudeirat–Faynan corridor | 6 (0.30) |
| Permanent water | 1 (0.05) |
| Mean annual rainfall | 4 (0.20) |
| Slope | 0 (0) |
| Current-year rainfall | 0 (0) |
| Reuse potential | 7 (0.35) |
| Resource exhaustion | 2 (0.10) |

**Table S13.** The fixed parameters, by submodel.

| Parameter | Value | Source | Section |
|---|---|---|---|
| Number of households | 9 | Rosen and Finkelstein, 1992, with adaptations | 4.1, 5 |
| Herd of a new household | ten draws of ⌊N(105, 15²)⌋ goats, one per nuclear family | Rosen and Finkelstein, 1992, with adaptations | 5 (Eq. S1) |
| Manpower of a new household | max(35, ⌊herd / 20⌋) people | Assumed | 5 (Eq. S2) |
| Run length | 75 years | Low chronology (2.3) | 2.3 |
| Occupation history: yearly decay | halved each year | Assumed | 7.2 (Eq. S4) |
| Occupation history: heavily used cells | × 1.5 where the year's occupation reached 2 | Assumed | 7.2 (Eq. S4) |
| Reuse potential | 5 × occupation history | Face validation | 7.2 (Eq. S5) |
| Resource exhaustion | smoothed over 20 cells; falls to 0 at a smoothed history of 2 | Face validation (the limit of 2) | 7.2 (Eq. S6) |
| Memory kept | always up to 15 years; older ones forgotten at random | Assumed | 7.3 |
| Home-range centre | moves a tenth of the way to last year's camp each year | Assumed | 7.3 |
| Home-range bonus | 5, falling with distance from the centre (σ = 50 cells) | Assumed | 7.3 (Eq. S8) |
| Camp memory | good above a quality of 5; weight 0.5, fading with the square root of age | Assumed | 7.3 (Eq. S9) |
| Bonus around last year's territory | 2.5 / (distance + 1), within 20 cells | Assumed | 7.3 (Eq. S10) |
| Camp draw exponent | 3 | Face validation | 7.4 (Eq. S11) |
| Crowded area | 25% or more of the 20 cells around a candidate in other territories | Assumed | 7.4 |
| Too poor an area | total suitability within 20 cells below 35 units per person, plus 1 per other main camp within 20 cells | Assumed | 7.4 |
| Territory radius | 20, 25 or 30 cells, at a mean suitability of 5 or more, 3.5–5, or below 3.5 | Assumed | 7.4 |
| Family camps | 9 per household, with a bonus of 2.5 inside the territory | Assumed | 7.4 (Eq. S12) |
| Degradation, main camp | over the territory; intensity 0.5; camp cell 0.9 | Assumed | 7.5 (Eq. S13) |
| Degradation, family camp | within 11 cells; intensity 0.3; camp cell 0.5 | Assumed | 7.5 (Eq. S13) |
| Suitability floor | 0.0001 | Assumed | 7.5 (Eq. S13) |
| Grazable pasture | at least a tenth of the year's pasture | Assumed | 7.6 (Eq. S14) |
| Carrying capacity | 1.125 goats per cell at medium pasture (5) | Rosen and Finkelstein, 1992, with adaptations | 7.6 (Eq. S15) |
| Herd growth and decline | growth above 1.1 × the herd, decline below 0.9 × the herd | Assumed | 7.6 (Eq. S16) |
| Herd growth rate | at most 20% a year; faster below 500 goats; stops at 1,500; random factor 0.7–1.3; never above 1.2 × carrying capacity | Assumed | 7.6 |
| Herd decline rate | at most 30% a year, typically 10–30%; gentler below 100 goats; random factor 0.8–1.2 | Assumed | 7.6 |
| Livestock needed per person | 18 goats, about half the 37 of a purely pastoral economy | Dahl and Hjort, 1976; Rosen and Finkelstein, 1992 | 7.7 |
| Lowering of the need by cultivable land | 4% per unit of the territory's mean cultivable land (0–10), at most 40% | Up to 40%: compare Rosen and Finkelstein, 1992; Günther et al., 2021 | 7.7 |
| Working herd | 1.5 × the herd needed, raised by 0.3 × the share of the herd above carrying capacity | Assumed (compare Dahl and Hjort, 1976) | 7.7 |
| Culling | 80% of the herd beyond the working herd, at 0.35 surplus units per animal | Assumed | 7.7 (Eq. S17) |
| Secondary products | 0.15 surplus units per animal left after culling | Assumed | 7.7 (Eq. S17) |
| Loss of stored surplus | 30% a year | Assumed | 7.7 |
| Consumption | 1.2 surplus units per person a year, plus 5% of the available surplus above 100 | Assumed | 7.7 |
| Cap on surplus | 200 surplus units + 2.5 per person | Assumed | 7.7 |
| Cost of the main camp | 1 surplus unit a year | Assumed | 7.7 |
| Livestock purchase | when surplus exceeds 80 and the herd is under 600: a fifth of the surplus, at most 40 units, at 0.3 units per animal | Assumed | 7.7 |
| Manpower change | +1–5 people with probability 0.3; −1–5 with probability 0.3, keeping at least 1; +1 with probability 0.3 when surplus exceeds 100 | Assumed | 7.7 |
| Manpower set aside | 10 people for the yearly migration; 1 herder per 75 animals | Assumed | 7.7 |
| End-of-year decay | above 100: 5% + 0.1% per unit above 100, at most 25%; at or below 100: 1% | Assumed | 7.7 |
| Eligibility for enclosed compounds | prosperity index above 0.6, from Year 4 | Face validation | 7.8 (Eq. S18) |
| Reuse: requirements and cost | free manpower at least 15 and surplus at least 10; costs 10 manpower and 6 surplus units | Assumed | 7.8 |
| Reuse: candidates | within 20 cells of the camp; own used within 35 years; others' within 25 years, weighted 0.8 | Assumed | 7.8 |
| Building: requirements and cost | prosperity index above 0.8, free manpower at least 30 and surplus at least 30; costs 20 manpower and 25 surplus units | Assumed | 7.8 |
| Manpower returning | 90% of the manpower committed | Assumed | 7.8 |
| Building: candidate sites | own earlier enclosed compounds, favoured 1.5×; others' last used more than 15 years ago; new cells without an enclosed compound in the last 25 years, scoring more than 1 above the mean suitability within 20 cells of the camp | Assumed | 7.8 |
| Chance of considering new cells | 0.3 when strong candidates exist; 0.6 before any enclosed compound exists | Face validation | 7.8 |
| Occupation added | main camp 0.5; family camp 0.25; reuse 1; new enclosed compound 1 + 2 × prosperity index | Assumed | 7.8, 7.10 (Table S4) |
| Crisis floor | surplus below 10 | Assumed | 7.9 |
| Sale under pressure | 0.3 surplus units per animal | Assumed | 7.9 |
| Reserve herd | 18 animals per free person, at most 100 | Assumed | 7.9 |
| Failure | surplus 0 or less, herd under 15, or free manpower 0 or less | Assumed | 7.9 |
| Successor's fresh herd | ten draws of ⌊N(90, 15²)⌋ goats, one per nuclear family | Assumed | 7.9 |
| Site threshold | summed occupation of 0.6 | Face validation | 7.10 |

## Calibration, simulation experiments, and model analysis

> Not part of the ODD itself; organised after Grimm et al. (2020), supplement S7.

### 8. Calibration and model output verification

#### 8.1 Calibrated parameters

Calibration focused on the weights of the seven suitability variables, whose balance stands for the households' priorities (1.1, 4.1). The weights set how strongly each variable, permanent, yearly or dynamic (7.1), affects the households' yearly locational decision, leading to the accumulation of human activity in certain cells, which become sites once it is high enough (7.10). Other parameters are fixed from sources, assumption or face validation (Table S13), and some of them were varied in the sensitivity analysis (9). All seven weights were calibrated together, each trial drawing all seven.

#### 8.2 Fit criterion

Each run is scored by one mean measure of the two errors in 1.2 (Eq. S19).

1. spatial error: 1 − IoU of the observed and simulated ellipses;
2. ratio error: the absolute difference between the observed and simulated ratios of enclosed compounds to other sites.

$$E = \frac{1}{2}\left[\left(1 - \frac{\lvert A_o \cap A_s \rvert}{\lvert A_o \cup A_s \rvert}\right) + \lvert r_o - r_s \rvert\right] \qquad \text{(Eq. S19)}$$

where E is the error of a run, Aₒ and Aₛ the observed and simulated standard deviational ellipses (1.2), |·| an area, and rₒ and rₛ the observed and simulated ratios of enclosed compound sites to other sites.

The tests compare regional patterns, as there is no aspiration to predict exact site locations, but to simulate similar regional patterns. Both errors range from 0 to 1 (0 - a perfect match), hence the calibration minimises their mean. The two errors are weighted equally, as complementary tests. It is assumed that many weight sets may match one pattern, but far fewer will match both (1.2). To address the model's stochastic nature, a weight set's score is the mean error of ten runs with different seeds, so that a good score reflects consistent performance rather than one fortunate run.

#### 8.3 Search and run settings

Exploratory manual runs came before the formal calibration, to check that the model behaved sensibly. Each weight is an integer from 0 to 7, eight ordinal levels of importance, normalised to sum to 1 (7.1). The integers keep the search space finite and give each weight an ordinal reading. The search used the Tree-structured Parzen Estimator (TPE; Akiba et al., 2019; Watanabe, 2023), which learns from the trials already run and concentrates the search where good scores were found. The search began from the four distinct weight sets that led an earlier calibration of an older version of the model. A pruner stops a trial early when its running mean falls behind the median of completed trials at the same run, to save computing time. No trial is stopped before its sixth run, and none before ten trials have finished.

All runs used the model as described: nine households, 75 years, the inputs of 5 and 6, and every other parameter at its value in Table S13. Each run's seed is set by its trial and run number, so every run can be reproduced and the runs of a trial are independent. The budget was 200 trials, set in advance, with a stopping rule: extend by 100 trials if the best score improved over the last 50 completed trials by more than the standard error of a ten-run mean, as a smaller gain cannot be told apart from chance. Table S14 lists the settings.

**Table S14.** Settings of the calibration.

| Setting | Value |
|---|---|
| Calibrated parameters | The seven weights of the suitability surface (8.1) |
| Values tested | Integers 0–7 per weight, normalised to sum to 1 (7.1). |
| Sampler | Tree-structured Parzen Estimator (Watanabe, 2023) in Optuna 5.0.0 (Akiba et al., 2019), with constant liar |
| Starting points | The four distinct weight sets that led an earlier calibration of an older version of the model |
| Pruner | Median pruner |
| Runs per trial | 10 |
| Seeds | Trial number × 100 + run number (0–9) |
| Trials | 200, plus the 15 still running when the 200th finished: 215 in all, 178 complete and 37 pruned |
| Stopping rule | Extend by 100 trials if the best score improved by more than 0.007 over the last 50 completed trials |
| Fixed settings | Nine households; 75 years; inputs as in 5 and 6; all other parameters as in Table S13; observed record of 463 sites, 32 of them enclosed compounds (1.2) |
| Software | Python 3.12.14, Mesa 3.5.1, Optuna 5.0.0, NumPy 2.5.3, GeoPandas 1.2.0; `scripts/calibrate.py` at commit 87dd382 |
| Hardware and time | 16 processes on one PC (Intel Core i7-13700K, 24 logical CPUs); about 6 h 45 min |

#### 8.4 Choosing the calibrated set and verifying its output

The ten leading distinct weight sets were re-run 30 times each on fresh seeds, and the set with the lowest 30-run mean was chosen (7.11, Table S12), so that the choice does not rest on 'lucky' seeds. To verify its output, the calibrated set was run 30 times on new seeds, which played no part in its choice, and these runs were scored against the two patterns as in 8.2.

### 9. Sensitivity analysis

#### 9.1 Design

The sensitivity analysis asks how far the calibrated result depends on choices fixed before the calibration (Romanowska et al., 2021). Four fixed choices were tested (run length, number of households, territory, site threshold), which are basic characteristics of the system that were fixed for simplicity. Additionally, a null baseline of equal weights was tested. The analysis is local, one factor at a time: each test changes one setting of the calibrated model and keeps the rest. Every test also re-runs the calibrated model on the same seeds, so each test stands on its own. Each changed setting is compared with the calibrated model run by run, on the same seed, and counts as changing the result when the difference is larger than chance alone would produce (95% confidence interval). The outputs examined are the same as in the calibration.

#### 9.2 The tests

Table S15 lists the five tests, the values tested and the runs. The run-length test runs 150 years; after year 75 the 75 years of the yearly stack (6) are used again, in a new random order. In the fixed-territory test each household keeps its Year 0 main camp and territory for the whole run, and still places its family camps inside the territory each year.

**Table S15.** The sensitivity tests. Each arm has 30 runs on the same seeds (9.1).

| Test | Setting changed | Values tested (calibrated value first) |
|---|---|---|
| Null baseline | Suitability weights (7.11) | Trial 197's weights; equal weights, 1/7 each |
| Run length | Years (2.3) | 75; 150, scored every 10 years |
| Number of households | Households (5) | 9; 5, 15, 20 |
| Territory | Territory (7.4) | Flexible; fixed from Year 0 |
| Site threshold | Threshold (7.10) | 0.6; 0.1 to 1.0 in steps of 0.1 (no new runs) |

## Software and data availability

The model code is available on GitHub (<https://github.com/itaylub/Iron-Age-IIA-Negev-Highlands-ABM>) under the MIT licence, and the version described here ([version number]) is archived on Zenodo ([DOI of the new software version]). The input data are archived separately on Zenodo ([DOI of the new data version]) under the CC BY 4.0 licence. They hold the permanent variables and masks (5), the yearly stack (6) and the observed sites used in the calibration (1.2). `docs/DATA.md` describes each file.

The model is written in Python with Mesa. Table S14 gives the software versions of the calibration. The Mesa version is fixed in `requirements.txt` and `environment.yml`, as a seeded run is reproduced only with the same version. The calibration (8) runs with `scripts/calibrate.py` and the sensitivity tests (9) with `scripts/sensitivity.py`.

## References

Aharoni, Y., Evenari, M., Shanan, L., & Tadmor, N. H. (1960). The Ancient Desert Agriculture of the Negev: V. An Israelite Agricultural Settlement at Ramat Matred. *Israel Exploration Journal*, *10*(2), 97–111.

Akiba, T., Sano, S., Yanase, T., Ohta, T., & Koyama, M. (2019). Optuna: A Next-generation Hyperparameter Optimization Framework. *Proceedings of the 25th ACM SIGKDD International Conference on Knowledge Discovery & Data Mining*, 2623–2631. <https://doi.org/10.1145/3292500.3330701>

Armon, M., Morin, E., & Enzel, Y. (2019). Overview of modern atmospheric patterns controlling rainfall and floods into the Dead Sea: Implications for the lake’s sedimentology and paleohydrology. *Quaternary Science Reviews*, *216*, 58–73. <https://doi.org/10.1016/j.quascirev.2019.06.005>

Avni, G. (1996). *Nomads, farmers, and town-dwellers: Pastoralist-sedentist interaction in the Negev Highlands, sixth-eighth centuries CE*. Israel Antiquities Authority.

Avni, Y., Avni, G., & Porat, N. (2019). A review of the rise and fall of ancient desert runoff agriculture in the Negev Highlands—A model for the southern Levant deserts. *Journal of Arid Environments*, *163*, 127–137. <https://doi.org/10.1016/j.jaridenv.2019.01.010>

Ben-Yosef, E. (2026). A new interpretation of the Iron Age Negev Highlands sites. *Antiguo Oriente*, *23*, 91–137. <https://doi.org/10.32028/antor.v23i.3463>

Boaretto, E., Finkelstein, I., & Shahack-Gross, R. (2010). Radiocarbon Results from the Iron IIA Site of Atar Haroa in the Negev Highlands and their Archaeological and Historical Implications. *Radiocarbon*, *52*(1), 1–12. <https://doi.org/10.1017/S0033822200044982>

Boles, O. J. C., Shoemaker, A., Courtney Mustaphi, C. J., Petek, N., Ekblom, A., & Lane, P. J. (2019). Historical Ecologies of Pastoralist Overgrazing in Kenya: Long-Term Perspectives on Cause and Effect. *Human Ecology*, *47*(3), 419–434. <https://doi.org/10.1007/s10745-019-0072-9>

Bruins, H. J. (2012). Ancient desert agriculture in the Negev and climate-zone boundary changes during average, wet and drought years. *Journal of Arid Environments*, *86*, 28–42. <https://doi.org/10.1016/j.jaridenv.2012.01.015>

Bruins, H. J., Plicht, J. van der, & Haiman, M. (2012). Desert Habitation History by 14C Dating of Soil Layers in Rural Building Structures (Negev, Israel): Preliminary Results from Horvat Haluqim. *Radiocarbon*, *54*(3–4), 391–406. <https://doi.org/10.1017/S0033822200047160>

Bruins, H. J., & van der Plicht, J. (2007). Radiocarbon Dating the “Wilderness of Zin.” *Radiocarbon*, *49*(2), 481–497. <https://doi.org/10.1017/S0033822200042417>

Caple, Z., & Løvschal, M. (2025). Agropastoral possibilism and the trajectorial affordances of Danish inland heaths: A study of deep‐time entrapment. *Journal of the Royal Anthropological Institute*, *31*(3), 850–873. <https://doi.org/10.1111/1467-9655.14260>

Cohen, R., & Cohen Amin, R. (2004). *Ancient Settlement of the Negev Highlands: Volume II: The Iron Age and The Persian Period (hebrew)*. Israel Antiquities Authority.

Cribb, R. (1991). *Nomads in archaeology*. Cambridge University Press.

Dahl, G., & Hjort, A. (1976). *Having herds: Pastoral herd growth and household economy*. Dep. of social anthropology, Univ. of Stockholm [Socialantropologiska inst., Stockholms univ.].

Danin, A. (1983). *Desert vegetation of Israel and Sinai*. Cana.

Davidovich, U. (2014). *The Judean Desert during the Chalcolithic, Bronze and Iron Ages (Sixth-First Millennia BCE): Desert and Sown Relations in light of Activity Patterns in a Defined Desert Environment (hebrew)* [Ph.D.]. The Hebrew University of Jerusalem.

Finkelstein, I. (2014). The Southern Steppe of the Levant ca. 1050–750 BCE: A Framework for a Territorial History. *Palestine Exploration Quarterly*, *146*(2), 89–104. <https://doi.org/10.1179/0031032814Z.00000000092>

Finkelstein, I., & Piasetzky, E. (2011). The Iron Age Chronology Debate: Is the Gap Narrowing? *Near Eastern Archaeology*, *74*(1), 50–54. <https://doi.org/10.5615/neareastarch.74.1.0050>

Fusco, J., & de Runz, C. (2020). Spatial Fuzzy Sets. In *Archaeological Spatial Analysis* (1st Edition, pp. 169–191). Routledge. <https://doi.org/10.4324/9781351243858-10>

Galilee, E., Kark, R., & Kresel, G. (2013). “Like Footprints in the Desert”: Reflection of Tribal Boundaries and Immigration processes in Negev Bedouin Cemeteries 1800 – 1966. *Hamizrah Hahadash (The new orient)*, (52), 116–137.

Gallagher, C. A., Chudzinska, M., Larsen‐Gray, A., Pollock, C. J., Sells, S. N., White, P. J. C., & Berger, U. (2021). From theory to practice in pattern‐oriented modelling: Identifying and using empirical patterns in predictive models. *Biological Reviews*, *96*(5), 1868–1888. <https://doi.org/10.1111/brv.12729>

Garty, B., Gambash, G., Levy, S. T., & Bar-Oz, G. (2025). Wine economy in Byzantine Shivta (Negev, Israel): Exploring the role of runoff agriculture and droughts through Agent-Based Modeling. *PLOS One*, *20*(7), e0325204. <https://doi.org/10.1371/journal.pone.0325204>

Glassow, M. A. (1978). The concept of carrying capacity in the study of culture process. In *Advances in Archaeological Method and Theory* (pp. 31–48). Elsevier. <https://doi.org/10.1016/b978-0-12-003101-6.50008-1>

Goldsmith, Y., Cohen, O., Stein, M., Torfstein, A., Kiro, Y., Kushnir, Y., Bartov, Y., Ben-Moshe, L., Frumkin, A., Lensky, N. G., Keinan, J., Gonen, L., & Enzel, Y. (2023). Holocene humid periods of the Levant – evidence from Dead Sea lake-levels. *Quaternary Science Reviews*, *318*, 108312. <https://doi.org/10.1016/j.quascirev.2023.108312>

Grimm, V., Berger, U., Bastiansen, F., Eliassen, S., Ginot, V., Giske, J., Goss-Custard, J., Grand, T., Heinz, S. K., Huse, G., Huth, A., Jepsen, J. U., Jørgensen, C., Mooij, W. M., Müller, B., Pe’er, G., Piou, C., Railsback, S. F., Robbins, A. M., … DeAngelis, D. L. (2006). A standard protocol for describing individual-based and agent-based models. *Ecological Modelling*, *198*(1–2), 115–126. <https://doi.org/10.1016/j.ecolmodel.2006.04.023>

Grimm, V., Railsback, S. F., Vincenot, C. E., Berger, U., Gallagher, C., DeAngelis, D. L., Edmonds, B., Ge, J., Giske, J., Groeneveld, J., Johnston, A. S. A., Milles, A., Nabe-Nielsen, J., Polhill, J. G., Radchuk, V., Rohwäder, M.-S., Stillman, R. A., Thiele, J. C., & Ayllón, D. (2020). The ODD Protocol for Describing Agent-Based and Other Simulation Models: A Second Update to Improve Clarity, Replication, and Structural Realism. *Journal of Artificial Societies and Social Simulation*, *23*(2), 7. <https://doi.org/10.18564/jasss.4259>

Grimm, V., Revilla, E., Berger, U., Jeltsch, F., Mooij, W. M., Railsback, S. F., Thulke, H.-H., Weiner, J., Wiegand, T., & DeAngelis, D. L. (2005). Pattern-Oriented Modeling of Agent-Based Complex Systems: Lessons from Ecology. *Science*, *310*(5750), 987–991. <https://doi.org/10.1126/science.1116681>

Günther, G., Clemen, T., Duttmann, R., Schütt, B., & Knitter, D. (2021). Of Animal Husbandry and Food Production—A First Step towards a Modular Agent-Based Modelling Platform for Socio-Ecological Dynamics. *Land*, *10*(12), Article 12. <https://doi.org/10.3390/land10121366>

Haiman, M. (1992). *Early Settlement Patterns of the Negev Highlands. Analysis of the Findings of the Negev Emergency Survey 1979-1989 (hebrew).* [Ph.D.]. The Hebrew University of Jerusalem.

Hammer, E. (2014). Local landscape organization of mobile pastoralists in southeastern Turkey. *Journal of Anthropological Archaeology*, *35*, 269–288. <https://doi.org/10.1016/j.jaa.2014.06.001>

Hammer, E. (2025). *The Archaeology of Pastoralism, Mobility, and Society: Beyond the Grass Paradigm* (1st ed.). Cambridge University Press. <https://doi.org/10.1017/9781009561709>

Hartvigsen, G. (2013). Carrying capacity, concept of. In *Encyclopedia of Biodiversity* (pp. 695–701). Elsevier. <https://doi.org/10.1016/b978-0-12-384719-5.00020-4>

Herzog, I. (2020). Spatial Analysis Based On Cost Functions. In M. Gillings, P. Hacıgüzeller, & G. Lock (Eds.), *Archaeological Spatial Analysis: A Methodological Guide* (1st ed., pp. 333–358). Routledge. <https://doi.org/10.4324/9781351243858>

Khazanov, A. M. (1984). *Nomads and the outside world* (1st ed). University of Wisconsin Press.

Lake, M. W. (2014). Trends in Archaeological Simulation. *Journal of Archaeological Method and Theory*, *21*(2), 258–287. <https://doi.org/10.1007/s10816-013-9188-1>

Lake, M. W. (2015). Explaining the Past with ABM: On Modelling Philosophy. In G. Wurzer, K. Kowarik, & H. Reschreiter, *Agent-based modeling and simulation in archaeology* (pp. 3–36). Springer International Publishing Switzerland.

Lake, M. W. (2020). Spatial agent-based modelling. In M. Gillings, P. Hacıgüzeller, & G. Lock (Eds.), *Archaeological Spatial Analysis: A Methodological Guide* (1st ed., pp. 247–272). Routledge. <https://doi.org/10.4324/9781351243858>

Langgut, D., & Finkelstein, I. (2023). Environment, subsistence strategies and settlement seasonality in the Negev Highlands (Israel) during the Bronze and Iron Ages: The palynological evidence. *PLOS ONE*, *18*(5), e0285358. <https://doi.org/10.1371/journal.pone.0285358>

Lubel, I. (2026). *Human-Environment Relations in Space and Time During the Iron Age IIA in the Negev Highlands* [MA thesis]. The Hebrew University of Jerusalem.

Lubel, I., & Davidovich, U. (in press). Spatial reorganization of pastoral nomads at times of economic intensification: Unlocking the Iron Age “wave” in the Negev Highlands, Israel. *PLOS ONE*.

Mamalya, H., & Erickson-Gini, T. (2019). Naẖal Ẕin, Mount Eldad Fort: Preliminary Report. *Hadashot Arkheologiyot: Excavations and Surveys in Israel*, *131*. <https://www.jstor.org/stable/26904670>

Meraiot, A., Meir, A., & Rosen, S. (2021). Scale, Landscape and Indigenous Bedouin Land Use: Spatial Order and Agricultural sedentarisation in the Negev Highland. *Nomadic Peoples*, *25*(1), 4–35. <https://doi.org/10.3197/np.2021.250102>

Meroz, A. M., Yin, H., & Levin, N. (2023). Unveiling the impact of traditional land practices on natural vegetation using large-scale exclosures: National borders and military bases. *Journal of Arid Environments*, *211*, 104930. <https://doi.org/10.1016/j.jaridenv.2023.104930>

Meshel, Z. (1974). *History of the Negev in the time of the kings of Judah (hebrew)* [Ph.D.]. Tel-Aviv University.

Romanowska, I., Wren, C. D., & Crabtree, S. A. (2021). *Agent-Based Modeling for Archaeology* (Electronic). SFI Press. <https://doi.org/10.37911/9781947864382>

Ron, M., Perlberg, A., Romem, E., Hoffman, O., Kagan, G., Gera, E., Winter-Livneh, R., Ramon, U., & Tzoar, A. (2024). *The Division of the Negev and Southern Judean Desert (The Southern District of NPA) into Ecological Units (hebrew)*. Open Landscape Institute (OLI). <https://deshe.org.il/en/open-landscape-institute-oli/>

Rosen, B., & Finkelstein, I. (1992). Subsistence Patterns, Carrying Capacity and Settlement Oscillations in the Negev Highlands. *Palestine Exploration Quarterly*, *124*(1), 42–58. <https://doi.org/10.1179/peq.1992.124.1.42>

Rosen, S. A. (2017). *Revolutions in the desert: The rise of mobile pastoralism in the Negev and the arid zones of the Southern Levant* (First edition). Routledge.

Rothenberg, B. (1967). *Negev; archaeology in the Negev and the Arabah.* Masada.

Salzman, P. C. (2004). *Pastoralists: Equality, hierarchy, and the state*. Westview.

Seligman, N., Tadmor, N. H., & Raz, Z. (1962). *Range Survey of The Central Negev (hebrew)* (Bulletin No. 67). National and University Institute of Agriculture.

Sion, O. (2014). The Archaeological Survey of Israel (hebrew). *Qadmoniot: A Journal for the Antiquities of Eretz-Israel and Bible Lands*, *47*(148), 58–66.

Tobler, W. (1993). *Non-Isotropic Geographic Modeling*. <https://escholarship.org/uc/item/05r820mz>

Watanabe, S. (2023). *Tree-Structured Parzen Estimator: Understanding Its Algorithm Components and Their Roles for Better Empirical Performance*. arXiv. <https://doi.org/10.48550/ARXIV.2304.11127>

Yuill, R. S. (1971). The Standard Deviational Ellipse; An Updated Tool for Spatial Description. *Geografiska Annaler: Series B, Human Geography*, *53*(1), 28–39. <https://doi.org/10.1080/04353684.1971.11879353>
