# Bulgaria — OpenStreetMap places and cities

The named places and the cities of **Bulgaria** (BG), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 64,998 places in 9 part(s) of this repository
- 9,835 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **27 cities**, **231 towns** and 9,577 smaller settlements, 9,835 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Благоевград | city | 42.0111 | 23.0907 |
| Бургас | city | 42.4937 | 27.4721 |
| Варна | city | 43.2074 | 27.9167 |
| Велико Търново | city | 43.0821 | 25.6321 |
| Видин | city | 43.9857 | 22.8772 |
| Враца | city | 43.2028 | 23.5480 |
| Габрово | city | 42.8710 | 25.3158 |
| Добрич | city | 43.5688 | 27.8297 |
| Кърджали | city | 41.6437 | 25.3722 |
| Кюстендил | city | 42.2810 | 22.6890 |
| Ловеч | city | 43.1350 | 24.7154 |
| Монтана | city | 43.4089 | 23.2203 |
| Пазарджик | city | 42.1884 | 24.3318 |
| Перник | city | 42.6092 | 23.0310 |
| Плевен | city | 43.4090 | 24.6180 |
| Пловдив | city | 42.1418 | 24.7499 |
| Разград | city | 43.5258 | 26.5231 |
| Русе | city | 43.8480 | 25.9542 |
| Силистра | city | 44.1183 | 27.2600 |
| Сливен | city | 42.6818 | 26.3153 |
| Смолян | city | 41.5754 | 24.7127 |
| София | city | 42.6977 | 23.3217 |
| Стара Загора | city | 42.4248 | 25.6258 |
| Търговище | city | 43.2468 | 26.5723 |
| Хасково | city | 41.9346 | 25.5557 |
| Шумен | city | 43.2704 | 26.9247 |
| Ямбол | city | 42.4839 | 26.5106 |
| Corabia | town | 43.7750 | 24.5060 |
| Айтос | town | 42.7019 | 27.2520 |
| Аксаково | town | 43.2586 | 27.8174 |
| Алфатар | town | 43.9440 | 27.2870 |
| Антоново | town | 43.1498 | 26.1617 |
| Априлци | town | 42.8408 | 24.9134 |
| Ардино | town | 41.5810 | 25.1338 |
| Асеновград | town | 42.0074 | 24.8763 |
| Ахелой | town | 42.6486 | 27.6477 |
| Ахтопол | town | 42.0996 | 27.9434 |
| Балчик | town | 43.4049 | 28.1681 |
| Банкя | town | 42.7101 | 23.1465 |
| Банско | town | 41.8344 | 23.4842 |
| Батак | town | 41.9430 | 24.2183 |
| Белене | town | 43.6478 | 25.1258 |
| Белица | town | 41.9510 | 23.5584 |
| Белово | town | 42.2126 | 24.0187 |
| Белоградчик | town | 43.6267 | 22.6861 |
| Белослав | town | 43.1906 | 27.7048 |
| Берковица | town | 43.2373 | 23.1288 |
| Бобов дол | town | 42.3662 | 23.0074 |
| Бобошево | town | 42.1527 | 23.0001 |
| Божурище | town | 42.7637 | 23.1968 |
| Бойчиновци | town | 43.4711 | 23.3324 |
| Болярово | town | 42.1491 | 26.8115 |
| Борово | town | 43.4883 | 25.8089 |
| Ботевград | town | 42.9079 | 23.7930 |
| Брацигово | town | 42.0271 | 24.3689 |
| Брегово | town | 44.1519 | 22.6386 |
| Брезник | town | 42.7398 | 22.9104 |
| Брезово | town | 42.3480 | 25.0790 |
| Брусарци | town | 43.6631 | 23.0669 |
| Бухово | town | 42.7648 | 23.5665 |

The other 198 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
