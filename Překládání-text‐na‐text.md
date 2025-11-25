# Transparentnost překladu
- Překlad je tak kvalitní jaké je množství vstupních dat.
- **Zvýraznění překladu** - je-li v nastavení zapnuto - zvýrazní přeložené části textu
- Jsme s kvalitou překladu transparentní. (Q) s číslem označuje kvalitu překladu. Číslo udává odhad % počtu dobře přeložených slov ze všech. se pohybuje od 0 do 99, přičemž větší znamená lepší kvalitu překladu.

# Technicky jak funguje
Bohužel v našem případě nešlo použít k překládání umělou inteligenci (AI), neboť jsme měli nedostatek vstupních dat k natrénování (potřeba aspoň tak 2 knihy na AI překlad) a také jsou různě formátovaná (různé přepisy) či nezdigitalizovaná (rastrová). Překlad probíhá offline, pomocí JavaSkriptu.
## Skupiny slov
1. je-li věta v databázi nalezená, nahradí se tou v databázi
2. je-li fráze v databázi nalezená, nahradí se tou v databázi
## Vzory vět
3. je-li věta (pattern) v databázi nalezená, nahradí se tou v databázi
4. je-li fráze (pattern) v databázi nalezená, nahradí se tou v databázi
## Slova
5. je-li slovo (typu part of speech) v databázi nalezeno, nahradí se tou v databázi
6. je-li slovo (typu unknown) v databázi nalezeno, nahradí se tou v databázi
## Písmena
7. je-li skupina písmen nebo písmeno v databázi nalezeno, nahradí se tou v databázi (mOUka>mÓka)