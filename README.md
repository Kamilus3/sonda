# SONDA // PP-9

Polní přístroj na urbex. Běží celý v telefonu, offline, bez serveru. Nic se nikam neposílá, nic se neukládá do galerie.

## Ovládání – 6 kláves
```
OTOČKA   NÁVRAT
SIGNÁL   HLUK
HLOUBKA  DÍLNA
```
V každém modulu jsou 2–3 velká tlačítka. Vedlejší nastavení je pod **[ NASTAVENÍ ]**.

- **OTOČKA** – nahoře čas do tmy (západ, konec soumraku), pod tím limit uvnitř. START U VCHODU, DLE TMY navrhne limit. 5 min předem varování, pak siréna. V nastavení: limit, časy světla, GPS poloha.
- **NÁVRAT** – START u vchodu. Kroky + kompas = navigace zpět bez GPS. Velká šipka na kompasu míří ke vchodu, pod tím pokyn (OTOČ VPRAVO…). ZAMKNOUT AZIMUT. V nastavení: mapa trasy, délka kroku, GPS, smazání trasy. V betonu a u oceli kompas ujíždí.
- **SIGNÁL** – červené světlo pro noční vidění, optický maják, píšťalka 3 kHz (spuštění podržením 1,5 s). V nastavení: barva a režim majáku, režim píšťalky.
- **HLUK** – mikrofon: orientační dB, pásma NÍZKÉ / HLAS-KROKY, hlídání (ODJISTIT), TICHÝ POHYB. V nastavení: práh, AUTO PRÁH.
- **HLOUBKA** – ŠACHTA: hloubka pádem kamene s korekcí rychlosti zvuku. VZDÁLENOST: záblesk → zvuk. V nastavení: AUTO-STOP mikrofonem.
- **DÍLNA** – SEISMO (otřesy, hlídání), PRŮZOR (kamera), KOMPAS (samostatný azimut, dílce).

## PRŮZOR
- Živý obraz přímo z kamery, bez CRT efektu přes video. Rozlišení 1920×1080, když ho kamera dá.
- ZOOM: opravdový zoom kamery, kde ho telefon podporuje (Android Chrome), jinak digitální výřez max 2×.
- Průběžné ostření a SVÍTILNA tam, kde je kamera nabízí (Android). Na iPhonu se tlačítko svítilny nezobrazí.
- ZÁBĚR ZA 3 s zmrazí snímek jen v paměti, ŽIVĚ ho smaže. Filtry NORMÁL / ZELENÁ / JANTAR / INVERZE v nastavení.

## Omezení (prohlížeč)
- Zamčený displej nebo appka v pozadí = senzory, mikrofon i časovače stojí. Přístroj drží displej rozsvícený (DSP).
- iPhone: v tichém režimu nehrají alarmy ani píšťalka a nevibruje. Při zapnutém mikrofonu může být zvuk tišší.
- dB v HLUKU jsou orientační. HLOUBKA ručně: chyba reakce ~0,2 s.
- Žádný nástroj nenahradí čelovku, zálohu světla a parťáka.

## Data
Trasa, časovač a nastavení se ukládají v telefonu (localStorage, klíče `sonda.*`) a přecházejí mezi verzemi.

## Úpravy
Po změně souborů zvyš verzi v `sw.js` (`sonda-v3` → `sonda-v4`), jinak telefon drží starou verzi z cache.
