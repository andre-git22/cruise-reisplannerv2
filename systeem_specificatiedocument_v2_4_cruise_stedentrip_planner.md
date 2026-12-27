# Systeem Specificatiedocument: Cruise & Stedentrip Planner
**Versie:** 2.4 (Inclusief Release-, Regressie- & Opleverbeleid)  
**Datum:** 27 december 2026  
**Doel:** Definitieve functionele, technische en gebruiksvriendelijke blauwdruk voor het bouwen van een robuuste, offline-first reis- en cruiseplanner die als **één responsieve Progressive Web App (PWA)** werkt op zowel **MacBook (desktop)** als **iPhone (mobiel)**.

---

## 1. Visie & Architectuurprincipes
De **Cruise & Stedentrip Planner** is een lichtgewicht, **zero-build Vanilla JS PWA** voor het kiezen, plannen, uitvoeren en beheren van zowel **stedentrips** (bijv. Málaga) als **cruises** (bijv. Mein Schiff 1 Caribbean, AIDAstella Antalya).

### Kernprincipes (v2.4)
1. **Eén responsieve codebase (Single App):** Eén codebase vervangt de losse MacBook- en iPhone-bestanden om *feature drift* en dubbel onderhoud te voorkomen.
2. **Strikte scheiding van Data en Gebruikersstatus:** `tripData` (het reisplan) en `userState` (notities, vinkjes, actieve dag, Plan A/B-keuze, intake-profiel) blijven strikt gescheiden.
3. **Eén canoniek schema (`schemaVersion: "2.0"`):** Alle interne logica werkt uitsluitend op het canonieke schema. Externe/legacy JSON-formaten gaan via een **expliciete import-adapter** met conversierapport (geen stille fallbacks).
4. **Offline-first & betrouwbare opslag:** **IndexedDB** vervangt `localStorage`, ondersteund door een versiegebonden **Service Worker (`sw.js`)**.
5. **Veiligheid & tijdzone-correctheid:** Verplichte HTML-sanitatie (`escapeHtml()` / `textContent`) tegen XSS, en ISO 8601-tijden met expliciete tijdzone-offset voor cruises.
6. **Geen regressies & volledige oplevering:** Elke nieuwe versie wordt gecontroleerd op bestaande functionaliteit en altijd volledig en direct downloadbaar opgeleverd.

---

## 2. Responsieve Architectuur (MacBook & iPhone)

| Schermbreedte | Layout | Navigatie | Kaartweergave |
| :--- | :--- | :--- | :--- |
| **Desktop (`>= 980px`)** | Split-view (dagplan links, vaste/sticky kaart rechts), overzichtstabellen, printweergave (`@media print`) | Top-navigatie met tabbladen | Altijd zichtbaar naast de tijdlijn + knop `Zoom passend` |
| **Mobiel (`< 980px`)** | Enkelkoloms kaarten, swipebare/scrollbare dag-pills, touch-vriendelijke doelen (`min-height: 44px`) | Vaste onderste navigatiebalk (5 iconen) met `env(safe-area-inset-bottom)` | Aparte tab (`Kaart`) met lazy loading (`invalidateSize()`) |

### Bestandsstructuur (ES-modules, zero-build)
* `index.html` — Applicatiestructuur en UI.
* `styles.css` — Responsieve vormgeving en `@media print`.
* `app.js` — UI-rendering, navigatie en event handling.
* `db.js` — IndexedDB-laag (`tripData`, `userState`, `backups`).
* `import-adapter.js` — Validatie en expliciete conversie naar `schemaVersion: "2.0"`.
* `intake.js` — Intake-wizard en briefing-generator.
* `manifest.json` & `sw.js` — PWA-manifest en versiegebonden Service Worker.
* `vendor/leaflet/` — Lokaal gebundelde Leaflet JS/CSS.

---

## 3. Uitgebreide Intake-wizard (Keuzehulp Cruise & Stedentrip)
De **Intake-wizard** (beschikbaar via `+ Nieuwe reis` in **Beheer & Sync** of op het startscherm) verzamelt voorkeuren zodat de planner direct een passend dagplan, paklijst en excursie-advies kan genereren of exporteren als briefing/JSON.

### 3.1 Stap 1 — Reistype, Periode & Randvoorwaarden
* **Type reis:** `Stedentrip`, `Cruise`, of `Combinatie (Cruise + voor-/naverblijf)`.
* **Reisgezelschap:** Aantal volwassenen/kinderen, eventuele mobiliteitswensen (vlakke routes, liften, weinig trappen).
* **Periode & Flexibiliteit:** Start-/einddatum of voorkeursmaand(en), gewenste duur (aantal dagen/nachten), en **uitgesloten data** (met automatische conflictcheck).
* **Budgetniveau:** `Budget`, `Middenklasse`, `Comfort` of `Luxe` (+ optioneel richtbudget per dag/p.p.).

### 3.2 Stap 2 — Voorkeuren per Reistype
**Bij keuze `Stedentrip`:**
* **Bestemming & Ankerpunt:** Stad + locatie hotel/appartement (voor loopafstanden).
* **Reistempo & Stijl:** `Rustig (1–2 stops/dag)`, `Gemiddeld (2–3 stops)`, `Actief (4+ stops)`.
* **Interesses:** Wandelen/natuur, cultuur/musea, geschiedenis/erfgoed, fotografie, gastronomie, markten/wijken, strand/kust.
* **Vervoer ter plaatse:** `Vooral te voet`, `OV (trein/bus/tram)`, `Taxi/huurauto`.
* **Plan B-voorkeur (weer):** Musea, overdekte markten, wellness/cafés, winkelen.

**Bij keuze `Cruise`:**
* **Rederij / Schip (optioneel):** Bijv. Mein Schiff, AIDA, MSC, Holland America, of `Nog te kiezen`.
* **Regio & Vertrekhaven:** Caribbean, Middellandse Zee (West/Oost), Noord-Europa/Fjorden, Canarische Eilanden, etc.
* **Hutvoorkeur:** `Binnen`, `Buitenzicht`, `Balkon`, `Suite` + **liggingseis** (*rustig, weg van liften, bars en theater*).
* **Excursie-strategie:** `Zelfstandig (OV/te voet)`, `Mix (vergelijken)`, `Bij voorkeur rederij-excursies`.
* **All-aboard buffer:** Standaard `60 min`, `90 min` of `120 min` vóór vertrek terug op de kade.

---

## 4. Uitgebreide Stappen voor een Zelfstandige Excursie
Om een zelfstandige excursie (DIY) zonder stress te kunnen uitvoeren, wordt elke zelfstandige excursie in de planner uitgebreid met een **stap-voor-stap draaiboek**. Dit omvat de exacte route, bezienswaardigheden per stop, afstanden en tijdbudgetten.

### 4.1 Verplichte Onderdelen per Zelfstandige Excursie
1. **Start- & Eindpunt (Ankerpuntkoppeling):**
   * Exacte opstapplaats (bijv. *Cruise Terminal uitgang*, *Station Málaga María Zambrano* of *Hotel*).
   * Afstand en reistijd van het ankerpunt naar het startpunt van de excursie.
2. **Route & Navigatie (Etappe-voor-etappe):**
   * **Vervoerswijze per etappe:** Te voet, stadsbus/lijnnummer, trein, tram of taxi.
   * **Afstand (km) & Duur (min):** Per etappe én als totaaloverzicht (bijv. *Totaal: 6,4 km · ~1u 35m lopen*).
   * **Hoogteverschil / Ondergrond (optioneel):** Bijv. *Vlakke boulevard*, *Trappen/kasseien* of *Steil pad (+120 m)*.
   * **Directe Kaarten-link:** Per stop een klikbare Apple Kaarten-link (`dirflg=w` voor wandelen of `dirflg=r` voor OV).
3. **Bezienswaardigheden & Highlights (POI's):**
   * Per stop: naam, korte beschrijving (waarom de moeite waard), aanbevolen verblijfsduur ter plaatse (bijv. *45 min*), eventuele toegangsprijs/ticketinfo en openingstijden.
   * **Fotostops & Uitzichtpunten:** Specifieke aanwijzingen voor mooie uitzichten of pauzeplekken.
4. **Praktische Stap-voor-Stap Uitvoering (Checklijst):**
   * **Voor vertrek:** Online tickets/QR-codes downloaden, offline kaart controleren, kleingeld/OV-kaart checken.
   * **Heenreis:** Exacte lijn/richting, halte om uit te stappen, en wat te zeggen tegen een taxichauffeur (inclusief richtprijs).
   * **Tijdens de route:** Volgorde van stops (om de drukte voor te zijn of met de zon mee te lopen).
   * **Terugreis & Veiligheidsmarge:** Laatste aanbevolen vertrektijd (voor cruises gekoppeld aan de *All-aboard buffer*) + nood-alternatief (bijv. *Taxi terug naar haven kost ~€15 / 12 min*).
5. **Plan B (Slechtweer / Tijdgebrek):**
   * Korte versie van de route of overdekt alternatief direct op de route.

### 4.2 Canoniek Datamodel-fragment (`diyGuide` in `excursions[]`)
In `schemaVersion: "2.0"` krijgt elk excursie-object een optioneel `diyGuide`-blok:

```json
{
  "id": "exc-pedregalejo",
  "name": "Kustwandeling Pedregalejo & El Palo",
  "type": "Zelfstandig (Te voet / Bus)",
  "status": "Gepland",
  "totalDistanceKm": 5.8,
  "totalDuration": "3,5 – 4 uur (incl. stops)",
  "estimatedCost": "Gratis (OV terug: €1,40 p.p.)",
  "effort": "Laag–Middel (vlak)",
  "diyGuide": {
    "startPoint": { "name": "Muelle Uno / Vuurtoren La Farola", "lat": 36.7146, "lng": -4.4112 },
    "endPoint": { "name": "Boulevard El Palo", "lat": 36.7191, "lng": -4.3612 },
    "prepChecklist": [
      "Water en zonnebril meenemen (weinig schaduw op de boulevard).",
      "Eventueel buskaartje/contactloos betalen voor de terugweg (Lijn 3 of 11)."
    ],
    "steps": [
      {
        "step": 1,
        "time": "10:00",
        "title": "La Farola & Playa de la Malagueta",
        "mode": "Te voet",
        "distanceKm": 1.2,
        "durationMin": 15,
        "stayMin": 15,
        "lat": 36.7196,
        "lng": -4.4071,
        "highlights": "Vuurtoren, stadsstrand en de bekende 'Malagueta'-letters (fotostop).",
        "cost": "Gratis"
      }
    ],
    "returnAdvice": "Terug te voet (zelfde route) of met stadsbus lijn 3 / 11 richting Alameda Principal (±20 min, €1,40 p.p.).",
    "emergencyFallback": "Taxi vanaf Paseo Marítimo El Palo terug naar het centrum (±€12–15, 15 min).",
    "planB": "Bij harde wind of regen: bezoek Centre Pompidou Málaga bij Muelle Uno."
  }
}
```

### 4.3 Weergave in de UI (Desktop & Mobiel)
* **Excursies-tabblad:** Elke excursie met een `diyGuide` krijgt een uitklapbare knop **`Bekijk route & stappen (X km)`**.
* **Route-overzicht in de kaart:** Klikken op **`Toon excursie op kaart`** tekent de genummerde stappen (`1`, `2`, `3`...) en een verbindingslijn op de Leaflet-kaart met totale afstand.
* **Koppeling aan Dagplan:** Knop **`+ Voeg stappen toe aan Dag X`** zet de etappes als tijdsloten in Plan A van de gekozen dag.

---

## 5. Functionele Specificaties (Overige Modules)
* **Reisselectie, Header & Onboarding:** Reis-selector, wegklikbare snelstartkaart, offline-badge en live boarding-aftelklok (cruises) met lokale haventijd.
* **Dagplan & Interactieve Kaart:** Automatische selectie van "Vandaag", context-strip (all-aboard + live weer via Open-Meteo), Plan A/B-toggle, tijdlijn met Apple Kaarten-links, eigen dagnotitie en offline SVG-routekaart fallback.
* **Volledige Reis & Totaalroute:** Chronologisch overzicht met hemelsbrede route-som (Haversine).
* **Paklijst:** Standaarditems + eigen items, categorieën en voortgangsteller.
* **Beheer & Sync:** *Nieuwe reis (Intake-wizard)*, *Reis kopiëren*, *Backup maken (Exporteer)*, *Synchroniseren (Samenvoegen/Vervangen)*, en inklapbare *Geavanceerd (JSON)* sectie voor JSON-patches en volledige import met conversierapport.

---

## 6. Data-architectuur, Opslag & Synchronisatie
* **IndexedDB (`cst_planner_db`):** Object stores voor `tripData`, `userState` en `backups`.
* **Merge-strategie (`userState`):** Per record een `updatedAt`-timestamp; bij *Samenvoegen (Merge)* wint de meest recente wijziging.
* **Beveiliging:** Alle dynamische tekst via `escapeHtml()` / `textContent`; strikte `Array.isArray()`-controles.

---

## 7. Release-, Kwaliteits- & Regressiebeleid (Nieuw in v2.4)
Om te garanderen dat de planner bij doorontwikkeling (bugfixes én nieuwe functionaliteit) betrouwbaar blijft, gelden de volgende **verplichte opleverregels** voor elke nieuwe versie:

### 7.1 Geen nieuwe bugs / Regressiepreventie
* **Gerichte wijzigingen:** Wijzig bij een bugfix of nieuwe feature alleen de relevante modules/functies zonder werkende functionaliteit onnodig te herschrijven.
* **Verplichte Regressietest-checklist vóór oplevering:**
  1. **Reisselectie & Opslag:** Schakelen tussen reizen werkt; `tripData` en `userState` blijven gescheiden en behouden na herladen.
  2. **Import & Normalisatie:** Bestaande én legacy JSON-bestanden laden foutloos zonder crashes (inclusief `Array.isArray()`-checks en duidelijke fout-/waarschuwingsmeldingen).
  3. **Dagplan & Plan A/B:** Dag-pills, tijdlijn, Plan A/B-toggle, dagnotities en context-strip (weer / all-aboard) functioneren op desktop én mobiel.
  4. **Kaarten & Links:** Leaflet-kaart markers, lijnen, `Zoom passend` en Apple Kaarten-links werken zonder consolefouten (ook bij ontbrekende coördinaten of offline status).
  5. **Excursies & Paklijst:** Filters, DIY-stappen, vinkjes en eigen paklijst-items blijven werken.
  6. **Responsiviteit & Syntax:** Geen JS-syntaxfouten; layout klopt op zowel MacBook (`>= 980px`) als iPhone (`< 980px`).
* **Automatische Backup:** Voor elke JSON-patch of import wordt altijd een herstelbare backup opgeslagen (*Ongedaan maken*).

### 7.2 Altijd volledige & downloadbare versies
* **Geen losse fragmenten of patches als oplevering:** Bij elke update (kleine bugfix of grote feature) wordt **altijd het volledige, direct werkende en downloadbare bestand** opgeleverd — nooit alleen een los codeblokje dat de gebruiker zelf moet knippen en plakken.
* **Consistent versienummer:** Elke release krijgt een uniek, oplopend versienummer (bijv. `v2.4.0`) dat zichtbaar is in:
  * de bestandsnaam (bijv. `cruise-stedentrip-planner-v2.4.0.html`),
  * de `<title>` en UI-badge in de header,
  * de `APP_VERSION`-constante en de Service Worker `CACHE_VERSION`.
* **Beknopte changelog:** Bij elke oplevering wordt kort vermeld *wat* is opgelost of toegevoegd en *hoe* de gebruiker dit direct kan controleren.

---

## 8. Installatie- en Gebruikershandleiding
* **iPhone (iOS Safari):** Open HTTPS-adres → Deel-icoon → *Zet op beginscherm* → open altijd via het app-icoon (let op: Safari-browser en beginscherm-app hebben op iOS gescheiden opslag).
* **MacBook (macOS):** In Safari via *Archief → Zet in Dock*, of in Chrome via het *Installeer-icoon* in de adresbalk.
* **Dagelijks gebruik:** Thuis één keer openen op wifi voor offline cache; onderweg Plan A/B en DIY-excursiestappen gebruiken met Apple Kaarten; synchroniseren via **Beheer & Sync → Samenvoegen (Merge)**.