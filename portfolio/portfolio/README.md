# Portfolio – slik legger du den ut på GitHub Pages

Mappen er en ferdig nettside. Den trenger ingen bygging eller installasjon.

```
index.html               forsiden
style.css                felles stil
.nojekyll                sier til GitHub at filene skal vises som de er
cv/index.html            CV som nettside
cv/cv.pdf                CV som PDF
masteroppgave/index.html sammendrag med figurer
masteroppgave/masteroppgave.pdf
masteroppgave/fig/       figurene
spill/sambanditt/        Sambanditt IV
spill/kallet-3d/         Kallet 3D
spill/fjordkamp/         Fjordkamp
```

## 1. Lag konto og repo

1. Lag en gratis konto på github.com hvis du ikke har en. Brukernavnet blir en del av adressen.
2. Trykk **+** øverst til høyre og velg **New repository**.
3. Kall repoet nøyaktig `BRUKERNAVN.github.io`, med ditt eget brukernavn. Da blir adressen `https://BRUKERNAVN.github.io`.
4. Velg **Public** og trykk **Create repository**.

## 2. Last opp filene (uten Git)

1. Pakk ut zip-filen på maskinen din.
2. I det nye repoet: trykk **uploading an existing file**.
3. Dra *innholdet* av portfolio-mappen inn i vinduet (index.html, style.css og mappene cv, masteroppgave og spill). Ikke dra selve portfolio-mappen, da havner alt én mappe for dypt.
4. `.nojekyll` er en skjult fil. Hvis den ikke blir med, lag den i repoet: **Add file → Create new file**, kall den `.nojekyll`, la den være tom og lagre.
5. Trykk **Commit changes**.

## 3. Slå på GitHub Pages

1. Gå til **Settings → Pages** i repoet.
2. Under **Build and deployment**: velg **Deploy from a branch**, branch **main** og mappe **/ (root)**. Trykk **Save**.
3. Etter et par minutter er siden ute på `https://BRUKERNAVN.github.io`.

## 4. Bytt ut eksempelinnholdet

Navn, CV og masteroppgave er oppdiktet. Før du deler lenken:

- Søk etter `Ola Nordmann`, `ola.nordmann@example.com` og `BRUKERNAVN` i alle HTML-filene og bytt dem ut.
- Bytt `cv/cv.pdf` og `masteroppgave/masteroppgave.pdf` med dine egne filer (behold filnavnene, så virker lenkene).
- Skriv om teksten i `cv/index.html` og `masteroppgave/index.html`, og legg dine egne figurer i `masteroppgave/fig/`.
- Fjern det oransje banneret: slett linjen `<div class="mock">…</div>` øverst i hver side, og linjen `<div class="printonly">…</div>` i CV-en.

Du kan redigere filer direkte på github.com: åpne filen og trykk blyant-ikonet.

## 5. Eget domene (valgfritt, f.eks. .no)

1. Kjøp domenet hos en registrar (for .no må du ha en Norid-ID som privatperson).
2. Hos registraren, under DNS, legg inn fire A-poster for selve domenet (`@`):
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   og en CNAME-post for `www` som peker til `BRUKERNAVN.github.io`.
3. I repoet: **Settings → Pages → Custom domain**, skriv inn domenet og lagre.
4. Når sjekken er grønn, kryss av **Enforce HTTPS**. DNS kan bruke opptil et døgn.

## Legge til et nytt spill senere

1. Lag en ny mappe under `spill/`, f.eks. `spill/nytt-spill/`, og legg spillet der som `index.html`.
2. Kopier et av spill-kortene i `index.html` og endre tittel, tekst og lenke.
