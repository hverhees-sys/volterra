# Volterra Tyres, website

De website van Volterra Tyres. Alles in de map `public` staat live op https://volterratyres.com.

## Zo werkt het

- De site is één pagina: `public/index.html`, met de foto's in `public/img/` en het lettertype in `public/fonts/`.
- Cloudflare Pages zet elke wijziging op de branch `main` automatisch live. Er is geen build-stap: de map `public` wordt geplaatst zoals hij is.
- Elke andere branch krijgt van Cloudflare een eigen voorbeeldadres. Handig om iets eerst te bekijken.

## Aanpassen

- **Tekst:** Nederlands en Engels staan naast elkaar in `index.html`, als `<span lang="nl">` en `<span lang="en">`. Pas ze altijd samen aan.
- **Foto's:** vervang het bestand in `public/img/` onder dezelfde naam. De uitsneden op de pagina zijn in procenten, dus een scherpere versie van dezelfde foto past vanzelf.
- **Pagina's:** Verhaal en Waarden zijn onderdelen van `index.html`. Ze worden getoond via `#verhaal` en `#waarden`.

## Goed om te weten

- De site laadt niets van buiten: geen Google Fonts, geen trackers, geen cookies. `public/_headers` staat dat ook niet toe. Komt er iets van buiten bij, zoals statistieken, pas dan de regel `Content-Security-Policy` in dat bestand aan.
- Beelden van de band zijn impressies en dragen het label "Impressie", tot de band er echt is.
- Zoekmachines krijgen de Nederlandse tekst; bezoekers krijgen de taal van hun browser en kunnen wisselen.
