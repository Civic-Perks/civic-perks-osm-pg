# Papua New Guinea — OpenStreetMap places and cities

The named places and the cities of **Papua New Guinea** (PG), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 27,777 places in 3 part(s) of this repository
- 14,863 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- 145 transport stops and 1 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **21 cities**, **122 towns** and 14,720 smaller settlements, 14,863 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Alotau | city | -10.3061 | 150.4464 |
| Arawa | city | -6.2263 | 155.5651 |
| Buka | city | -5.4324 | 154.6702 |
| Daru | city | -9.0699 | 143.2100 |
| Goroka | city | -6.0730 | 145.3933 |
| Kavieng | city | -2.5735 | 150.7952 |
| Kerema | city | -7.9596 | 145.7724 |
| Kimbe | city | -5.5563 | 150.1530 |
| Kundiawa | city | -6.0190 | 144.9723 |
| Lae | city | -6.7302 | 147.0008 |
| Lorengau | city | -2.0330 | 147.2789 |
| Madang | city | -5.2120 | 145.8054 |
| Mendi | city | -6.1394 | 143.6579 |
| Mount Hagen | city | -5.8588 | 144.2316 |
| Popondetta | city | -8.7667 | 148.2375 |
| Port Moresby | city | -9.4743 | 147.1600 |
| Rabaul | city | -4.1985 | 152.1728 |
| Tari | city | -5.8452 | 142.9466 |
| Vanimo | city | -2.6848 | 141.3009 |
| Wabag | city | -5.4919 | 143.7217 |
| Wewak | city | -3.5542 | 143.6271 |
| Afore | town | -9.1408 | 148.3868 |
| Aiome | town | -5.1429 | 144.7351 |
| Aitape | town | -3.1372 | 142.3498 |
| Alexishafen | town | -5.0940 | 145.8044 |
| Amanab | town | -3.5861 | 141.2143 |
| Ambunti | town | -4.2180 | 142.8225 |
| Angoram | town | -4.0563 | 144.0729 |
| Aseki | town | -7.3491 | 146.1928 |
| Awar | town | -4.1433 | 144.8421 |
| Baimuru | town | -7.4960 | 144.8285 |
| Baiyer | town | -5.5159 | 144.1502 |
| Balimo | town | -8.0373 | 142.9590 |
| Banz | town | -5.7998 | 144.6283 |
| Bereina | town | -8.6378 | 146.5108 |
| Bewani | town | -3.0235 | 141.1679 |
| Bialla | town | -5.3222 | 151.0307 |
| Boana | town | -6.4319 | 146.8239 |
| Bogia | town | -4.2729 | 144.9729 |
| Bolubolu | town | -9.3732 | 150.3627 |
| Brahman | town | -5.7573 | 145.3683 |
| Buin | town | -6.7485 | 155.6912 |
| Bulolo | town | -7.2022 | 146.6440 |
| Bundi | town | -5.7454 | 145.2335 |
| Bwagaoia | town | -10.6858 | 152.8393 |
| Chuave | town | -6.1212 | 145.1248 |
| Dauli | town | -5.9063 | 142.9557 |
| Erave | town | -6.6078 | 143.8988 |
| Esa'ala | town | -9.7391 | 150.8182 |
| Finschhafen | town | -6.6041 | 147.8537 |
| Garaina | town | -7.8849 | 147.1483 |
| Gembogl | town | -5.8844 | 145.0884 |
| Green River | town | -3.8952 | 141.1870 |
| Guasopa | town | -9.2247 | 152.9448 |
| Gumine | town | -6.1883 | 144.9198 |
| Gusap | town | -5.9696 | 145.8828 |
| Hoiebia | town | -5.8342 | 142.9689 |
| Hoskins | town | -5.4520 | 150.4071 |
| Hula | town | -10.0981 | 147.7247 |
| Ialibu | town | -6.2823 | 143.9910 |
| Ihu | town | -7.9031 | 145.4002 |
| Josephstaal | town | -4.7425 | 145.0077 |
| Kabwum | town | -6.1553 | 147.1894 |
| Kagua | town | -6.3971 | 143.8543 |
| Kainantu | town | -6.2908 | 145.8679 |
| Kamtai | town | -6.0919 | 145.0202 |
| Kandep | town | -5.8423 | 143.5090 |
| Kandrian | town | -6.2074 | 149.5476 |
| Keravat | town | -4.3486 | 152.0419 |
| Kerowagi | town | -5.8988 | 144.8543 |
| Kieta | town | -6.2187 | 155.6363 |
| Kikori | town | -7.4119 | 144.2477 |
| Kinim Station | town | -4.5514 | 145.9410 |
| Kiunga | town | -6.1160 | 141.2982 |
| Kokoda | town | -8.8784 | 147.7365 |
| Kokopo | town | -4.3432 | 152.2687 |
| Komo | town | -6.0667 | 142.8572 |
| Kompiam | town | -5.3848 | 143.9212 |
| Koroba | town | -5.7047 | 142.7357 |
| Kudjip | town | -5.8450 | 144.5815 |
| Kupiano | town | -10.0747 | 148.1839 |
| Kurumul | town | -5.8519 | 144.6281 |
| Kwikila | town | -9.8083 | 147.6790 |
| Laiagam | town | -5.4935 | 143.4889 |
| Lake Murray | town | -7.0051 | 141.4893 |
| Lea Lea | town | -9.2868 | 146.9897 |
| Londolovit | town | -3.0682 | 152.6377 |
| Losuia | town | -8.5454 | 151.0636 |
| Lufa | town | -6.3406 | 145.3034 |
| Lumi | town | -3.4774 | 142.0399 |
| Magarida | town | -10.2970 | 149.3369 |
| Magarima | town | -5.9806 | 143.3597 |
| Malalaua | town | -8.0746 | 146.1613 |
| Maprik | town | -3.6309 | 143.0564 |
| Marawaka | town | -6.9685 | 145.8878 |
| Menyamya | town | -7.2172 | 146.0208 |
| Mingende | town | -5.9684 | 144.8907 |
| Minj | town | -5.9068 | 144.6874 |
| Moreguina | town | -10.0165 | 148.4750 |
| Morehead | town | -8.7122 | 141.6438 |
| Morobe | town | -7.7585 | 147.5959 |
| Mosa | town | -5.6272 | 150.2344 |
| Mutzing | town | -6.3460 | 146.2438 |
| Namatanai | town | -3.6642 | 152.4407 |
| Nipa | town | -6.1437 | 143.4499 |
| Nomad | town | -6.2929 | 142.2294 |
| Nuku | town | -3.6763 | 142.4824 |
| Okapa | town | -6.5205 | 145.6002 |
| Paiam | town | -5.4640 | 143.1511 |
| Palmalmal | town | -5.6314 | 151.4940 |
| Pangia | town | -6.3806 | 144.1090 |
| Pindiu | town | -6.4443 | 147.5155 |
| Pomio | town | -5.5224 | 151.5187 |
| Porebada | town | -9.4193 | 147.0419 |
| Porgera | town | -5.4795 | 143.1231 |
| Putput | town | -3.1281 | 152.6595 |
| Rabaraba | town | -9.9713 | 149.8384 |
| Saidor | town | -5.6280 | 146.4578 |
| Samarai | town | -10.6106 | 150.6619 |
| Simbai | town | -5.2737 | 144.5438 |
| Sogeri | town | -9.4176 | 147.4261 |
| Tabibuga | town | -5.5696 | 144.6596 |
| Tabubil | town | -5.2750 | 141.2276 |
| Tabubil | town | -5.2717 | 141.2256 |
| Tagula | town | -11.3272 | 153.2044 |
| Talasea | town | -5.3061 | 150.0346 |
| Tambul | town | -5.8809 | 143.9574 |
| Tapini | town | -8.3574 | 146.9908 |
| Taskul | town | -2.5516 | 150.4532 |
| Taurama | town | -9.5073 | 147.2328 |
| Telefomin | town | -5.1238 | 141.6405 |
| Tinputz | town | -5.5554 | 155.0081 |
| Torokina | town | -6.2463 | 155.0422 |
| Tubusereia | town | -9.5496 | 147.3188 |
| Tufi | town | -9.0792 | 149.3176 |
| Ulamona | town | -5.0027 | 151.2475 |
| Wakunai | town | -5.8681 | 155.2113 |
| Wantoat | town | -6.1327 | 146.4693 |
| Wapenamanda | town | -5.6315 | 143.8919 |
| Wasu | town | -5.9604 | 147.1949 |
| Wau | town | -7.3403 | 146.7173 |
| Wonenara | town | -6.7974 | 145.8913 |
| Wutung | town | -2.6082 | 141.0086 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
