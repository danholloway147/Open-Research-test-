# Halstock Wood Habitat Survey Report Dataset

## Overview
This dataset contains plant species abundance and environmental measurements collected across 45 quadrats along 9 transects, running perpendicular to East Okement River. It is composed of two linked CSV files.
Fieldwork was conducted on the 9th of August 2026. The weather at the time was 26oC, intermittent cloud and sun, with F0 winds under the Beaufort Scale.

## Files

### 1. Species_Data.csv
Species counts (or abundance scores) recorded per quadrat.

- **Rows:** 45 quadrats
- **Columns:**
  - `plot_id` – unique identifier for each quadrat (format: `T{transect}_Q{quadrat}`, e.g. `T1_Q1`)
  - `transect` – transect number (1–9)
  - `quadrat` – quadrat number within the transect
  - 26 species columns (scientific names), each containing a numeric abundance value (0 = absent).
* Blechnum spicant: number of individuals recorded of this species
* Ilex aquifolium: number of individuals recorded of this species
* Hedera helix: number of individuals recorded of this species
* Geum urbanum: number of individuals recorded of this species
* Oxalis acetosella: number of individuals recorded of this species
* Dryopteris carthusiana: number of individuals recorded of this species
* Fagus sylvatica: number of individuals recorded of this species
* Rubus fruticosus: number of individuals recorded of this species
* Pteridium aquilinum: number of individuals recorded of this species
* Lonicera periclymenum: number of individuals recorded of this species
* Quercus petraea: number of individuals recorded of this species
* Dryopteris filix-mas: number of individuals recorded of this species
* Brachypodium sylvaticum: number of individuals recorded of this species
* Ranunculus repens: number of individuals recorded of this species
* Mentha arvensis: number of individuals recorded of this species
* Galium palustre: number of individuals recorded of this species
* Pilularia globulifera: number of individuals recorded of this species
* Oenanthe crocata: number of individuals recorded of this species
* Athyrium filix-femina: number of individuals recorded of this species
* Plantago major: number of individuals recorded of this species
* Viola riviniana: number of individuals recorded of this species
* Vaccinium myrtillus: number of individuals recorded of this species
* Luzula sylvatica: number of individuals recorded of this species
* Sedum anglicum: number of individuals recorded of this species
* Festuca altissima: number of individuals recorded of this species
* Lotus corniculatus: number of individuals recorded of this species

### 2. Env_Factors.csv
Environmental variables recorded at the same 45 quadrats.

- **Rows:** 45 quadrats (one row per `plot_id`, matching Species_Data.csv)
- **Columns:**
  - `plot_id` – unique quadrat identifier (joins to Species_Data.csv)
  - `transect` – transect number (1–9)
  - `distance_from_river_m` – distance of the quadrat from East Okement River, in metres (observed values: 0, 5, 10, 20, 40)
  - `soil_moisture_mg_g` – soil moisture content (mg water per g soil)
  - `soil_ph` – soil pH
  - `canopy_cover_pct` – percentage canopy cover overhead (0–100)

## Linking the Files
files share the `plot_id` (and `transect`) columns, allowing them to be joined for analyses relating species composition to environmental gradients 

