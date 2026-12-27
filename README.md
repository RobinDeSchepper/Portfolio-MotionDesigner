# Portfolio Robin De Schepper

De volledige website. Er is niets te installeren of te bouwen: zet de map online en ze werkt.

## Online zetten

**GitHub Pages**
1. Maak een nieuwe repository en zet de *inhoud* van deze map erin, zodat `index.html` in de hoofdmap staat.
2. Ga naar Settings > Pages, kies "Deploy from a branch", dan `main` en `/ (root)`.
3. Na een paar minuten staat de site online. Een eigen domein stel je op dezelfde pagina in.

**Gewone webhosting**: upload de inhoud van deze map naar de webmap (vaak `public_html` of `www`).

## Lokaal bekijken

Dubbelklikken op `index.html` is niet genoeg: de browser blokkeert dan de 3D-beelden. Gebruik een kleine server, bijvoorbeeld de extensie **Live Server** in VS Code (rechtsklik op `index.html` > Open with Live Server), of met Node.js in deze map:

    npx serve

## Wat staat waar

| Bestand | Inhoud |
|---|---|
| `index.html` | De hele site: tekst, opmaak, projecten en code |
| `img/` | Alle projectbeelden, logo's en de foto bovenaan |
| `robin.png` | De foto in de knop "Mail Robin" |
| `js/` | three.js r128, GSAP 3.12.5 met ScrollTrigger, Lenis 1.1.13 |
| `fonts/` | Lettertype Archivo (Open Font License, zie `OFL.txt`) |
| `favicon.svg` | Icoontje in het browsertabblad |

## Zelf aanpassen (in `index.html`)

- `PROJ`: de projecten met titel, tekst, beelden en link
- `VIRAL`: de viral posts met views en likes
- `FOL`: het aantal volgers per kanaal
- `CASE`: de cijfers van CFMOTO Benelux
