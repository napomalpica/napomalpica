# Napo Malpica

*Read a short summary in [English](#english)*

Biólogo con máster en Gestión Ambiental (*Université Savoie Mont Blanc*), basado en París. Trabajo con SIG, teledetección y análisis de datos aplicados a la biodiversidad, al territorio y al clima urbano.

- **Tarjeta digital y portafolio (FR / EN):** [napomalpica.github.io](https://napomalpica.github.io)
- **LinkedIn:** [Napo Malpica](https://www.linkedin.com/in/napole%C3%B3n-malpica-3355a512b/)
- **Correo:** [napomalpica@gmail.com](mailto:napomalpica@gmail.com)

---

## Herramientas

| Área | Tecnologías |
| :--- | :--- |
| **SIG y bases espaciales** | QGIS, ArcGIS, PostgreSQL / PostGIS (`EPSG:2154`, GiST, `ST_Touches`) |
| **Teledetección** | Google Earth Engine (Python y JavaScript), Landsat 8/9, Sentinel-1/2, SRTM, ERA5-Land |
| **Datos y cartografía web** | Python (`GeoPandas`, `pandas`, `Shapely`, `rasterio`, `Streamlit`), R, Power BI, Leaflet, MapLibre GL |
| **Gestión ambiental** | Biodiversidad, indicadores territoriales (ZAN), economía circular |

---

## Proyectos

### 1. [Flora Vascular de Venezuela](https://github.com/napomalpica/flora-venezuela-explorer) · [Abrir explorador](https://flora-venezuela-explorer.pages.dev)
*Proyecto principal · en desarrollo activo · ES / EN*

Catálogo digital y mapa interactivo de las plantas vasculares de Venezuela. El proyecto cruza bases de datos internacionales (WCVP/POWO de Kew, GBIF, PteridoPortal, UICN) con el *Nuevo Catálogo* nacional, libros rojos y más de 80 publicaciones botánicas revisadas y transcritas para saber qué especies hay en el país y dónde se han registrado.

Hoy reúne más de **19 400 especies aceptadas** y **167 900 registros GPS** depurados. Cada dato conserva su fuente por separado para poder verificarlo, e incluye fichas por especie, análisis por áreas (estados, cuencas, áreas protegidas o polígonos propios) y controles automáticos en GitHub Actions.

`Python (pandas, GeoPandas, Shapely, rasterio)` · `QGIS` · `MapLibre GL` · `Turf.js` · `GitHub Actions`

<a href="https://flora-venezuela-explorer.pages.dev">
  <img src="https://raw.githubusercontent.com/napomalpica/flora-venezuela-explorer/main/.github/capturas/mapa.webp" alt="Flora Vascular de Venezuela — Mapa interactivo" width="760">
</a>

---

### 2. [Observatoire ZAN — Île-de-France](https://github.com/napomalpica/zan-land-consumption-france) · [Abrir aplicación](https://napomalpica.github.io/zan-land-consumption-france/)
*En francés*

Aplicación web pública y pipeline en PostGIS / GeoPandas que analiza el consumo de suelo en las **1 266 comunas de Île-de-France** (2011–2021) bajo el marco francés *Zéro Artificialisation Nette* (ZAN). Incluye comparador aéreo Antes / Después con la Géoplateforme IGN, 1 002 friches de *Cartofriches*, simulador interactivo y ficha comunal en PDF.

`PostgreSQL / PostGIS` · `Python (GeoPandas)` · `Leaflet` · `IGN Géoplateforme` · `Cerema`

<a href="https://napomalpica.github.io/zan-land-consumption-france/">
  <img src="https://raw.githubusercontent.com/napomalpica/zan-land-consumption-france/main/assets/observatoire_zan_swipe.png" alt="Observatoire ZAN Île-de-France" width="760">
</a>

---

### 3. [Îlots de chaleur urbains — Paris (2016–2026)](https://github.com/napomalpica/urban-heat-island-analytics)
*En francés*

Análisis satelital y visor web en Streamlit sobre los **20 *arrondissements* de París** (2016–2026). Cruza temperatura de superficie (Landsat 8/9), vegetación (Sentinel-2), clima (ERA5-Land) y población (WorldPop) para calcular un índice de vulnerabilidad térmica y alimentar un prototipo en Power BI.

`Python` · `Google Earth Engine` · `Landsat 8/9` · `Sentinel-2` · `Streamlit` · `Power BI`

<a href="https://github.com/napomalpica/urban-heat-island-analytics">
  <img src="https://raw.githubusercontent.com/napomalpica/urban-heat-island-analytics/main/assets/paris_uhi_vulnerability_overview.png" alt="Îlots de chaleur urbains — Paris" width="760">
</a>

---

### 4. [Territorio Kayapó — Índice de dificultad del terreno](https://github.com/napomalpica/Kayapo_Territory)
*ES / EN*

Modelo multicriterio a 90 m en Google Earth Engine (pendiente, humedad del suelo, curvatura e hidrología) combinado con capas de contexto en QGIS para evaluar la accesibilidad a pie en el noreste del territorio Kayapó (Pará, Brasil).

`Google Earth Engine (JavaScript)` · `SRTM` · `Sentinel-1/2` · `JRC GSW` · `QGIS`

<a href="https://github.com/napomalpica/Kayapo_Territory">
  <img src="https://raw.githubusercontent.com/napomalpica/Kayapo_Territory/main/assets/kayapo_terrain_difficulty_preview.jpg" alt="Territorio Kayapó — Índice de dificultad del terreno" width="760">
</a>

---

<a id="english"></a>

## English

Biologist with an M.Sc. in Environmental Management (*Université Savoie Mont Blanc*), based in Paris. I work with GIS, remote sensing, and environmental data across biodiversity, land-use planning, and urban climate.

- **[Flora Vascular de Venezuela](https://github.com/napomalpica/flora-venezuela-explorer)** ([live explorer](https://flora-venezuela-explorer.pages.dev)) — Main project *(active development)*. Digital catalogue and interactive map of Venezuela's vascular plants, built by cross-checking global databases (Kew's WCVP/POWO, GBIF, PteridoPortal, IUCN) with the national catalogue, Red Books, and 80+ regional botanical publications. Covers 19,400+ accepted species and 167,900+ verified GPS records, keeping every source separate and traceable.
- **[Observatoire ZAN — Île-de-France](https://github.com/napomalpica/zan-land-consumption-france)** ([live app](https://napomalpica.github.io/zan-land-consumption-france/)) — Public web map and PostGIS / GeoPandas pipeline covering 1,266 communes under France's *Zéro Artificialisation Nette* framework *(in French)*.
- **[Îlots de chaleur urbains — Paris (2016–2026)](https://github.com/napomalpica/urban-heat-island-analytics)** — Multi-sensor satellite pipeline (Landsat 8/9, Sentinel-2, ERA5-Land, WorldPop), Streamlit observatory, and Power BI prototype for Paris's 20 *arrondissements* *(in French)*.
- **[Kayapó Territory](https://github.com/napomalpica/Kayapo_Territory)** — 90 m terrain difficulty model in Google Earth Engine and QGIS support layers for north-eastern Pará, Brazil.

**Portfolio & contact (FR / EN):** [napomalpica.github.io](https://napomalpica.github.io) · [LinkedIn](https://www.linkedin.com/in/napole%C3%B3n-malpica-3355a512b/) · [napomalpica@gmail.com](mailto:napomalpica@gmail.com)
