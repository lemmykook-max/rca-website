# RCA's hjemmeside – vejledning

Hjemmesiden bygges automatisk af Netlify, hver gang der gemmes en ændring i GitHub.
Tekster og dokumenter redigeres på **https://rcfa.dk/admin**.

## Opsætning (gøres én gang)

1. **GitHub-repository**
   - Opret et nyt repository på GitHub-kontoen `lemmykook-max` med navnet `rca-website`. Gør det **offentligt (Public)**.
     Indholdet er alligevel offentligt på hjemmesiden, og så bygger Netlify også Lenas ændringer uden ekstra medlemskab.
   - Vælg "uploading an existing file" og træk alle filer og mapper fra denne mappe ind. Tryk "Commit changes".
2. **Brugernavn**
   - `src/admin/config.yml` peger allerede på `lemmykook-max/rca-website`. Hvis repository'et får et andet navn, skal linjen `repo:` rettes.
3. **Forbind Netlify til GitHub**
   - I Netlify: åbn projektet `rca-website` → projektets konfiguration → Build & deploy → **Link repository** → GitHub → vælg `rca-website`.
   - Byggeindstillingerne læses fra `netlify.toml`, så I skal ikke udfylde noget.
4. **Login til redigeringsværktøjet (Netlify Identity)**
   - I Netlify: projektet → **Identity** → **Registration** → vælg **Invite only**.
   - Identity → **Services** → **Git Gateway** → **Enable** (godkend adgang til GitHub).
   - Redaktører skal ikke have en GitHub-konto. Ændringerne gemmes i GitHub via Git Gateway.
5. **Invitér redaktører**
   - Identity → **Users** → **Invite users** → skriv e-mailadressen.
   - Redaktøren får en mail, klikker på linket og vælger en adgangskode. Linket sender automatisk videre til /admin.
   - Glemt adgangskode: klik "Forgot password?" på login-siden.
   - Fjern en redaktør: Identity → Users → vælg personen → **Delete user**.

## Sådan redigerer man

1. Gå til **https://rcfa.dk/admin** og log ind med din e-mail og adgangskode.
2. Vælg det, du vil rette:
   - **Nyheder** – opret en ny nyhed med "+ nyhed". De 3 nyeste vises på forsiden.
   - **Tekstsider** – sider med fri tekst, fx referater. Start et afsnit med `>` for at vise det som en fremhævet beslutning.
   - **Sider på hjemmesiden** – forsiden, Om RCA, Viden, Bliv medlem, Dokumenter, Kontakt og menuen.
3. Tryk **Publicer → Publicer nu**. Ændringen er på hjemmesiden efter ca. 1 minut.

PDF'er uploades i feltet "PDF-fil" under Dokumenter eller under "Medier" øverst.

Siden om generalforsamlingen (mødetilstand og referent-værktøj) kan ikke redigeres i /admin.

## Teknik

- Siden er bygget med Eleventy (`npm run build`), redigeringsværktøjet er Decap CMS.
- Tekster ligger i `src/_data/*.json`, nyheder i `src/nyheder/`, tekstsider i `src/sider/`, PDF'er i `src/files/`.
- Lokalt: `npm install` og `npm start`.
