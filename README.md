# jj – Styrke

Treningslogg som kjører rett i nettleseren (`index.html`, lagrer lokalt på enheten).

## Program (fra desember 2026)

Hver økt tar ca. 45–50 minutter. Appen viser anslått tid for hver økt («ca. 40 min»); legg til 5 min generell oppvarming.

Tid spares med **supersett**: to øvelser som ikke sliter på de samme musklene tas rett etter hverandre (A1 → A2), og hvilen kommer etter paret. Oppvarmingen for begge øvelsene kommer først. Forskningen bak:

- Supersett gir like mye muskelvekst og styrke som vanlige sett, på kortere tid (Zhang mfl. 2025, meta-analyse i Sports Medicine; Burke mfl. 2025: 36 % kortere økter).
- Hvile over ca. 60 sek gir litt mer vekst enn kortere hvile (Singer mfl. 2024). I supersett får hver muskel både partnerens sett og hvilen.
- Mer volum gir mer vekst, men gevinsten flater ut; per økt er det lite å hente over ca. 8 direkte sett per muskel (Pelland mfl. 2024, Remmert mfl. 2026).
- Øvelser som strekker muskelen under belastning (overhead triceps, sittende leg curl, skrå curl, kabelsidehev) er valgt der det finnes, pluss LLP på siste sett.

| Dag | Økt | Supersett |
| --- | --- | --- |
| Mandag | Overkropp A | Skrå manualpress + brystforankret roing · kabel sidehev + enarms kabelnedtrekk · overhead triceps + kabelcurl · face pulls |
| Tirsdag | Bein | Hack squat · RDL · sittende leg curl + leg extension · leggløft + kabel crunch |
| Torsdag | Overkropp B | Nedtrekk + lean-in sidehev · kabelroing + pushdown · skrå curl + reverse crossover · sidehev-maskin + hengende beinhev |
| Lørdag | Overkropp C | Benk (toppsett + 2 backoff) · pull-ups + reverse pec deck · enarms roing + Y-hev · Bayesian curl + katana triceps |

Prioritet (harde sett per uke): sideskuldre 15, lats/øvre rygg 17, triceps 9, biceps 9, bakre delts 7. Vedlikehold: bryst 6 (vekt på skrå), mage 5, bein én dag.

Øvelser med samme navn som før fortsetter vekt og progresjon fra loggen. Uketelleren og blokka går videre som før.

12-ukers blokk – appen teller ukene selv (4 økter = 1 uke):

- **Uke 1:** introuke (RIR 2–3, ingen LLP). Bare i første blokk.
- **Uke 2–6 og 8–12:** følg målene i appen. Når alle sett når toppen av rep-intervallet, øker appen vekten.
- **Uke 7:** deload (halve sett, 10 % lettere).
- Etter uke 12 kommer knappen **Start ny blokk**. Er uketelleren feil, juster med − 1 uke / + 1 uke.

## Backup

Loggen lagres bare på enheten. Trykk **Last ned backup** jevnlig (på mobil: velg «Arkiver i Filer» eller Drive). Appen varsler når det har gått 8 økter uten backup. **Gjenopprett** leser inn en backup-fil.

## Offline

Appen kan legges til på Hjem-skjermen og virker uten nett etter første åpning (`sw.js` lagrer filene). Når du endrer filer, bytt `CACHE`-navnet i `sw.js` så telefonen henter den nye versjonen.

Med svakt nett venter appen maks 2,5 sekunder før den åpner den lagrede kopien. Chart.js og ikonene hentes fra CDN med låst versjon og hash (`integrity`). Bytter du versjon, må hashen i `index.html` regnes ut på nytt.

## Kroppsvekt og angring

- **Kroppsvekt:** legg inn kroppsvekten på forsiden. Pull-ups regnes da som kroppsvekt + ekstra vekt i grafen, rekordene og volumet.
- **Angre forrige sett:** henter tilbake det siste settet under en økt, så du kan rette vekt eller reps. Virker ikke etter at økta er fullført.
- Vekten øker bare når du har tatt alle planlagte sett og alle når toppen av rep-intervallet.

Appen viser «Innsats» for hvert sett (RIR og om du skal kjøre LLP). Logghistorikken fra det gamle programmet beholdes; øvelser med samme navn (benk, pull-ups, skrå manualpress, roing, RDL, bulgarsk utfall) fortsetter progresjonen derfra.

## Synk med sky (Cloudflare)

Appen kan lagre loggen i en Cloudflare D1-database, så den finnes på alle enheter og ikke forsvinner med telefonen.

- `functions/api/sync.js` – API-et (Cloudflare Pages Function). Krever D1-binding `DB` og hemmeligheten `SYNC_KEY`.
- `build.sh` – kopierer appfilene til `dist/` ved deploy.

Oppsett i Cloudflare Pages: Build command `bash build.sh`, Build output directory `dist`. Tabellene opprettes automatisk ved første synk.

I appen: **Synk med sky → lim inn synk-nøkkelen → Koble til.** Appen synker når den åpnes, etter hver økt og når nettet kommer tilbake. Økter slås sammen mellom enheter; ingenting slettes.

Lokal test: `bash build.sh && echo 'SYNC_KEY=en-lang-testnokkel-123' > .dev.vars && npx wrangler pages dev dist --d1 DB=styrke-local`
