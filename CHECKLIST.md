# Statymo / rungtynių vertinimo kontrolinis sąrašas

Naudok **kiekvieną kartą**, kai kas nors skaičiuojama (įvarčiai, 1X2, Over/Under, žaidėjo įvartis). Tikslas: nieko nepamiršti ir būti protingesniam už lažybų kontorą, o ne sau įtikinti, kad statymas geras.

## 1. Duomenų bazė
1. **Viso sezono bazė** (įv. už/prieš, namie/išvykoje) yra pagrindas; **paskutinių 5 mačų forma** tik papildo mažu svoriu (5 mačų imtis maža, forma dažnai triukšmas).
2. **Varžovo lygis**: TOP10 vs 11–20 (dabartinė lentelė), ne tik „kiek įmušė".
3. **Namai / išvykos** skirtumas skaičiuojamas atskirai.
4. **H2H** (tarpusavio mačai): žiūrim, bet nedidelis svoris (stiliai ir sudėtys keičiasi).

## 2. Žmonės ir aplinkybės
5. **Traumos ir diskvalifikacijos**: patikrink ne vėliau kaip 1–2 val. prieš startą (pagrindinis puolėjas, vartininkas, gynybos ašis).
6. **Startinė sudėtis ir rotacija**: ar žaidėjas startuoja, kiek minučių tikėtina (Haalandas be 90 min. = mažiau šansų).
7. **Tvarkaraščio nuovargis**: Boxing Day ir kiti tankūs ratai, Europos taurės dienos prieš tai, kelionės.
8. **Motyvacija, moralė, turnyrinis kontekstas**: kova dėl titulo / vietos ES taurėse / iškritimo, trenerio keitimas, serija pralaimėjimų.
9. **Oras ir aikštė**, jei neįprasta (stiprus lietus, vėjas, šaltis).

## 3. Rinka ir koeficientai
10. **Kelių bendrovių palyginimas**: imk **geriausią** kainą iš kelių bendrovių, ne pirmą pasitaikiusią (skirtumas 0,05–0,15 koef. ilgainiui lemia pelną ar nuostolį).
11. **Aštri linija (Pinnacle)** = „tikslus" kainos etalonas. Iš jos skaičiuojama **be-vig tikimybė**; jei minkštos bendrovės kaina aukštesnė už aštrią be-vig kainą, tai tikra vertė, ne modelio spėjimas.
12. **EV% tik su tikru koeficientu** iš bendrovės, kurioje realiai statysi; ne su „išgalvotu" ar seno laiko koeficientu.
13. **Koeficiento judėjimas** (open → dabar): jei aštri linija juda prieš tave, rinka žino kažką, ko tu nežinai.
14. **Marža (vig)**: pažiūrėk, kiek bendrovė pasiima (1X2 paprastai 3–6 %); mažesnė marža = geresnė bendrovė.

## 4. Modelis ir sprendimas
15. **Imtis**: jei <20–30 stebėjimų, rezultatas pagal nutylėjimą silpnas; susitrauk į lygos vidurkį.
16. **Edge >10 punktų** laikyk modelio klaida, o ne laimikiu.
17. **Kelly**: tik trupmena (¼), bankrolo riba, niekada „viskas ant vieno".
18. **VELNIO ADVOKATAS (privaloma)**: parašyk **stipriausią argumentą PRIEŠ** šį statymą ir kas turėtų įvykti, kad jis būtų klaida. Jei neradai nė vieno, tu dar nepažiūrėjai.
19. **Mąstymo klaidų patikra**: mažos imties, cherry-picking, patvirtinimo šališkumo, kainos (vig) ignoravimo, sunk cost, lošėjo klaidos, survivorship, anchoring.
20. **Neturi būti pajamų planas**: statymai nėra pajamų šaltinis (G0 = užsakymai/kontraktai). Statyk tik tiek, kiek gali prarasti.

## Kaip naudoti kitą kartą
- Skaičiuojant bet ką apie rungtynes ar statymą, **perskaityk šį failą pirmiausia** ir atsakyme parodyk, kurie punktai patikrinti, o kurie ne (nėra duomenų).
- Koeficientų duomenys: `bun fetch-odds.ts` → `odds.json` (football-data.co.uk, be rakto) ir ESPN/DraftKings.
