# Schurz 20 m

Virtuální CW rig pro nácvik telegrafních spojení na 20 m. Homebrew by OK1JDV.

**Vyzkoušet:** https://veselylab.github.io/schurz-20m/

![Čelní panel](nahled.jpg)

## Stav: test GUI (v0.2)

Zatím jde jen o čelní panel, bez zvuku a bez mikrofonu.

Co funguje:

- **VFO** – knoflík se točí prstem za dolík, po švihnutí se dotáčí jako setrvačník. Jedna otáčka je 10 kHz, na krajích segmentu je doraz.
- **Stupnice** – otáčí se současně s knoflíkem, 14.000–14.070 MHz, výchozí naladění 14.060.
- **ON/OFF** – v poloze OFF zhasne stupnice i kontrolka QSV.

Na počítači se ladí myší, kolečkem nebo šipkami (šipky po 0,1 kHz, Page Up a Page Down po 1 kHz).

Co zatím jen vypadá:

- **QSV a LOCK** – po zapnutí svítí QSV, LOCK je zhasnutý. Později bude QSV znamenat, že rig čeká na kalibraci (`VVV`), a LOCK, že zachytil tón bzučáku.

## Co bude dál

1. Poslech bzučáku přes mikrofon a kalibrace na `VVV`.
2. Odpovědi virtuálních protistanic přes reproduktor.

## Soubory

- `index.html` – celý panel v jednom souboru, bez knihoven a bez sestavování
- `nahled.jpg` – náhled v rozměru iPhonu 17
- `LICENCE-FONTU-OFL.txt` – licence písma D-DIN (Datto Inc., SIL OFL 1.1), ze kterého je v panelu upravený výběr znaků

Lokální spuštění: `python3 -m http.server 8000`
