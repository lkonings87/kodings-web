# kodings.no

Nettsiden til Kodings AS, publisert gratis med GitHub Pages.

| Side | Adresse |
|---|---|
| Forside | https://kodings.no/ |
| Gloseklar | https://kodings.no/gloseklar/ |
| Personvern for Gloseklar (brukes i Google Play og i appen) | https://kodings.no/gloseklar/personvern/ |

## Oppdatere personvernsiden

Personvernteksten lages fra Gloseklar-prosjektet (samme tekst som i appen):

```bash
cd ~/gloseklar && npx tsx scripts/make-privacy-html.ts
cp docs/personvern.html ~/kodings-web/gloseklar/personvern/index.html
cd ~/kodings-web && git add -A && git commit -m "Oppdatert personvern" && git push
```

## app-ads.txt (legges til når AdMob-kontoen finnes)

AdMob krever filen `app-ads.txt` på rota av nettsiden. Lag den med din egen publisher-ID fra AdMob:

```
google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0
```

Filen skal ligge her i mappen, ved siden av `index.html`.
