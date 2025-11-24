# Technický popis
Vzhledem k tomu že data jsou struktována, každý překlad je Geograficky označen (GPS), tak se dá poměrně lehce vytvořit generátor map.
Generování probíhá na principu prohledání databáze nářečních slov, frází, ... a následného lokálního generování <canvas> obrázku pomocí prohlížeče (javascriptu).

# Export
Podporujeme exporty bodů s překlady. Data je možné volně exportovat, v rámci zachování licence (a licencí od zdrojů dat - viz 'i' v kolečku u každého překladu).
### Není součástí
- **Hranice** nejsou exportované, ale můžete si je v GISu dodělat, např. po mapovém importu GeoJSON, např. ArcGIS [Create Thiessen Polygons](https://pro.arcgis.com/en/pro-app/latest/tool-reference/analysis/create-thiessen-polygons.htm).
- **Pokladová mapa** regionů taktéž není součástí exportu, ale můžete ji zgeoreferencovat, budete-li chtět.