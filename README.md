# La Kokido

Nettside for La Kokido Fried Chicken. Norsk med engelsk språkvalg.

Sider: `index.html` (forside), `meny.html`, `restauranter.html`, `ravarer.html` og `operator.html`.

Ren HTML, CSS og JavaScript uten byggesteg. Legg mappen på en hvilken som helst statisk webserver.

## Endre innhold

Det du oftest vil endre står øverst i `site.js`:

- `CONTACT_EMAIL` – adressen operatør-henvendelser sendes til.
- `LOCATIONS` – én linje per restaurant (navn, adresse, land, valgfri bestillingslenke). «Kart»-knappen lages av adressen.
- `MENU` – kategorier og retter. Bildene ligger i `assets/menu/` (små, til menykortene) og `assets/menu/large/` (store, til produktsiden). Et nytt bilde må ligge i begge mappene med samme filnavn.
- `EN` – de engelske tekstene. De norske står i HTML-filene.

Toppmeny, kontaktfelt og bunn er felles for alle sidene og ligger også i `site.js`.

## Når du endrer `styles.css` eller `site.js`

HTML-filene laster dem med et versjonsnummer (`styles.css?v=...`). Bytt tallet i alle HTML-filene når du endrer en av de to filene, ellers kan besøkende få den gamle versjonen fra nettleserens mellomlager.

## Når du bytter et bilde

Gi det nye bildet et nytt filnavn (for eksempel `chicken-bbq-v2.webp`) og oppdater navnet i `MENU` i `site.js`. Bruker du samme filnavn, kan besøkende få det gamle bildet fra nettleserens mellomlager.
