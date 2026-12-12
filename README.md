# Napo Malpica

*Read a short summary in [English](#english)*

Biólogo con máster en Gestión Ambiental (*Université Savoie Mont Blanc*), vivo en París. Trabajo con SIG, imágenes de satélite y Python en temas de biodiversidad, ordenamiento territorial y clima urbano.

- **Tarjeta digital (FR / EN):** [napomalpica.github.io](https://napomalpica.github.io)
- **LinkedIn:** [Napo Malpica](https://www.linkedin.com/in/napole%C3%B3n-malpica-3355a512b/)
- **Correo:** [napomalpica@gmail.com](mailto:napomalpica@gmail.com)

---

## Herramientas

| Área | Tecnologías |
| :--- | :--- |
| **SIG y bases de datos** | QGIS, ArcGIS, PostgreSQL / PostGIS (`EPSG:2154`, GiST, `ST_Touches`) |
| **Teledetección** | Google Earth Engine (Python y JavaScript), Landsat 8/9, Sentinel-1/2, SRTM, ERA5-Land |
| **Datos y mapas web** | Python (`GeoPandas`, `pandas`, `Shapely`, `rasterio`, `Streamlit`), R, Power BI, Leaflet, MapLibre GL |
| **Gestión ambiental** | Biodiversidad, indicadores territoriales (ZAN), economía circular |

---

## Proyectos

### 1. [Flora Vascular de Venezuela](https://github.com/napomalpica/flora-venezuela-explorer) ([abrir web](https://flora-venezuela-explorer.pages.dev))
*Proyecto principal, en desarrollo (ES / EN)*

Catálogo digital y mapa interactivo de las plantas vasculares de Venezuela. Estoy cruzando bases de datos internacionales (WCVP/POWO de Kew, GBIF, PteridoPortal, UICN) con el *Nuevo Catálogo* nacional, los libros rojos y más de 80 publicaciones botánicas que reviso y transcribo.

Hasta ahora reúne más de **19 400 especies aceptadas** y **167 900 registros GPS** depurados. Cada dato muestra su fuente por separado para poder verificarlo. La web permite buscar especies, abrir fichas y consultar cualquier zona (estados, cuencas, áreas protegidas o un polígono subido por el usuario).

`Python (pandas, GeoPandas, Shapely, rasterio)` · `QGIS` · `MapLibre GL` · `Turf.js` · `GitHub Actions`

<a href="https://flora-venezuela-explorer.pages.dev">
  <img src="https://raw.githubusercontent.com/napomalpica/flora-venezuela-explorer/main/.github/capturas/mapa.webp" alt="Flora Vascular de Venezuela: mapa interactivo" width="760">
</a>

---

### 2. [Observatoire ZAN, Île-de-France](https://github.com/napomalpica/zan-land-consumption-france) ([abrir web](https://napomalpica.github.io/zan-land-consumption-france/))
*En francés*

Mapa web público y scripts en PostGIS y GeoPandas sobre el consumo de suelo en las **1 266 comunas de Île-de-France** (2011-2021), siguiendo el marco francés *Zéro Artificialisation Nette* (ZAN). Trae comparador de fotos aéreas del IGN (antes y después), 1 002 friches de Cartofriches, un simulador y una ficha comunal en PDF.

`PostgreSQL / PostGIS` · `Python (GeoPandas)` · `Leaflet` · `IGN Géoplateforme` · `Cerema`

<a href="https://napomalpica.github.io/zan-land-consumption-france/">
  <img src="https://raw.githubusercontent.com/napomalpica/zan-land-consumption-france/main/assets/observatoire_zan_swipe.png" alt="Observatoire ZAN Île-de-France" width="760">
</a>

---

### 3. [Îlots de chaleur urbains, Paris (2016-2026)](https://github.com/napomalpica/urban-heat-island-analytics)
*En francés*

Análisis satelital y visor en Streamlit para los **20 *arrondissements* de París** (2016-2026). Junta temperatura de superficie (Landsat 8/9), vegetación (Sentinel-2), datos climáticos (ERA5-Land) y población (WorldPop) para ver qué zonas están más expuestas al calor, junto con un tablero preliminar en Power BI.

`Python` · `Google Earth Engine` · `Landsat 8/9` · `Sentinel-2` · `Streamlit` · `Power BI`

<a href="https://github.com/napomalpica/urban-heat-island-analytics">
  <img src="https://raw.githubusercontent.com/napomalpica/urban-heat-island-analytics/main/assets/paris_uhi_vulnerability_overview.png" alt="Îlots de chaleur urbains a Paris" width="760">
</a>

---

### 4. [Territorio Kayapó: dificultad del terreno](https://github.com/napomalpica/Kayapo_Territory)
*ES / EN*

Mapa a 90 m hecho en Google Earth Engine y QGIS para el noreste del territorio Kayapó (Pará, Brasil). Combina pendiente, humedad del suelo, relieve e hidrología en un índice de 0 a 100 pensado para planificar recorridos a pie.

`Google Earth Engine (JavaScript)` · `SRTM` · `Sentinel-1/2` · `JRC GSW` · `QGIS`

<a href="https://github.com/napomalpica/Kayapo_Territory">
  <img src="https://raw.githubusercontent.com/napomalpica/Kayapo_Territory/main/assets/kayapo_terrain_difficulty_preview.jpg" alt="Territorio Kayapó: mapa de dificultad del terreno" width="760">
</a>

---

<a id="english"></a>

## English

Biologist with an M.Sc. in Environmental Management (*Université Savoie Mont Blanc*), based in Paris. I work with GIS, satellite imagery, and Python on biodiversity, land use, and urban climate data.

- **[Flora Vascular de Venezuela](https://github.com/napomalpica/flora-venezuela-explorer)** ([live site](https://flora-venezuela-explorer.pages.dev)): main project, in active development. Digital catalogue and interactive map of Venezuela's vascular plants built by cross-checking global databases (Kew's WCVP/POWO, GBIF, PteridoPortal, IUCN) with the national catalogue, Red Books, and 80+ botanical publications. Includes 19,400+ accepted species and 167,900+ verified GPS records, with every source kept separate.
- **[Observatoire ZAN, Île-de-France](https://github.com/napomalpica/zan-land-consumption-france)** ([live site](https://napomalpica.github.io/zan-land-consumption-france/)): public web map and PostGIS/GeoPandas scripts covering 1,266 communes under France's *Zéro Artificialisation Nette* framework (in French).
- **[Îlots de chaleur urbains, Paris (2016-2026)](https://github.com/napomalpica/urban-heat-island-analytics)**: satellite data pipeline (Landsat 8/9, Sentinel-2, ERA5-Land, WorldPop), Streamlit app, and Power BI prototype for Paris's 20 *arrondissements* (in French).
- **[Kayapó Territory](https://github.com/napomalpica/Kayapo_Territory)**: 90 m terrain difficulty map in Google Earth Engine and QGIS for north-eastern Pará, Brazil.

**Contact (FR / EN):** [napomalpica.github.io](https://napomalpica.github.io) · [LinkedIn](https://www.linkedin.com/in/napole%C3%B3n-malpica-3355a512b/) · [napomalpica@gmail.com](mailto:napomalpica@gmail.com)
