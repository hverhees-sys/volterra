# Volterra Tyres, website

De website van Volterra Tyres. Alles in de map `public` staat live op https://volterratyres.com.

## Zo werkt het

- De site is één pagina: `public/index.html`, met de foto's in `public/img/` en het lettertype in `public/fonts/`.
- De site draait bij Cloudflare als Worker `volterra-tyres`, met alleen losse bestanden. Er is geen build-stap: de map `public` wordt geplaatst zoals hij is.
- `wrangler.jsonc` vertelt Cloudflare welke map de site is en welke pagina bezoekers zien bij een adres dat niet bestaat. De naam in dat bestand moet gelijk blijven aan de naam van de Worker.
- Is deze repository in Cloudflare aan de Worker gekoppeld (Settings, Builds), dan zet Cloudflare elke wijziging op de branch `main` automatisch live. Zonder die koppeling upload je de map `public` zelf in het dashboard, via New deployment.

## Aanpassen

- **Tekst:** Nederlands en Engels staan naast elkaar in `index.html`, als `<span lang="nl">` en `<span lang="en">`. Pas ze altijd samen aan.
- **Foto's:** vervang het bestand in `public/img/` onder dezelfde naam. De uitsneden op de pagina zijn in procenten, dus een scherpere versie van dezelfde foto past vanzelf.
- **Pagina's:** Verhaal en Waarden zijn onderdelen van `index.html`. Ze worden getoond via `#verhaal` en `#waarden`.

## Goed om te weten

- De site laadt niets van buiten: geen Google Fonts, geen trackers, geen cookies. `public/_headers` staat dat ook niet toe. Komt er iets van buiten bij, zoals statistieken, pas dan de regel `Content-Security-Policy` in dat bestand aan.
- Beelden van de band zijn impressies en dragen het label "Impressie", tot de band er echt is.
- Zoekmachines krijgen de Nederlandse tekst; bezoekers krijgen de taal van hun browser en kunnen wisselen.
