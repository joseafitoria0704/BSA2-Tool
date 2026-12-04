# BSA 2.0: prioritizing transport infrastructure investments against natural hazards

The **BSA 2.0** (*Blue Spot Analysis*) tool is developed by the **Inter-American Development Bank (IDB)** to **prioritize investments in transport infrastructure** through a simplified natural hazard risk analysis at national or regional scale. It runs as an ArcGIS Pro toolbox that computes, over a road network and its components, the physical damage and the loss due to traffic disruption.

**BSA 2.0** is available in this repository. The methodology, installation and user guide are explained on the [documentation site](https://joseafitoria0704.github.io/BSA2-Tool/en/). Spanish version of this file: [README.md](README.md).

![version](https://img.shields.io/badge/version-0.3.0-blue)

---

# ✨ Description

The analysis combines four components:

| Component | What it represents |
| --- | --- |
| **Hazard** | Intensity of natural events for several return periods: riverine flooding, coastal flooding, earthquake, tsunami and liquefaction, with optional climate change modifiers |
| **Exposure** | Road network and its components (segments, bridges, tunnels and drainage), with replacement costs and traffic |
| **Vulnerability** | Vulnerability functions (mean damage ratio) by asset taxonomy and hazard type |
| **Criticality** | Functional importance of each segment, estimated from alternative routes (Dijkstra's algorithm) and vehicle operating costs |

With these components the tool computes, for each asset:

- **EAD** (*DAE* in Spanish), Expected Annual Damage: direct physical damage to the infrastructure.
- **EAL** (*PAE* in Spanish), Expected Annual Loss: economic loss caused by traffic disruption.
- An asset **prioritization index**.

The results are layers in a geodatabase, which can be used to map damage and losses and to rank assets by priority. The methodology also defines the **PML** (Probable Maximum Loss), but **the tool does not compute it**: it is read manually from the `damage_*` and `loss_*` fields of the design return period. The tool does not generate exceedance curve files either (it integrates the curves internally to obtain DAE and PAE) and does not publish dashboards.

BSA 2.0 has been applied in the **Dominican Republic**, **Costa Rica** and **El Salvador**. The tool is a joint effort of the IDB's **Transport (TSP)**, **Disaster Risk Management (DRM)** and **Climate Change (CCS)** divisions.

## Modules

| Module | Description |
| --- | --- |
| `toolbox/BSA2.py` | Calculation engine (ArcGIS Pro script) |
| `toolbox/BSA2.atbx` | Toolbox that defines the parameters and links the script |
| `data/FVU_BSA_V3.csv` | Vulnerability functions |

---

# 📁 Repository structure

```
/
├── toolbox/
│   ├── BSA2.py               calculation engine
│   └── BSA2.atbx             toolbox definition and its 14 parameters
├── data/
│   └── FVU_BSA_V3.csv        vulnerability functions
├── docs/                     documentation site (ES: *.md, EN: *.en.md)
├── .github/workflows/        build.yml (SonarQube), docs.yml (site)
├── mkdocs.yml                site configuration
├── requirements-docs.txt     dependencies to build the site
├── sonar-project.properties  code-quality analysis (SonarQube)
├── README.md
├── README-EN.md
└── LICENSE.md
```

---

# ⚙️ Prerequisites

- Windows 10/11 (64-bit).
- ArcGIS Pro with an active license, which includes the `arcgispro-py3` Python environment. The `BSA2.atbx` toolbox was saved with ArcGIS Pro 3.4.

The script uses the following packages, included in that environment:

| Dependency | Use | License |
| --- | --- | --- |
| [`arcpy`](https://pro.arcgis.com/en/pro-app/latest/arcpy/main/arcgis-pro-arcpy-reference.htm) (ArcGIS Pro, Esri) | Geoprocessing, reading layers and rasters | **Proprietary (Esri)**; requires an ArcGIS Pro license |
| [`numpy`](https://numpy.org/) | Numerical computing | BSD-3-Clause |
| Python standard library (`csv`, `re`, `os`, `heapq`, `ast`, `datetime`, `typing`, `collections`) | Utilities | PSF |

ArcGIS Pro and `arcpy` are proprietary Esri software. The script does not use `arcpy.sa` or check out ArcGIS extensions.

Installation:

```bash
git clone https://github.com/joseafitoria0704/BSA2-Tool.git
```

In ArcGIS Pro, in the **Catalog** pane, right-click **Toolboxes → Add Toolbox** and select `toolbox/BSA2.atbx`. `BSA2.atbx` links to the `BSA2.py` script by relative path, so both files must stay in the same folder.

---

# 🚀 Usage

1. Prepare the exposure layers with their attributes, the hazard rasters by return period, and the vulnerability and cost databases.
2. Open the **BSA2** tool in the toolbox and fill in its parameters:

| # | Parameter | Description |
| --- | --- | --- |
| 0 | `roads_path` | Road network (required) |
| 1–3 | `bridge_path`, `tunnel_path`, `draina_path` | Bridges, tunnels and drainage (optional) |
| 4–8 | `fl_rive_raw`, `fl_coas_raw`, `ts_coas_raw`, `earthqu_raw`, `liquefa_raw` | Hazard rasters: riverine flood, coastal flood, tsunami, earthquake and liquefaction |
| 9 | `mod_tp_poly` | Climate change modifier polygon (optional) |
| 10 | `vulner_data` | Vulnerability function database, e.g. `FVU_BSA_V3.csv` (required) |
| 11 | `operat_data` | Vehicle operating cost database, CSV `taxonomy,COV,OCU` (optional) |
| 12 | `gdppca_doub` | GDP per capita per day (optional) |
| 13 | `road_segme` | Segment length in meters (required) |

3. Run.

The full flow is:

1. Sampling of the hazards over the road network and its components
2. Damage and Expected Annual Damage (DAE) using the vulnerability functions
3. Expected Annual Loss (PAE) using alternative routes, if parameters 11 and 12 are provided
4. Prioritization index (`Priority`)
5. Climate change scenarios, if parameter 9 is provided
6. Writing of the result layers and the run log

## Input files

| Input (parameter) | Format | Content |
| --- | --- | --- |
| Road network (`roads_path`, 0) | Polyline layer | `ID_TRAMO`, `vul_f` (flood taxonomy), `vul_eq` (seismic taxonomy), `rep_cost_k` (replacement cost per kilometer), traffic by vehicle type `T9`–`T15` |
| Bridges, tunnels and drainage (1–3) | Point layers | `ID_TRAMO` (segment they belong to), `vul_f`, `vul_eq`, `rep_cost` (in the monetary unit of the run) |
| Hazards (4–7) | Several GeoTIFFs per hazard, one per return period | Water depth (m) for floods, wave height (m) for tsunami and PGA for earthquake. The return period is read from the **last number in the file name** (`ri_h_<country>_100.tif` → RP = 100) |
| Liquefaction (8) | One GeoTIFF | Susceptibility values from 1 to 5. Modifies the seismic vulnerability function |
| Climate change (9) | Polygon layer | `TP###S#M` fields with the modified return periods per scenario |
| Vulnerability (10) | CSV, one row per curve: `taxonomy,[intensities],[values]` | Example: `FL_RMD_H_TRNP,[0,0.2,0.5,1.5,50],[0,1,2,20,20]`. See `data/FVU_BSA_V3.csv` (60 curves) |
| Operating costs (11) | CSV `taxonomy,COV,OCU` | Vehicle operating cost per km and average occupancy for `T9`–`T15`. |
| GDP per capita per day (12) | Number | Value of users' time during the disruption |
| Segment length (13) | Number (m) | Spacing of the sampling points along the network, e.g. 30 m |

## Output files (in `BSA2.gdb`)

| Output | Content |
| --- | --- |
| `roads_results_<YYYYMMDD_HHMMSS>` | Road network with per-segment results, including the DAE of its components |
| `bridges_results_<…>`, `tunnels_results_<…>`, `drainage_results_<…>` | Per-component results (only if the layer was provided) |
| `Loc/run_config_<YYYYMMDD_HHMMSS>.loc` | Log of the parameters used in the run |

Main fields of the result layers:

| Field | Description |
| --- | --- |
| `damage_{hazard}_{RP}` and `loss_{hazard}_{RP}` | Physical damage and functional loss per hazard and return period, in the monetary unit of the inputs |
| `DAE_{hazard}`, `DAE` / `DAE_total` | Expected Annual Damage per hazard and total (on the road network, `DAE_total` adds up its components) |
| `PAE_{hazard}`, `PAE_total` | Expected Annual Loss from disruption, per hazard and total |
| `Priority` | Prioritization index: `DAE_total + PAE_total` |
| `*_mod_{scenario}`, `Priority_mod_{scenario}` | Results under each climate change scenario (only with parameter 9) |

---

# 📐 Module description

## toolbox/BSA2.py

A single script with the `main()` function and helper functions grouped by stage:

| Stage | Functions | What they do |
| --- | --- | --- |
| Utilities | `ensure_field`, `find_field`, `parse_TR_from_name`, `get_endpoints`, `create_consolidated_copy` | Field and layer management, reading the RP from the raster name, copying layers to `BSA2.gdb` |
| Hazard | `sample_raster_to_points`, `add_raster_field`, `liquefaction_once` | Sampling of the hazard and liquefaction rasters over the network and its components |
| Exposure | `road_geometry` | Generates sampling points every `road_segme` meters and their tributary length |
| Vulnerability and damage | `read_vul_db`, `build_vul_key`, `process_roads`, `process_component`, `create_damage_fields`, `write_damage_by_oid` | Reads the curves, selects the curve by taxonomy, hazard and liquefaction, and computes the damage per event |
| Risk | `compute_DAE_fields`, `compute_PAE_fields`, `sum_component_DAE_by_tramo` | Integration over return periods to obtain DAE and PAE, and aggregation by segment |
| Criticality | `dijkstra`, `read_taxonomy_csv`, `road_loss_analysis`, `tramo_dlt_from_roads`, `map_component_dlt_by_tramo` | Shortest alternative route when each segment is cut, daily cost of the disruption (vehicle operation and users' time) and assignment to the components |
| Climate change | `parse_tp_fields`, `apply_TRmods`, `compute_mod_totals` | Recomputes DAE and PAE with the modified return periods of each scenario |

The order of `arcpy.GetParameterAsText(0…13)` in `main()` must match the parameters in `toolbox/BSA2.atbx`, which also declares 4 derived outputs (indexes 14–17). The methodology behind each module is explained in the **Methodology** section of the documentation site.

---

# 🧑‍🍳 Authors

The BSA 2.0 methodology and calculation engine are developed by the **Transport (TSP)**, **Disaster Risk Management (DRM)** and **Climate Change (CCS)** divisions of the **Inter-American Development Bank**. The calculation engine was written by Kenneth Otárola and the documentation site by Andrés Abarca.

### Leadership and strategic governance

| Role | Person |
|------|--------|
| Executive Sponsor TSP — Program Leader | **Manuel Rodríguez** |
| Executive Sponsor DRM — Program Leader | **Ginés Suárez** |
| TSP Operational Advisor | **Gonzalo Rodríguez Valverde** |
| Senior Scientific-Economic Advisor | **Adrien Vogt-Schilb** |

### BSA 2.0 Product Direction

| Role | Person |
|------|--------|
| General Coordination (DRM) — Operational Direction | **María Alejandra Escovar** |
| Functional Technical Lead — Hydrometeorological SME | **Juan Camilo Olaya** |
| Technical Coordinator — Architecture and Backend | **Kenneth Otárola** |

### Execution teams

**Block A — Technical development and modeling**

| Person | Role |
|--------|------|
| **Andrés Abarca** | Multi-hazard SME and technical QA support |
| **María Carolina Rogelis** | Technical QA Lead and expert hydrometeorological reviewer |
| **Walter Cortés** | Full-stack GIS Lead and user experience |
| **Roque Rodas** | Technical Lead for road infrastructure exposure modeling |
| **Joel Deplaen** | Methodological Lead for criticality, social vulnerability, and network modeling |

**Block B — Research, data, and specialized modules**

| Person | Role |
|--------|------|
| **Mariam Peña** | Applied research specialist, GIS, and value chain module |

**Block C — Adoption, coordination, and country application**

| Person | Country / Role |
|--------|---------------|
| **Benoit Lefevre** | Dominican Republic — focal point and operational sponsor |
| **Fernando Quirós** | Costa Rica — sectoral specialist in road exposure |
| **José Rodrigo Rendón** | El Salvador — focal point and operational sponsor |
| **Pablo Guerrero** | Trinidad and Tobago — focal point and operational sponsor |
| **Rodrigo Donoso** | Haiti — focal point and operational sponsor |
| **Leydis** | Panama — focal point |

**Block D — Communication, outreach, and design**

| Person | Role |
|--------|------|
| **Mónica Gamboa** | Strategic communication and outreach lead |
| **Valmore Castillo** | UX/UI designer and visual communication |

**Project contact:** María Alejandra Escovar (DRM, IDB).

---

# 🤝 How to contribute

Fork the repository, propose the change with a *pull request* and report bugs in an *issue*, stating the ArcGIS Pro version, the parameters used and the error message.

---

# 📑 License

The software is distributed under the IDB Open-Source Software License ([LICENSE.md](LICENSE.md)). The Support and Usage Documentation is licensed under Creative Commons CC-BY 4.0.

---

## Limitation of responsibilities

The IDB will not be responsible, under any circumstance, for damage or compensation, moral or patrimonial; direct or indirect; accessory or special; or by way of consequence, foreseen or unforeseen, that could arise:

i. Under any theory of liability, whether by contract, infringement of intellectual property rights, negligence or under any other theory; and/or

ii. As a result of the use of the Digital Tool, including, but not limited to, potential defects in the Digital Tool, or the loss or inaccuracy of data of any kind. The foregoing includes expenses or damages associated with communication failures and / or computer malfunctions, related to the use of the Digital Tool.

## Acknowledgments / Reconocimientos

**Copyright © [2026]. Inter-American Development Bank ("IDB"). Authorized Use.**  
The procedures and results obtained based on the execution of this software are those programmed by the developers and do not necessarily reflect the views of the IDB, its Board of Executive Directors or the countries it represents.

**Copyright © [2026]. Banco Interamericano de Desarrollo ("BID"). Uso Autorizado.**  
Los procedimientos y resultados obtenidos con la ejecución de este software son los programados por los desarrolladores y no reflejan necesariamente las opiniones del BID, su Directorio Ejecutivo ni los países que representa.

### Support and Usage Documentation / Documentación de Soporte y Uso

**Copyright © [2026]. Inter-American Development Bank ("IDB").** The Support and Usage Documentation is licensed under the Creative Commons License CC-BY 4.0 license. The opinions expressed in the Support and Usage Documentation are those of its authors and do not necessarily reflect the opinions of the IDB, its Board of Executive Directors, or the countries it represents.

**Copyright © [2026]. Banco Interamericano de Desarrollo (BID).** La Documentación de Soporte y Uso está licenciada bajo la licencia Creative Commons CC-BY 4.0. Las opiniones expresadas en la Documentación de Soporte y Uso son las de sus autores y no reflejan necesariamente las opiniones del BID, su Directorio Ejecutivo ni los países que representa.
