# 8WAI website

De website van 8WAI op https://www.8wai.nl.

Gemaakt volgens de huisstijl van 8WAI.

## Hoe het werkt

- De bron staat in de GitHub-repository 8WAI/website, branch main.
- GitHub Pages zet elke wijziging op main binnen een minuut online.
- Het eigen domein staat in het bestand CNAME (www.8wai.nl). 8wai.nl stuurt door naar www.
- Https is verplicht. Het certificaat komt van Let's Encrypt via GitHub en verlengt vanzelf.
- De DNS staat bij Mijndomein: vier A- en vier AAAA-regels voor 8wai.nl naar GitHub, en een CNAME www naar 8wai.github.io.

## Bestanden

- index.html: de homepage, met de typanimatie van het merkstatement.
- aanpak, over en contact: de andere pagina's, elk met een eigen index.html.
- 404.html: de pagina voor een adres dat niet bestaat.
- assets/site.css: de opmaak van alle pagina's. Kleuren.css bevat de merkkleuren.
- assets: verder het logo, het beeldmerk, de hoekstrepen, de iconen en het lettertype Manrope met de licentie.
- favicon.ico en apple-touch-icon.png: de iconen voor de browser en de telefoon.
- assets/deelafbeelding.png: het beeld dat LinkedIn, Teams en WhatsApp tonen bij een gedeelde link (1200 x 630).
- robots.txt en sitemap.xml: voor zoekmachines.
- CNAME en .nojekyll: instellingen voor GitHub Pages.

De site plaatst geen cookies en laadt niets van andere servers.
