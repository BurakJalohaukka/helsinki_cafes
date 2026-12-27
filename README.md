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

![District chart: images/cafes_per_district.png]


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


