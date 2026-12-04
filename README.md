# BSA 2.0: priorización de inversiones en infraestructura de transporte ante amenazas naturales

La herramienta **BSA 2.0** (*Blue Spot Analysis*) es desarrollada por el **Banco Interamericano de Desarrollo (BID)** con el propósito de **priorizar inversiones en infraestructura de transporte** a partir de un análisis simplificado del riesgo ante amenazas naturales, a escala nacional o regional. Se ejecuta como un toolbox de ArcGIS Pro que calcula, sobre una red vial y sus componentes, el daño físico y la pérdida por interrupción del tránsito.

El **BSA 2.0** está disponible en este repositorio. La metodología, la instalación y la guía de usuario se explican en el [sitio de documentación](https://joseafitoria0704.github.io/BSA2-Tool/). Versión en inglés de este archivo: [README-EN.md](README-EN.md).

![version](https://img.shields.io/badge/version-0.3.0-blue)

---

# ✨ Descripción

El análisis combina cuatro componentes:

| Componente | Qué representa |
| --- | --- |
| **Amenaza** | Intensidad de los eventos naturales para varios periodos de retorno: inundación fluvial, inundación costera, sismo, tsunami y licuefacción, con modificadores opcionales por cambio climático |
| **Exposición** | Red vial y sus componentes (tramos, puentes, túneles y drenajes), con costos de reposición y tránsito |
| **Vulnerabilidad** | Funciones de vulnerabilidad (relación media de daño) por taxonomía de activo y tipo de amenaza |
| **Criticidad** | Importancia funcional de cada tramo, que se estima con rutas alternas (algoritmo de Dijkstra) y costos de operación vehicular |

Con ellos la herramienta calcula, para cada activo:

- **DAE**, Daño Anual Esperado (*EAD*): daño físico directo a la infraestructura.
- **PAE**, Pérdida Anual Esperada (*EAL*): pérdida económica por la interrupción del tránsito.
- Un **índice de priorización** de activos.

Los resultados son capas en una geodatabase, con las que se pueden mapear los daños y las pérdidas y ordenar los activos por prioridad. La metodología define además la **PML** (Pérdida Máxima Probable), pero **la herramienta no la calcula**: se lee a mano de los campos `damage_*` y `loss_*` del periodo de retorno de diseño. La herramienta tampoco genera archivos de curvas de excedencia (las integra internamente para obtener el DAE y la PAE) ni publica dashboards.

El BSA 2.0 ya se aplicó en **República Dominicana**, **Costa Rica** y **El Salvador**. La herramienta es fruto del trabajo conjunto de las divisiones de **Transporte (TSP)**, **Gestión de Riesgo de Desastres (DRM)** y **Cambio Climático (CCS)** del BID.

## Módulos

| Módulo | Descripción |
| --- | --- |
| `toolbox/BSA2.py` | Motor de cálculo (script de ArcGIS Pro) |
| `toolbox/BSA2.atbx` | Toolbox que define los parámetros y enlaza el script |
| `data/FVU_BSA_V3.csv` | Funciones de vulnerabilidad |

---

# 📁 Estructura del repositorio

```
/
├── toolbox/
│   ├── BSA2.py               motor de cálculo
│   └── BSA2.atbx             definición del toolbox y de sus 14 parámetros
├── data/
│   └── FVU_BSA_V3.csv        funciones de vulnerabilidad
├── docs/                     sitio de documentación (ES: *.md, EN: *.en.md)
├── .github/workflows/        build.yml (SonarQube), docs.yml (sitio)
├── mkdocs.yml                configuración del sitio
├── requirements-docs.txt     dependencias para construir el sitio
├── sonar-project.properties  análisis de calidad de código (SonarQube)
├── README.md
├── README-EN.md
└── LICENSE.md
```

---

# ⚙️ Prerrequisitos

- Windows 10/11 (64 bits).
- ArcGIS Pro con licencia activa, que incluye el entorno de Python `arcgispro-py3`. El toolbox `BSA2.atbx` se guardó con ArcGIS Pro 3.4.

El script usa los siguientes paquetes, incluidos en ese entorno:

| Dependencia | Uso | Licencia |
| --- | --- | --- |
| [`arcpy`](https://pro.arcgis.com/es/pro-app/latest/arcpy/main/arcgis-pro-arcpy-reference.htm) (ArcGIS Pro, Esri) | Geoprocesamiento, lectura de capas y rásters | **Propietaria (Esri)**; requiere licencia de ArcGIS Pro |
| [`numpy`](https://numpy.org/) | Cálculo numérico | BSD-3-Clause |
| Biblioteca estándar de Python (`csv`, `re`, `os`, `heapq`, `ast`, `datetime`, `typing`, `collections`) | Utilidades | PSF |

ArcGIS Pro y `arcpy` son software propietario de Esri. El script no usa `arcpy.sa` ni activa extensiones de ArcGIS.

Instalación:

```bash
git clone https://github.com/joseafitoria0704/BSA2-Tool.git
```

En ArcGIS Pro, en el panel **Catalog**, haga clic derecho en **Toolboxes → Add Toolbox** y seleccione `toolbox/BSA2.atbx`. `BSA2.atbx` enlaza el script `BSA2.py` por ruta relativa, así que ambos archivos deben quedar en la misma carpeta.

---

# 🚀 Uso

1. Preparar las capas de exposición con sus atributos, los rásters de amenaza por periodo de retorno y las bases de vulnerabilidad y de costos.
2. Abrir la herramienta **BSA2** del toolbox y completar sus parámetros:

| # | Parámetro | Descripción |
| --- | --- | --- |
| 0 | `roads_path` | Red vial (obligatorio) |
| 1–3 | `bridge_path`, `tunnel_path`, `draina_path` | Puentes, túneles y drenajes (opcionales) |
| 4–8 | `fl_rive_raw`, `fl_coas_raw`, `ts_coas_raw`, `earthqu_raw`, `liquefa_raw` | Rásters de amenaza: inundación fluvial, costera, tsunami, sismo y licuefacción |
| 9 | `mod_tp_poly` | Polígono de modificadores por cambio climático (opcional) |
| 10 | `vulner_data` | Base de funciones de vulnerabilidad, por ejemplo `FVU_BSA_V3.csv` (obligatorio) |
| 11 | `operat_data` | Base de costos de operación vehicular, CSV `taxonomy,COV,OCU` (opcional) |
| 12 | `gdppca_doub` | PIB per cápita por día (opcional) |
| 13 | `road_segme` | Longitud de segmento en metros (obligatorio) |

3. Ejecutar.

El flujo completo es:

1. Muestreo de las amenazas sobre la red vial y sus componentes
2. Cálculo del daño y del Daño Anual Esperado (DAE) con las funciones de vulnerabilidad
3. Cálculo de la Pérdida Anual Esperada (PAE) con rutas alternas, si se ingresan los parámetros 11 y 12
4. Índice de priorización (`Priority`)
5. Escenarios de cambio climático, si se ingresa el parámetro 9
6. Escritura de las capas de resultados y del registro de la corrida

## Archivos de entrada

| Insumo (parámetro) | Formato | Contenido |
| --- | --- | --- |
| Red vial (`roads_path`, 0) | Capa de polilíneas | `ID_TRAMO`, `vul_f` (taxonomía de inundación), `vul_eq` (taxonomía sísmica), `rep_cost_k` (costo de reposición por kilómetro), TPDA por tipo de vehículo `T9`–`T15` |
| Puentes, túneles y drenajes (1–3) | Capas de puntos | `ID_TRAMO` (tramo al que pertenecen), `vul_f`, `vul_eq`, `rep_cost` (en la unidad monetaria de la corrida) |
| Amenazas (4–7) | Varios GeoTIFF por amenaza, uno por periodo de retorno | Tirante (m) para inundación, altura de ola (m) para tsunami y PGA para sismo. El periodo de retorno se toma del **último número del nombre del archivo** (`ri_h_<país>_100.tif` → Tr = 100) |
| Licuefacción (8) | Un GeoTIFF | Susceptibilidad en valores de 1 a 5. Modifica la función de vulnerabilidad sísmica |
| Cambio climático (9) | Capa de polígonos | Campos `TP###S#M` con los periodos de retorno modificados por escenario |
| Vulnerabilidad (10) | CSV, una fila por curva: `taxonomy,[intensidades],[valores]` | Ejemplo: `FL_RMD_H_TRNP,[0,0.2,0.5,1.5,50],[0,1,2,20,20]`. Ver `data/FVU_BSA_V3.csv` (60 curvas) |
| Costos de operación (11) | CSV `taxonomy,COV,OCU` | Costo de operación vehicular por km y ocupación promedio para `T9`–`T15`. |
| PIB per cápita por día (12) | Número | Valor del tiempo de las personas usuarias durante la interrupción |
| Longitud de segmento (13) | Número (m) | Distancia entre los puntos de muestreo sobre la red, por ejemplo 30 m |

## Archivos de salida (en `BSA2.gdb`)

| Salida | Contenido |
| --- | --- |
| `roads_results_<AAAAMMDD_HHMMSS>` | Red vial con los resultados por tramo, incluido el DAE de sus componentes |
| `bridges_results_<…>`, `tunnels_results_<…>`, `drainage_results_<…>` | Resultados por componente (solo si se ingresó la capa) |
| `Loc/run_config_<AAAAMMDD_HHMMSS>.loc` | Registro de los parámetros usados en la corrida |

Campos principales de las capas de resultados:

| Campo | Descripción |
| --- | --- |
| `damage_{amenaza}_{Tr}` y `loss_{amenaza}_{Tr}` | Daño físico y pérdida funcional por amenaza y periodo de retorno, en la unidad monetaria de los insumos |
| `DAE_{amenaza}`, `DAE` / `DAE_total` | Daño Anual Esperado por amenaza y total (en la red vial, `DAE_total` suma los componentes) |
| `PAE_{amenaza}`, `PAE_total` | Pérdida Anual Esperada por interrupción, por amenaza y total |
| `Priority` | Índice de priorización: `DAE_total + PAE_total` |
| `*_mod_{escenario}`, `Priority_mod_{escenario}` | Resultados bajo cada escenario de cambio climático (solo con el parámetro 9) |

---

# 📐 Descripción de módulos

## toolbox/BSA2.py

Un solo script con la función `main()` y funciones auxiliares agrupadas por etapa:

| Etapa | Funciones | Qué hacen |
| --- | --- | --- |
| Utilidades | `ensure_field`, `find_field`, `parse_TR_from_name`, `get_endpoints`, `create_consolidated_copy` | Gestión de campos y capas, lectura del Tr desde el nombre del ráster, copia de las capas a `BSA2.gdb` |
| Amenaza | `sample_raster_to_points`, `add_raster_field`, `liquefaction_once` | Muestreo de los rásters de amenaza y de licuefacción sobre la red y sus componentes |
| Exposición | `road_geometry` | Genera puntos de muestreo cada `road_segme` metros y su longitud tributaria |
| Vulnerabilidad y daño | `read_vul_db`, `build_vul_key`, `process_roads`, `process_component`, `create_damage_fields`, `write_damage_by_oid` | Lectura de las curvas, selección de la curva por taxonomía, amenaza y licuefacción, y cálculo del daño por evento |
| Riesgo | `compute_DAE_fields`, `compute_PAE_fields`, `sum_component_DAE_by_tramo` | Integración sobre los periodos de retorno para obtener el DAE y la PAE, y agregación por tramo |
| Criticidad | `dijkstra`, `read_taxonomy_csv`, `road_loss_analysis`, `tramo_dlt_from_roads`, `map_component_dlt_by_tramo` | Ruta alterna más corta al cortar cada tramo, costo diario de la interrupción (operación vehicular y tiempo de las personas) y asignación a los componentes |
| Cambio climático | `parse_tp_fields`, `apply_TRmods`, `compute_mod_totals` | Recalcula el DAE y la PAE con los periodos de retorno modificados de cada escenario |

El orden de `arcpy.GetParameterAsText(0…13)` en `main()` debe coincidir con el de los parámetros de `toolbox/BSA2.atbx`, que además declara 4 salidas derivadas (índices 14–17). La metodología de cada módulo se explica en la sección **Metodología** del sitio de documentación.

---

# 🧑‍🍳 Autores

La metodología y el motor de cálculo del BSA 2.0 los desarrollan las divisiones de **Transporte (TSP)**, **Gestión de Riesgo de Desastres (DRM)** y **Cambio Climático (CCS)** del **Banco Interamericano de Desarrollo**. El motor de cálculo es obra de Kenneth Otárola y el sitio de documentación, de Andrés Abarca.

### Liderazgo y gobernanza estratégica

| Rol | Persona |
|-----|---------|
| Patrocinador Ejecutivo TSP — Líder del programa | **Manuel Rodríguez** |
| Patrocinador Ejecutivo DRM — Líder del programa | **Ginés Suárez** |
| Asesor operacional TSP | **Gonzalo Rodríguez Valverde** |
| Asesor científico-económico senior | **Adrien Vogt-Schilb** |

### Dirección del producto BSA 2.0

| Rol | Persona |
|-----|---------|
| Coordinación general (DRM) — Dirección operativa | **María Alejandra Escovar** |
| Líder técnico funcional — SME hidrometeorológico | **Juan Camilo Olaya** |
| Coordinador técnico — Arquitectura y backend | **Kenneth Otárola** |

### Equipos de ejecución

**Bloque A — Desarrollo técnico y modelación**

| Persona | Rol |
|---------|-----|
| **Andrés Abarca** | SME multiamenaza y apoyo técnico en Q/A |
| **María Carolina Rogelis** | Líder de QA técnico y revisión experta hidrometeorológica |
| **Walter Cortés** | Líder GIS full-stack y experiencia de usuario |
| **Roque Rodas** | Líder técnico de modelación de exposición de infraestructura vial |
| **Joel Deplaen** | Líder metodológico en criticidad, vulnerabilidad social y modelación de redes |

**Bloque B — Investigación, datos y módulos especializados**

| Persona | Rol |
|---------|-----|
| **Mariam Peña** | Especialista en investigación aplicada, SIG y módulo de cadenas de valor |

**Bloque C — Adopción, articulación y aplicación en países**

| Persona | País / Rol |
|---------|-----------|
| **Benoit Lefevre** | República Dominicana — punto focal y sponsor operativo |
| **Fernando Quirós** | Costa Rica — especialista sectorial en exposición vial |
| **José Rodrigo Rendón** | El Salvador — punto focal y sponsor operativo |
| **Pablo Guerrero** | Trinidad y Tobago — punto focal y sponsor operativo |
| **Rodrigo Donoso** | Haití — punto focal y sponsor operativo |
| **Leydis** | Panamá — punto focal |

**Bloque D — Comunicación, difusión y diseño**

| Persona | Rol |
|---------|-----|
| **Mónica Gamboa** | Líder de comunicación estratégica y difusión |
| **Valmore Castillo** | Diseñador UX/UI y comunicación visual |

**Contacto del proyecto:** María Alejandra Escovar (DRM, BID).

---

# 🤝 Cómo contribuir

Haga un *fork*, proponga el cambio con un *pull request* y reporte los fallos en un *issue*, indicando la versión de ArcGIS Pro, los parámetros usados y el mensaje de error.

---

# 📑 Licencia

El software se distribuye bajo la Licencia de Software de Código Abierto del BID ([LICENSE.md](LICENSE.md)). La Documentación de Soporte y Uso está licenciada bajo Creative Commons CC-BY 4.0.

---

## Limitación de responsabilidades

El BID no será responsable, bajo circunstancia alguna, de daño ni indemnización, moral o patrimonial; directo o indirecto; accesorio o especial; o por vía de consecuencia, previsto o imprevisto, que pudiese surgir:

i. Bajo cualquier teoría de responsabilidad, ya sea por contrato, infracción de derechos de propiedad intelectual, negligencia o bajo cualquier otra teoría; y/o

ii. A raíz del uso de la Herramienta Digital, incluyendo, pero sin limitación de potenciales defectos en la Herramienta Digital, o la pérdida o inexactitud de los datos de cualquier tipo. Lo anterior incluye los gastos o daños asociados a fallas de comunicación y/o fallas de funcionamiento de computadoras, vinculados con la utilización de la Herramienta Digital.

## Acknowledgments / Reconocimientos

**Copyright © [2026]. Inter-American Development Bank ("IDB"). Authorized Use.**  
The procedures and results obtained based on the execution of this software are those programmed by the developers and do not necessarily reflect the views of the IDB, its Board of Executive Directors or the countries it represents.

**Copyright © [2026]. Banco Interamericano de Desarrollo ("BID"). Uso Autorizado.**  
Los procedimientos y resultados obtenidos con la ejecución de este software son los programados por los desarrolladores y no reflejan necesariamente las opiniones del BID, su Directorio Ejecutivo ni los países que representa.

### Support and Usage Documentation / Documentación de Soporte y Uso

**Copyright © [2026]. Inter-American Development Bank ("IDB").** The Support and Usage Documentation is licensed under the Creative Commons License CC-BY 4.0 license. The opinions expressed in the Support and Usage Documentation are those of its authors and do not necessarily reflect the opinions of the IDB, its Board of Executive Directors, or the countries it represents.

**Copyright © [2026]. Banco Interamericano de Desarrollo (BID).** La Documentación de Soporte y Uso está licenciada bajo la licencia Creative Commons CC-BY 4.0. Las opiniones expresadas en la Documentación de Soporte y Uso son las de sus autores y no reflejan necesariamente las opiniones del BID, su Directorio Ejecutivo ni los países que representa.
