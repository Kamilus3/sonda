# SONDA // PP-6

Polní přístroj na urbex. Běží celý v telefonu, offline, bez serveru. Nic se nikam neposílá, nic se neukládá do galerie.

## Klávesy
```
VSTUP     KOMPAS
PRŮZOR    SEISMO
HLOUBKA   SIGNÁL
```

- **VSTUP** – nahoře čas do tmy. U vchodu jedno **[ VSTUP ]**: spustí časovač otočky, záznam cesty zpět a uloží GPS vchodu. Limit −5 / +5 / DLE TMY. 5 min předem varování, pak siréna (BERU NA VĚDOMÍ). Výpravu ukončíš podržením 1,5 s.
- **KOMPAS** – bez výpravy normální kompas (azimut, světové strany, dílce, zamknutí azimutu). Po VSTUPU velká šipka a vzdálenost ke vchodu, BOD, MAPA trasy, KROK 0,65–0,80 m. V betonu a u oceli kompas ujíždí.
- **PRŮZOR** – kamera bez CRT efektu. ZÁBĚR ZA 3 s (zmrazí jen v paměti), FILTR (normál / zelená / jantar / inverze), ZOOM (opravdový kde jde, jinak max 2×), SVÍTILNA (jen kde ji prohlížeč ovládá – Android).
  - **DÁLKOMĚR**: NÁKLON – křížem na patu cíle na zemi, výška očí 1,4–1,8 m, do 30 m. DÍLCE – čárami obejmi věc známé velikosti (dveře, člověk, patro, auto), jednou zkalibruj na dveřích v 5 m.
- **SEISMO** – dva režimy:
  - **HLÍDAČ**: [ HLÍDAT ] – 5 s na položení a odchod, 3 s měří ticho, pak poplach při otřesu nebo zvuku. CITLIVOST nízká / střední / vysoká. Zajistíš podržením 1,5 s.
  - **ODPOSLECH**: telefon zadní stranou ke zdi, živý graf otřesů (zelená) a zvuku (žlutá). POSLECH pustí zesílený zvuk z mikrofonu do sluchátek (ZESÍLENÍ 1–30×). Bez sluchátek píská.
- **HLOUBKA** – dva režimy:
  - **KÁMEN**: hloubka pádem kamene s korekcí rychlosti zvuku. START / DOPAD, AUTO-STOP mikrofonem (když mikrofon nejde, napíše proč).
  - **OZVĚNA**: telefon 3× pípne (chirp 1,5–6 kHz) a změří ozvěnu od stěny nebo dna, 5–150 m. Ukáže vzdálenost, shodu 3 měření a echogram. Hlasitost na maximum.
- **SIGNÁL** – červené světlo, maják (SOS / pomalý / rychlý, červená / bílá), píšťalka 3 kHz (spuštění podržením 1,5 s).

## Jazyk CZ / EN
Appka naběhne v jazyce telefonu (čeština nebo slovenština = CZ, cokoliv jiného = EN). Přepínač **CZ | EN** v hlavičce přístroje to kdykoliv změní a volba se uloží.

## Omezení (prohlížeč)
- Zamčený displej nebo appka v pozadí = senzory, mikrofon i časovače stojí. Přístroj drží displej rozsvícený (DSP).
- iPhone: v tichém režimu nehrají alarmy ani píšťalka a nevibruje. Svítilnu a opravdový zoom ovládá jen Android Chrome.
- Dálkoměr i krokoměr jsou odhady. Hlídač se sirénou uslyšíš jen v doslechu.
- Žádný nástroj nenahradí čelovku, zálohu světla a parťáka.

## Data
Trasa, časovač a nastavení zůstávají v telefonu (localStorage, klíče `sonda.*`) i po aktualizaci.

## Úpravy
Po změně souborů zvyš verzi v `sw.js` (`sonda-v6` → `sonda-v7`), jinak telefon drží starou verzi z cache.
