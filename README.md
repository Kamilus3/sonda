# SONDA // PP-6

Polní přístroj na urbex. Kompas, cesta zpět bez GPS, seismo, čas do tmy, otočka a sklonoměr.
Běží celý v telefonu, offline, bez serveru. Nic se nikam neposílá.

## Nasazení na GitHub Pages
1. Na GitHubu vytvoř nové **veřejné** repo (např. `sonda`).
2. *Add file → Upload files* → přetáhni všechny soubory z této složky (rozbalené, ne zip) → *Commit*.
3. *Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save*.
4. Za minutu běží na `https://TVUJ-UCET.github.io/sonda/`.

## Instalace do telefonu
- **Android (Chrome):** menu ⋮ → *Přidat na plochu / Nainstalovat aplikaci*.
- **iPhone (Safari):** Sdílet → *Přidat na plochu*. Nutné, jinak může Safari po čase smazat uložená data.
- Po prvním otevření s internetem funguje i offline.
- Po spuštění stiskni **[ ZAPNOUT PŘÍSTROJ ]** a povol pohyb/orientaci a polohu.

## Moduly
- **KOMPAS** – magnetický azimut, dílce (6400), zamknutí azimutu, zpětný azimut. Drž vodorovně, dál od kovu.
- **NÁVRAT** – START stiskni u vchodu. Počítá kroky + směr a kreslí trasu. Navede zpět i v podzemí bez GPS.
  Přesnost se s délkou cesty zhoršuje (chyba kompasu u kovu, odhad kroku). Nastav si délku kroku: 10 kroků, změř, vyděl 10.
  Venku si sám uloží GPS vchodu a ukazuje i GPS vzdálenost.
- **SEISMO** – polož telefon na pevnou plochu a nesahej. AUTO PRÁH změří šum, ODJISTIT hlídá a pípne při otřesu.
- **TMA** – západ slunce a konec soumraku podle polohy. Funguje offline.
- **OTOČKA** – limit času uvnitř. DLE TMY navrhne limit tak, abys byl venku za světla.
- **SKLON** – libela. Polož telefon displejem nahoru.

## Omezení (prohlížeč)
- Zamčený displej nebo appka v pozadí = senzory i časovač stojí. Přístroj drží displej rozsvícený (indikátor DSP).
- iPhone: zvuk alarmu nejde přes tichý režim a nevibruje. Vypni tichý režim.
- Svítilnu web na iPhonu ovládat nemůže.
- Žádný nástroj nenahradí čelovku, zálohu světla a parťáka.

## Úpravy
Po změně souborů zvyš verzi v `sw.js` (`sonda-v1` → `sonda-v2`), jinak telefon drží starou verzi z cache.
