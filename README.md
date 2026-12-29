# Cafe Distribution Across Helsinki Districts

*An analysis of coffee-shop locations using OpenStreetMap data*


## 1. Introduction

Personal project using Open Street Maps for cafe distribution in Helsinki and concentration.

The questions this project tries to address are:  

1. Where do cafes concentrate, at district level?
2. Which streets carry the heaviest cafe traffic and how concentrated is the pattern?
3. Are cafes clustered around identifiable centres, and how tightly spaced are they?

In this project volunteer-collected OpenStreetMap (OSM) data was used. So it measures where cafes are *recorded*, not necessarily every cafe in the city.

## 2. Data and method

**Data.** Cafes were fetched from OpenStreetMap using two tags: 'amenity=cafe' and 'shop=coffee_shop'. District boundaries are OSM's administrative polygons at 'admin_level=10' (kaupunginosat), filtered to boundaries inside the Helsinki municipal polygon. The resulting dataset covers **471 cafes across 59 Helsinki districts** (50 district with at least one cafe and 9 with none).

**Method.**

- Cafes mapped as building footprints were converted to interior points so all features could be treated consistently.
- Cafes were spatially joined to districts ('within' predicate) to assign each cafe to a district.
- **DBSCAN clustering** (eps = 120 m, minimum 6 cafes) was applied in a projected metric coordinate system (ETRS-TM35FIN) to identify contiguous cafe clusters.
- Street-level counts use the 'addr:street' tag; **325 of 471 cafes(69%)** carry a street address city-wide, rising to **72%** in the top districts.
- Nearest-neighbour distances between cafes were computed in metres to quantify spacing.

**Reproducability.** All data was fetched programmatically (OSMnx + Overpass API); every figure and table in this report regenerates from the accompanying script.

### 3.1 Cafes concentrate heavily in the city centre

The two central districts dominate: **Kluuvi (63 cafes) and Kamppi (62)** together hold 125 cafes - **27% of all cafes in Helsinki* just in two districts

| Rank | District | Cafés |
|---|---|---|
| 1 | Kluuvi | 63 |
| 2 | Kamppi | 62 |
| 3 | Pasila | 24 |
| 4 | Punavuori | 22 |
| 5 | Kallio | 21 |
| 6 | Kruununhaka | 19 |
| 7 | Taka-Töölö | 19 |
| 8 | Vartiokylä | 16 |

The top eight districts hold **246 cafes, 52% of the city total**, while 26 of the 59 districts have five or fewer.

![District chart](images/cafes_per_district.png)

![All cafes pinned](images/cafes_pins.png)

[Helsinki Coffee Guide Website](https://coffeeguide.fi/en/cafes/helsinki/) records 340 coffee shops in Helsinki. Majority of the cafes found in this project is also found in their list and some more. This is probably due to their focus being on specialy coffee and roasteries. 


### 3.2 A handful of streets carry a large share of cafes

Across Helsinki, 183 distinct streets have address-tagged cafes. Busiest are:

| Street | Cafés | District |
|---|---|---|
| Mannerheimintie | 15 | Kamppi/Kluuvi corridor |
| Fredrikinkatu | 12 | Kamppi |
| Aleksanterinkatu | 12 | Kluuvi |
| Pohjoisesplanadi | 7 | Kluuvi |
| Hämeentie | 7 | Kallio |

Within the top-eight districts, concentration is sharper: the **top 5 streets hold 28%** of address-tagged cafes (49 of 176) and the **top 10 hold 43%**. At the other end, **39 of 73 streets have exactly one cafe** - pattern is few dense corridorrs plus a long tail of single-cafe side streets.

**add an image?**

### 3.3 Eight DBSCAN clusters capture the city's cafe cores

City-wide DBSCAN identified **8 clusters covering 149 of 471 cafes (32%)**. The two dominant clusters alone contain 99 cafes - **21% of all cafes in Helsinki**:

- **Kluuvi centre (60 cafes)** - are on Aleksanterinkatu, Pohjoisesplanadi and Kaivokatu, i.e. the central railway station - **Kamppi (39 cafes)** - around Mannerheimintie. Annankatu and Frederikinkatu.

Outside the centre, distinct clusters appear at **Pasila** (two clusters, 12 and 6 cafes), Punavuori (10 around Pursimiehenkatu), **Vartiokylä** (8, along Itäkatu) and Kamppi/Kallio edge cluster (7, Frederikinkatu).

![Top 8 districts pins](images/cafes_pins_top.png)

### 3.4 Cafes in the core are shoulder-to-shoulder

Nearest-neighbour distances in the top eight districts: 

- **Median: 36m**
- Mean: 72 m
- 10th percentile: 10 m
- 90th percentile : 128 m

A median of 36 m means the typical cafe in the core has its closest competitor is nearby and 10% of cafes have another cafe within 10 m.

### 3.5 Case area: Etu-Töölö and Taka-Töölö

The two districts hold **31 cafes** (Etu-Töölö 12, Taka-Töölö 19). Taka-Töölö outperforms its neighbour despite being more residential, reflecting its Olympic Stadium / Töölöntori area. Runeberginkatu (4 cafes) is the area's busiest street.

The street-level pin map (cafes_pins_toolo.png) shows cafes distributed along district's main roads rather than forming a single node like city centre.

![Töölö Area pin map](images/cafes_pins_toolo.png)

## Figures

| File | Content |
|---|---|
| cafes_per_district.png | Café count per district (bar chart) |
| cafes_hexbin.png | City-wide density (log count per hexagon) |
| cafes_clusters.png | DBSCAN clusters, city-wide |
| cafes_hexbin_top.png | Density in the top-8 districts |
| cafes_clusters_top.png | Clusters in the top-8 districts |
| cafes_pins_top.png | One dot per café, top-8 districts, street basemap |
| cafes_pins_toolo.png | One dot per café, Etu-/Taka-Töölö, street basemap |
| cafes_pins.png | One dot per café, all of Helsinki, street basemap |

Full tables are provided as CSV: cafés with district assignment (`cafes_with_district.csv`), counts per district and per street, and cluster summaries.

## 5. Limitations

- **OSM completeness varies geographically.** A district with zero recorded cafés may have unmapped cafés rather than no cafés. Districts central Helsinki are relatively well mapped; peripheral areas less so.
- **Snapshot in time.** OSM data changes continuously; counts reflect the fetch date of the analysis.
- **Cluster parameters are judgment calls.** eps = 120 m / min 6 cafés produce the reported clusters; different values would merge or split them. The conclusions about the two dominant centre clusters are robust to reasonable variation.
- **`shop=coffee_shop` and chains.** The café definition follows OSM tagging conventions, which include coffee-shop chains; indoor-only kiosks inside department stores may be underrepresented.

## 6. Data sources and credits

- **Café locations and district boundaries:** © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), data licensed under the Open Database License (ODbL). Fetched via the Overpass API using OSMnx.
- **Street basemaps in the pin-map figures:** © OpenStreetMap contributors, © CARTO (CARTO Positron raster tiles).
- Geocoding and routing libraries: OSMnx, GeoPandas, scikit-learn (DBSCAN), contextily, Matplotlib.

*Figure captions in this report should carry: "Basemap © OpenStreetMap contributors, © CARTO. Data: © OpenStreetMap contributors (ODbL)." for any map reproduced from the pin maps; plain "© OpenStreetMap contributors (ODbL)" for plots derived only from OSM data (bar chart, hexbin, cluster maps).*

