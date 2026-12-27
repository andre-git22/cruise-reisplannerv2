## 9. Extra's na initiële Build

### 9.1 v2.4.1 — Uitbreiding Intake-wizard met Stap 3: Excursies & Dagkoppeling
**Datum:** 27 december 2026  
**Aanleiding:** Bij het aanmaken van een nieuwe reis (`+ Nieuwe reis`) ontbrak de mogelijkheid om direct excursies vast te leggen en deze optioneel aan een specifieke dag te koppelen.

#### Functionele toevoegingen
* **Intake-wizard Stap 3 (Excursies & Dagkoppeling):**
  * De gebruiker kan tijdens het aanmaken van een nieuwe reis **nul, één of meerdere excursies** toevoegen voordat de reis wordt opgeslagen.
  * Per excursie zijn de volgende velden beschikbaar:
    * **Naam excursie** (bijv. *Kustwandeling*, *Ronda dagtrip*, *Eilandtour*).
    * **Type:** `Zelfstandig (Te voet / OV)`, `Rederij-excursie` of `Geboekte tour`.
    * **Dagkoppeling (optioneel):** dropdown met `Nog niet inplannen (alleen in Excursies-tab)` of dynamisch `Dag 1` t/m `Dag N` op basis van het aantal dagen uit Stap 1.
    * **Optionele starttijd**, **geschatte duur**, **richtprijs** en **korte notitie / Plan B**.
  * Overzichtslijst met mogelijkheid om een toegevoegde excursie vóór opslaan weer te verwijderen.
* **Automatische koppeling bij opslaan (`schemaVersion: "2.0"`):**
  * Alle toegevoegde excursies worden opgeslagen in `tripData.excursions[]`.
  * Excursies met een gekozen dag (`Dag X`) worden automatisch als tijdslot in **Plan A** van die dag geplaatst met een `Excursie`-badge en een `excursionId`-koppeling.
  * De bestaande knop **`+ Voeg stappen toe aan Dag X`** in het Excursies-tabblad blijft volledig behouden.

#### Versienummer & Regressiecheck
* Versienummer overal bijgewerkt naar **`v2.4.1`** (`<title>`, UI-headerbadge, `APP_VERSION`, `CACHE_VERSION`).
* Bestaande v2.4.0 functionaliteit (IndexedDB, voorgeladen reizen Málaga & Mein Schiff 1, Plan A/B, Leaflet/SVG-kaart, DIY-stappenplan, paklijst en merge-sync) is ongewijzigd behouden.