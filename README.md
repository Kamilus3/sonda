# SONDA // PP-9

Polní přístroj na urbex. Běží celý v telefonu, offline, bez serveru. Nic se nikam neposílá, nic se neukládá do galerie.

## Moduly
- **KOMPAS** – magnetický azimut, dílce (6400), zamknutí azimutu, zpětný azimut. Drž vodorovně, dál od kovu.
- **NÁVRAT** – START u vchodu. Kroky + směr = trasa a navigace zpět i bez GPS. Délku kroku nastav přes KROK ±.
- **SEISMO** – telefon na pevnou plochu. AUTO PRÁH změří šum, ODJISTIT hlídá otřesy.
- **TMA** – západ slunce a konec soumraku podle polohy, offline.
- **OTOČKA** – limit času uvnitř, varování 5 min předem, siréna. DLE TMY navrhne limit.
- **HLUK** – mikrofon: hladina zvuku (orientační dB), pásma NÍZKÉ / HLAS-KROKY, hlídač perimetru (AUTO PRÁH, ODJISTIT), režim TICHÝ POHYB.
- **HLOUBKA** – ŠACHTA: hloubka pádem kamene s korekcí rychlosti zvuku, volitelný AUTO-STOP mikrofonem. VZDÁLENOST: záblesk → zvuk (343 m/s).
- **SIGNÁL** – červené světlo pro noční vidění, optický maják (SOS / pomalý / rychlý, červená / bílá), píšťalka 3 kHz (SOS / interval 2 s, spuštění podržením 1,5 s).
- **PRŮZOR** – zadní kamera v displeji, ZÁBĚR 3 s (zmrazí snímek jen v paměti), filtry NORMÁL / ZELENÁ / JANTAR / INVERZE, zoom 1× / 2× / 4×, posun tažením.

## Oprávnění
Mikrofon a kamera se vyžádají až při otevření modulu, který je potřebuje, a při odchodu se hned vypnou.
Výjimka: odjištěný HLUK drží mikrofon i na pozadí, dokud ho nezajistíš.

## Omezení (prohlížeč)
- Zamčený displej nebo appka v pozadí = senzory, mikrofon i časovače stojí. Přístroj drží displej rozsvícený (DSP).
- iPhone: v tichém režimu nehrají alarmy ani píšťalka a nevibruje. Při zapnutém mikrofonu může být zvuk tišší.
- dB v HLUKU jsou orientační, mikrofon telefonu není kalibrovaný.
- HLOUBKA: ruční měření má chybu reakce ~0,2 s (u 20 m šachty zhruba ±3 m).
- Žádný nástroj nenahradí čelovku, zálohu světla a parťáka.

## Úpravy
Po změně souborů zvyš verzi v `sw.js` (`sonda-v2` → `sonda-v3`), jinak telefon drží starou verzi z cache.
