# Nastavení
- Nastavená transkripce (v menu nastavení) je aplikována na celou mapu.
- Upřesnění slova (typ slova, číslo, pád) viz inspirace v návrhách
- více nastavení v **Rozšířená tvorba map**
- Možná přibude možnost změnit pozadí vygenerovaných map. (např nářeční podle Bartoše, ...)

# Technický popis
Vzhledem k tomu že data jsou struktována, každý překlad je Geograficky označen (GPS), tak se dá poměrně lehce vytvořit generátor map.
Generování probíhá na principu prohledání databáze nářečních slov, frází, ... a následného lokálního generování <canvas> obrázku pomocí prohlížeče (javascriptu).

# Export
Podporujeme exporty bodů s překlady. Data je možné volně exportovat, v rámci zachování licence (a licencí od zdrojů dat - viz 'i' v kolečku u každého překladu).
### Není součástí
- **Hranice** nejsou exportované, ale můžete si je v GISu dodělat, např. po mapovém importu GeoJSON, např. ArcGIS [Create Thiessen Polygons](https://pro.arcgis.com/en/pro-app/latest/tool-reference/analysis/create-thiessen-polygons.htm).
- **Pokladová mapa** regionů taktéž není součástí exportu, ale můžete ji zgeoreferencovat, budete-li chtět.