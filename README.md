# GIS Metropolitan ZMC – versiune open (test)

Platformă WebGIS de test cu datele **GIS Metropolitan** ale Zonei Metropolitane Cluj (20 de UAT-uri), construită exclusiv cu software open source.

Realizată la Facultatea de Geografie, Universitatea Babeș-Bolyai, ca termen de comparație cu versiunea din ArcGIS Online.

## Conținut

- `index.html` – aplicația: pagină de start, hartă interactivă, 4 hărți tematice, existent vs propus (glisor), Participă, Exemple (demonstrativ)
- `config.js` – lista straturilor, grupele pe domenii, denumirile și aliasurile câmpurilor
- fișierele `.geojson` și `.pmtiles` – 51 de straturi vectoriale (GeoJSON pentru straturile mici, PMTiles pentru cele mari) + `indicatori_uat.geojson`

## Date și licențe

- Date: ADI Zona Metropolitană Cluj – GIS Metropolitan (clujmet.ro/gis). Convertite din geodatabase fără modificarea valorilor (doar reproiectare în WGS84 și eliminarea coordonatei Z).
- Puncte de interes, farmacii, clădiri cu nume: © contribuitori OpenStreetMap, licență ODbL.
- Harta de bază: © contribuitori OpenStreetMap (tile.openstreetmap.org), pentru utilizare de test.
- Pagina „Exemple (demonstrativ)” conține indicatori calculați automat din straturile de mai sus; nu sunt date oficiale ale ZMC.

## Tehnologii

MapLibre GL JS 4.7.1 · PMTiles 3.2.1 · găzduire statică (GitHub Pages).

## Publicare

Repository public → **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save**.
