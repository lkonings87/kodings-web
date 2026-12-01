# kodings.no

Nettsiden til Kodings AS, publisert gratis med GitHub Pages.

| Side | Adresse |
|---|---|
| Forside (IT-selskap: tjenester, produkter, om oss, kontakt) | https://kodings.no/ |
| Gloseklar | https://kodings.no/gloseklar/ |
| Personvern for Gloseklar (brukes i Google Play og i appen) | https://kodings.no/gloseklar/personvern/ |
| Personvernerklæring for Kodings AS (GDPR) | https://kodings.no/personvern/ |
| Informasjonskapsler | https://kodings.no/informasjonskapsler/ |

## Andre filer

| Fil | Hva den gjør |
|---|---|
| `assets/site.css` | Felles stil for alle Kodings-sidene |
| `kodings-ikon.png`, `favicon.png`, `favicon.ico`, `apple-touch-icon.png` | Kodings-logoen (samme som utviklerikonet i Google Play) |
| `og-bilde.png` | Forhåndsvisning når lenken deles (Facebook, Messenger, Slack osv.) |
| `404.html` | Vises hvis noen går til en side som ikke finnes |
| `robots.txt`, `sitemap.xml` | Hjelper Google å finne sidene. Send inn `https://kodings.no/sitemap.xml` i Search Console. |

Ny app? Legg den i en egen mappe (f.eks. `/nyapp/`), bytt ut kortet «Flere apper på vei» i `index.html`, og legg adressen til i `sitemap.xml`.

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
