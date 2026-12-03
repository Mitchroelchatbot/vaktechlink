# Handoff — VakTechLink website

Overdrachtsdocument voor het voortzetten van dit project in een nieuwe Claude-sessie
(bijvoorbeeld vanaf een zakelijk Claude-account). Laatst bijgewerkt: 3 december 2026.

---

## 1. Wat dit project is

Statische one-page website voor **VakTechLink** — tussenpersoon in de bouw, Eindhoven
(Zuid-Oost & Oost Brabant). Contactpersoon op de site: Gino Umans.

- **Repository:** `Mitchroelchatbot/vaktechlink` (GitHub, publiek)
- **Live:** https://vaktechlink.nl
- **Hosting:** Netlify, project `vaktechlink`, site-ID `830a082b-32a8-4ce2-abfa-e7073bfe31a5`
- **Deploy:** automatisch vanaf branch `main`. Een merge naar `main` staat binnen ±1 minuut live.
- **Geen build-stap.** Alleen platte HTML, CSS en vanilla JavaScript. Geen frameworks,
  geen npm, geen bundler.

### Harde technische afspraken
Deze gelden voor al het werk aan deze site:

- Geen frameworks, geen externe libraries, geen npm.
- **Geen `localStorage` of `sessionStorage`** (is eerder wél gebruikt voor de airco-popup,
  maar die popup is inmiddels verwijderd).
- Alle CSS staat inline in een `<style>`-blok per pagina; alle JS in `<script>`-blokken
  onderaan. Er zijn bewust geen losse .css/.js-bestanden.
- Huisstijl: geel `#F5C21B`, geel-donker `#e0b000`, grijs `#4A4A4A`, lichtgrijs `#F5F5F2`,
  donker `#1F1F1F`, donker-card `#2A2A2A`. Fonts: Barlow Condensed (koppen), Barlow (tekst),
  via Google Fonts.

---

## 2. Bestandsstructuur

```
index.html          Nederlandse homepage (one-pager, ~1400 regels incl. CSS en JS)
voorwaarden.html    Algemene voorwaarden (NL)
privacy.html        Privacyverklaring (NL)
en/index.html       Engelse homepage
en/terms.html       Terms & Conditions (EN)
en/privacy.html     Privacy Statement (EN)
admin/index.html    Decap CMS loader
admin/config.yml    CMS-configuratie
content/site.json   CMS-teksten Nederlands
content/site-en.json CMS-teksten Engels
images/             Alle afbeeldingen
```

**Belangrijk:** pagina's in `en/` gebruiken **absolute paden** (`/images/...`), de
Nederlandse pagina's in de root gebruiken **relatieve paden** (`images/...`). Verwar die
twee niet bij het kopiëren van code tussen talen.

---

## 3. Secties van de homepage

In volgorde: nav → hero → diensten (`#diensten`) → werkwijze (`#werkwijze`) →
projecten (`#projecten`) → reviews (`#reviews`) → contact (`#contact`) → footer.

- **Projecten-slideshow:** 11 foto's, vierkant (1:1) kader, max 600px breed, gecentreerd.
  Auto-doorloop elke 5s, pijltjes, klikbare dots, swipe op mobiel, pauzeert bij hover.
  De 2 panoramafoto's zijn er bewust **uit** gehaald (staan nog wel in `images/`).
- **Diensten:** 15 kaarten met emoji-iconen. Vijf daarvan zijn klikbaar en openen een
  lightbox met foto's, via `data-lightbox="..."`: `renovatie`, `badkamer`, `vloeren`,
  `kozijnen`, `tuinrenovatie`. De fotosets staan in het `galleries`-object in de JS.
  Klikbare en niet-klikbare kaarten zien er **bewust identiek** uit (alleen `cursor:pointer`).
- **Reviews:** 4 statische Google-reviews in eigen huisstijl. De eerste (Davy Bastiaans)
  is een uitgelichte kaart over de volle breedte met pluspunten en 3 projectfoto's;
  daaronder 3 kaarten naast elkaar. Datums als maand + jaar ("mei 2026"), niet als
  "3 dagen geleden" — dat veroudert.
- **Contactformulier:** Formspree, endpoint `https://formspree.io/f/xdabbqwo`. Verstuurt
  JSON met o.a. `taal` (`NL`/`EN`) en `_subject`. Engelse aanvragen krijgen
  `Nieuwe aanvraag via VakTechLink (ENGELS)` als onderwerp, zodat Gino ziet dat hij in het
  Engels moet antwoorden. Na versturen verschijnt een bedankscherm.
- **Netlify Identity widget:** staat **alleen** op de Nederlandse homepage (nodig voor de
  CMS-login). Bewust niet op de Engelse pagina's.

---

## 4. Tweetaligheid (NL / EN)

- Taalwissel `NL | EN` in de nav van alle zes pagina's, actieve taal in geel.
  Blijft zichtbaar op mobiel (de gewone navlinks zijn daar verborgen).
- Geen automatische doorverwijzing op browsertaal — bewuste keuze.
- `hreflang` (`nl` / `en` / `x-default`) en een eigen `canonical` per pagina.
- Engelse juridische pagina's hebben bovenaan een kader: *"This is a translation for your
  convenience. In case of any discrepancy, the Dutch version prevails."* met link naar het
  Nederlandse origineel.
- Reviews blijven **in het Nederlands** (letterlijke klantquotes), met op de Engelse pagina
  de regel *"Reviews are shown in their original language (Dutch)."*

### Valkuil: het CMS-script overschrijft de taal
`index.html` laadt `/content/site.json`, `en/index.html` laadt `/content/site-en.json`.
Dat script vult elementen met `data-cms`, `data-cms-html` en `data-cms-img`. Kopieer je de
Nederlandse pagina naar `en/` zonder die fetch-URL aan te passen, dan wordt de Engelse
pagina na het laden alsnog Nederlands. Altijd testen door de pagina te laden en ná ±1 seconde
te controleren of de tekst Engels blijft.

---

## 5. CMS (Decap)

- **URL:** https://vaktechlink.nl/admin/ (schuine streep aan het eind hoort erbij)
- **Login:** Netlify Identity. Gebruikers uitnodigen via Netlify → vaktechlink → Identity.
  Inloggen kan ook via de widget op de homepage; die stuurt door naar `/admin/`.
- **Backend:** git-gateway op branch `main`. Opslaan = commit naar `main` = Netlify deploy.
- **Collectie "Website teksten & foto's"** bevat twee bestanden:
  - *Homepagina* → `content/site.json`
  - *Homepagina (Engels)* → `content/site-en.json`
  Beide met dezelfde velden en Nederlandse labels.

### Openstaand puntje
De velden **Project 1 t/m 4** (titel + foto) staan nog in het CMS en in beide JSON-bestanden,
maar worden **nergens meer op de site getoond** — de projectensectie is inmiddels de
slideshow die foto's rechtstreeks uit `images/` haalt. Deze velden doen dus niets.
Kunnen opgeruimd worden (uit `admin/config.yml` én uit beide JSON-bestanden tegelijk,
anders klopt de veld/data-pariteit niet meer).

Reviews, diensten en werkwijze-teksten zijn **niet** via het CMS bewerkbaar; die staan vast
in de HTML.

---

## 6. Werkwijze bij wijzigingen

Zo is het tot nu toe gegaan, en dat werkt:

1. Branch `claude/zen-bardeen-ZDBSv` starten vanaf de laatste `main`.
2. Wijziging maken, **in een echte browser testen** (zie hieronder).
3. Committen, pushen, PR openen, PR mergen naar `main`.
4. Netlify-deploy controleren (status `ready`, `commit_ref` moet matchen).
5. Branch opnieuw syncen met `main`.

### Let op: squash-merges laten de branch uiteenlopen
PR's #1 t/m #8 zijn met **squash** gemerged. Daardoor deelt de werkbranch geen historie meer
met `main` en krijg je bij een volgende PR een merge-conflict, ook als de bestanden identiek
zijn. Oplossing die toen gewerkt heeft: branch resetten op `origin/main` en alleen de nieuwe
commit er met `cherry-pick` bovenop zetten, daarna force-pushen. Vanaf PR #9 is er met een
gewone **merge** gewerkt en speelde dit niet meer. Houd dat aan.

### Testen
Er zijn geen unit tests. Testen gebeurt met een lokale server plus Playwright/Chromium:

```bash
cd /pad/naar/vaktechlink && python3 -m http.server 8777
```

Chromium staat vast op `/opt/pw-browsers/chromium-1194/chrome-linux/chrome`
(`PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers`, niet `playwright install` draaien).
Gecontroleerd is onder meer: console-fouten, HTTP-status van alle afbeeldingen, alle interne
links, taalwissels heen en weer, slideshow, lightbox, formulierpayload per taal, en mobiel
(390×844) op zichtbaarheid van de taalwissel en horizontale overflow.

**Twee terugkerende valse alarmen** bij dat testen — geen sitefouten:
- 404 op `/favicon.ico` (bestaat niet; ook niet op de echte site).
- Geblokkeerde hosts in de cloud-sandbox: `fonts.googleapis.com`,
  `identity.netlify.com`, `www.google.com`, `drive.google.com`, `docs.netlify.com`,
  `www.cloudflare.com`, en zelfs `vaktechlink.nl` zelf. Die werken in productie prima.
  Controleer de live site daarom via de Netlify API (deploy-status + `commit_ref`), niet met
  `curl` naar het domein.

---

## 7. Openstaande punten

### a) Analytics — AFGEROND (3 december 2026, PR #15)
Google Analytics 4 draait live, meet-ID `G-SSMLTVGZF0` (property www.vaktechlink.nl).
Gecontroleerd: banner verschijnt, na Accepteren komt de bezoeker binnen in Realtime.

- **Cookiebanner** op alle zes pagina's (NL/EN), Accepteren en Weigeren even prominent.
  GA wordt **pas geladen na Accepteren** (geen tracking zonder toestemming).
- Keuze 12 maanden in first-party cookie `vtl_consent` (`granted`/`denied`), dus geen
  localStorage. Bij weigeren worden bestaande `_ga`-cookies verwijderd.
- Consent Mode v2 standaard `denied`; Google signals en advertentiesignalen uit.
- Link **Cookie-instellingen** in de footer (`data-cc-open`) heropent de banner.
- Events: `generate_lead` (contactformulier, met `taal`), `klik_bellen`, `klik_whatsapp`,
  `klik_mail`. Het formulier roept `window.vtlTrackLead(taal)` aan.
- CSS staat in een tweede `<style>`-blok vlak voor `</head>`, banner + script vlak voor
  `</body>`; de code is op alle zes pagina's identiek, alleen teksten/privacylink verschillen.
- Privacyverklaring NL/EN: artikel 7 *Cookies en websitestatistieken*, Contact is nu artikel 8.
- GA-instellingen: gebeurtenisgegevens 14 maanden bewaard, verwerkersovereenkomst
  geaccepteerd (2 dec 2026), alle opties voor gegevens delen uit.
- Primair domein is `https://vaktechlink.nl` (zonder www; www stuurt door via 301). Canonicals,
  hreflang en sitemap gebruiken daarom het adres zonder www.
- `sitemap.xml` (6 pagina's met hreflang) en `robots.txt` (blokkeert `/admin/`) staan in de root.
  Bij nieuwe pagina's de sitemap bijwerken.
- Nog te doen (optioneel): `generate_lead` als belangrijke gebeurtenis markeren zodra hij
  voor het eerst binnenkomt; Google Search Console koppelen (voorkeur: Domein-property via
  DNS-TXT-record; verificatie via GA werkt niet omdat GA pas na toestemming laadt) en daar
  `sitemap.xml` indienen.

### b) Foto's van Gino uit Google Drive
Er staan 6 WhatsApp-foto's (15 okt 2026) in de Drive-map **Fotos Gino**
(folder-ID `1vnmurqsB0sGKlYOWLRBw7ceF9eNGhtsS`). Die zijn **nog niet op de site gezet**.

Blokkade: de map is van het account `mitch.roel.chatbot@gmail.com`, maar de foto's zelf zijn
geüpload door **info@vaktechlink.nl**. De Drive-koppeling ziet ze wel in de maplijst, maar
elke poging om een bestand te openen geeft "Requested entity was not found". Oplossing die
is voorgesteld maar nog niet uitgevoerd: de foto's in Drive selecteren → rechtermuisknop →
**Een kopie maken**; de kopieën zijn dan van het eigen account en wél leesbaar.

Afgesproken plan zodra de foto's beschikbaar zijn: toevoegen als extra slides vooraan in de
projecten-slideshow, vierkant bijgesneden en gecomprimeerd, met onderschriften. Er is een
visueel voorbeeld van die plaatsing aan de klant getoond en goedgekeurd.

**Let op:** afbeeldingen die in de chat geplakt worden, komen niet als bestand op de server
terecht — die kunnen niet bijgesneden of opgeslagen worden. Foto's moeten via Drive of een
zip-upload komen.

### c) Airco-actie
Er is in juli een airco-actie-popup gebouwd (prijzen LG €2.250 / AUX €1.950 /
Mitsubishi €2.450, 3.5 kW single split, incl. montage & btw) en in september op verzoek
**volledig verwijderd**. De flyer-inhoud is destijds in HTML/CSS nagebouwd; die code staat
niet meer in de repo maar is terug te vinden in commit `f988b89`, mocht de actie terugkomen.

### d) Reviews
Er is eerder geprobeerd de reviews **live** uit Google te halen (Places API, daarna een
Elfsight-widget). Beide zijn teruggedraaid: de widget toonde een "powered by"-balk die alleen
tegen betaling weg mag, en de Places API vraagt een API-key plus setup. Eindkeuze: 4 statische
reviews in eigen huisstijl. Nieuwe reviews moeten dus handmatig worden bijgewerkt. Google
Maps/reviews zijn niet automatisch uit te lezen vanuit de sandbox (host geblokkeerd).

---

## 8. Externe diensten en accounts

| Dienst | Waarvoor | Opmerking |
|---|---|---|
| GitHub | `Mitchroelchatbot/vaktechlink` | publieke repo |
| Netlify | hosting + Identity (CMS-login) | project `vaktechlink` |
| Formspree | contactformulier | endpoint `xdabbqwo` |
| Google Drive | bron voor projectfoto's | map *Fotos Gino* |

**Contactgegevens op de site:** 06 31 55 84 48 (internationaal: +31 6 31 55 84 48),
info@vaktechlink.nl, KvK 94546932, btw NL005091587B45.

---

## 9. Bij de overstap naar het zakelijke account

Op het nieuwe account moeten deze koppelingen opnieuw gelegd worden voordat hetzelfde werk
mogelijk is:

1. **GitHub** — toegang tot `Mitchroelchatbot/vaktechlink` (lezen én pushen).
2. **Netlify** — connector autoriseren, anders is de deploy-status niet te controleren.
   (In deze laatste sessie vroeg Netlify al opnieuw om autorisatie.)
3. **Google Drive** — alleen nodig voor de foto's van Gino; let op het eigenaarsprobleem
   hierboven.

Verder is er niets dat aan het account vastzit: alle broncode, CMS-inhoud en afbeeldingen
staan in de repo, en dit document hoort daar ook bij.
