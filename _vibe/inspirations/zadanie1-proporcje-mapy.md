# Zadanie 1: proporcje mapy (31.12.2026), mapa NIE zmieniona

## Metoda
Pozycje przystanków z `map-stops.json` (globalnie = kafel*300 + x/y) porównane ze współrzędnymi przystanków z OpenStreetMap.
To dzisiejsze słupki, nie z 2008: błąd rzędu 100-200 m na punkt.

| Punkt | lat | lon |
|---|---|---|
| Winnica 01 | 52.3406 | 20.9469 |
| Henryków 03 | 52.3339 | 20.9602 |
| Nowodwory | 52.3342 | 20.9423 |
| Hanki Ordonówny 02 | 52.3333 | 20.9364 |
| Mehoffera 04 | 52.3228 | 20.9448 |
| Żerań FSO | 52.2912 | 21.0008 |
| Metro Marymont | 52.2720 | 20.9705 |

## Wyniki
| Odcinek | mapa m | realnie m | azymut mapa | azymut realny |
|---|---|---|---|---|
| Nowodwory - Mehoffera | 1314 | 1280 | 173 | 172 |
| Nowodwory - Henryków | 1497 | 1219 | 80 | 92 |
| Nowodwory - Żerań FSO | 6649 | 6224 | 172 | 140 |
| Marymont - Żerań FSO | 3611 | 2969 | 86 | 44 |

- Długości: głównie w granicach 3-7%, wyjątki ok. +22% (Henryków, Marymont-Żerań).
- Kierunki: lokalnie Nowodwory pasują, korytarz Modlińskiej jest na mapie prawie N-S (realnie ok. NW-SE),
  a most Grota W-E (realnie odcinek Marymont-Żerań idzie ku NE).
- Najlepsza jedna transformacja (bez Młocin i zajezdni): skala 0.92, obrót 36 st., RMS 450 m, max 776 m.
- Przystanki Metro Młociny i Zajezdnia Żoliborz stoją w miejscu bez splinów, więc pominięte.

## Plan, gdyby robić to etapami
1. Dostarczyć podkład: eksport OSM (.osm/.geojson) rejonu, najlepiej ze stanem z 2008.
2. Ustalić skalę 1:1 i punkt zaczepienia (Nowodwory, tam układ jest najbliższy prawdy).
3. Po jednym odcinku na zadanie: Modlińska (Henryków - Żerań), potem most Grota, potem Marymont.
4. Po każdym etapie w edytorze: teren, łączenia splinów, ścieżki, trasy i rozkłady (TTData).

## Etap 2 (31.12.2026): mapa ZMIENIONA, tylko Modlińska / Tarchomin / Nowodwory
- Pas y -3345..-2760 (globalnie, y = kafel*300 + lokalne) ściśnięty o 300 m, bez przystanków w środku.
- Wszystko na południe przesunięte o +1 kafel (nazwy kafli, `global.cfg`, teren). NafasoTower zostaje na miejscu.
- Splajny zachowują ID i połączenia (13540 styków sprawdzonych). Zaktualizowane TTData i przyczepienia do splajnów.
- Usunięte `.rdy` przeliczonych kafli (OMSI wygeneruje je ponownie).
- Do sprawdzenia w edytorze: Światowida i ukośna droga w pasie, okolice NafasoTower, mapa świetlna (LM) przy szwie.
- Dalej za długie: Henryków - Obrazkowa (ok. 500 m) i kierunek Modlińskiej (obrót).
