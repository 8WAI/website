# 8WAI website

De website van 8WAI op https://www.8wai.nl.

Gemaakt volgens de huisstijl van 8WAI (versie 1.12).

## Hoe het werkt

- De bron staat in de GitHub-repository 8WAI/website, branch main.
- GitHub Pages zet elke wijziging op main binnen een minuut online.
- Het eigen domein staat in het bestand CNAME (www.8wai.nl). 8wai.nl stuurt door naar www.
- Https is verplicht. Het certificaat komt van Let's Encrypt via GitHub en verlengt vanzelf.
- De DNS staat bij Mijndomein: vier A- en vier AAAA-regels voor 8wai.nl naar GitHub, en een CNAME www naar 8wai.github.io.

## Bestanden

- index.html: de pagina, met de stijl en de typanimatie erin.
- 404.html: de pagina voor een adres dat niet bestaat.
- assets: logo, hoekstrepen, Manrope, Kleuren.css en iconen.
- favicon.ico en apple-touch-icon.png: de iconen voor de browser en de telefoon.
- CNAME en .nojekyll: instellingen voor GitHub Pages.
