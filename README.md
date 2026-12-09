# CarShare – Prototyp bezkontaktního carsharingu (TO-BE)

Školní projekt do předmětu **Objektové modelování (OMO1)** na **FIM UHK** (zimní semestr 2026/2027).  
**Autoři:** Adam Junek, Jakub Čihák (`IM3-p`)

## Popis projektu
Webový interaktivní prototyp ověřující cílový bezkontaktní proces výpůjčky vozidla (**TO-BE**) bez přítomnosti pracovníka pobočky a navazující požadavky specifikace **Ú5**. Aplikace běží čistě na straně klienta (`HTML`, `CSS`, `JavaScript`, `Leaflet` / `OpenStreetMap`) s ukládáním stavu do `localStorage`, takže nevyžaduje backend ani placené API klíče.

## Pokryté role a funkce

### 1. Zákazník (`UC-01`, `UC-02`)
* **Mapa zóny a filtrování:** Interaktivní mapa (Hradec Králové, Týniště n. O., Vamberk, Rychnov n. K.) se špendlíky vozidel podle stavu a rychlé filtrování lokalit.
* **Rezervace a ověření:** Simulace testovacích profilů (platný ŘP + karta, expirovaný ŘP, nedostatek prostředků na kauci 5 000 Kč), paralelní blokace kauce a vydání digitálního IoT klíče.
* **Hlášení problému před jízdou:** Možnost popsat zjištěný problém (znečištění, kosmetické poškození, výbava, technická závada) a zvolit dopad (*pojízdný* vs. *nepojízdný* se zablokováním vozu a uvolněním kauce).
* **Jízda, vrácení a triáž:** Průběh jízdy (čas, km, cena), pořízení 4 povinných fotografií, simulace OBD telemetrie (palivo, chybové kódy `None` / `Minor` / `Critical`, poškození), vystavení faktury a automatická triáž stavu vozidla.

### 2. Servisní technik (`UC-03`, `UC-04`)
* Správa zakázek založených z OBD triáže nebo hlášení zákazníka.
* Zobrazení telemetrie (hladina paliva, OBD kód, tachometr) a obousměrná komunikace s Back-office.
* Diagnostika závady, záznam opravy, povinný výstupní checklist a návrat vozu do aktivní flotily.

### 3. Back-office (SAP Fiori dlaždice)
* Přehledové čtvercové dlaždice (`PM`, `FLEET`, `CS`, `QM`, `SD/FI`, `BC`) pro správu flotily a GPS polohy, aktivních pronájmů, komunikace se servisem, zákaznických hlášení, fakturace a kaucí, záznamů OBD telemetrie (`TelemetryLog`) a auditního logu procesního enginu.
* Okamžitá změna provozních stavů vozidel (*Volné*, *V provozu*, *Údržba*, *Blokováno*) promítaná na mapu napříč všemi rolemi.

## Spuštění
1. Otevřete `index.html` přímo v prohlížeči nebo nasadíte repozitář přes **GitHub Pages** (`Settings → Pages → Deploy from a branch → main / root`).
2. Pro návrat do výchozího stavu použijte tlačítko **Reset dat** v záhlaví.

## Známá omezení prototypu (oproti TO-BE / Ú5)
* Chybí automatická kontrola zaparkování v povolené GPS zóně (geofencing) při vrácení vozu.
* Externí systémy (BankID/OCR, platební brána, OBD/IoT jednotka) jsou simulovány a data jsou uložena lokálně v `localStorage`.