# Bødekassen

Bøderegnskab til ES-makker whist for Jul, Tuborg, Hansen og Asser.

- `index.html` er hele appen.
- `data.json` indeholder alle spil, aftener og indstillinger. Appen opdaterer filen, hver gang der registreres et spil.

## Sådan virker det

Siden vises med GitHub Pages. Alle med linket kan se stilling, spil og statistik.
Kun den, der har låst op med en personlig adgangsnøgle, kan registrere, rette og slette spil.

Tilskuere ser nye spil med op til et par minutters forsinkelse, fordi GitHub Pages skal udgive den opdaterede `data.json` først.

## Opsætning

1. **Slå GitHub Pages til:** Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, mappe `/ (root)` → Save.
2. **Opret en adgangsnøgle:** Profilbillede → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token.
   - Repository access: "Only select repositories" → vælg dette lager.
   - Permissions → Repository permissions → Contents: "Read and write".
   - Vælg en udløbsdato, og kopiér nøglen.
3. **Lås op:** Åbn siden, tryk "Lås op" øverst, og indsæt nøglen. Den gemmes kun i den browser, du låser op i.

Nøglen giver kun adgang til dette ene lager. Del den ikke med andre.
