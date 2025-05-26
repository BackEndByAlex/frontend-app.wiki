# Projektplan - Timelock

## Projektinformation

**Projektnamn:** Timelock\
**Student:** Alexandru C.A\
**Kontaktuppgifter:** alexsept100@gmail.com\
**Projektstart:** 22-04-2025\
**Inlämning "till mig själv":**  30-05-2025\
**Version:** 1.0

---

## Bakgrund

Detta projekt utvecklades som en del av min utbildning för att visa förståelse för moderna webbutvecklingstekniker och mikroservice-arkitektur. Jag valde att bygga ett lösenordshanteringssystem eftersom det täcker många viktiga aspekter inom webbutveckling - från säkerhet till databashantering.

Tanken var att skapa något som faktiskt skulle vara användbart samtidigt som det visar tekniska färdigheter jag lärt mig under kursen. Plus att jag själv behövde en bättre lösning för att hålla koll på alla mina lösenord.

---

## Syfte och Mål

### Huvudsyfte

Utveckla ett funktionellt lösenordshanteringssystem som demonstrerar:

* Mikroservice-arkitektur med separata tjänster
* Säker autentisering och datahantering
* Webbutveckling med Node.js/Express
* Databaskommunikation med MongoDB
* Testdriven utveckling och kodkvalitet

### Vad jag vill uppnå

1. **Lära mig:** Node.js, Express, MongoDB på djupet
2. **Bygga:** Ett fungerande system med flera komponenter
3. **Förstå:** Säkerhet inom webbutveckling

---

## Systemöversikt

Timelock består av tre huvudkomponenter:

* **Frontend-app:** Användargränssnitt och presentation
* **Auth-service:** Användarhantering och autentisering
* **Password-service:** Lösenordslagring och -hantering

---

## Resurser jag behöver

### Teknik

* Min laptop + Node.js, MongoDB
* Gratis verktyg: Git, Docker, diverse npm-paket, vs-code
* Google för OAuth
* Gmail för att skicka verifieringsmejl

### Tid

* **Uppskattat:** Cirka 380 timmar fördelat över kursen
* **Verklighet:** Förmodligen mer, eftersom jag lär mig allt samtidigt som jag bygger

---

## Saker som kan gå fel

### Troliga problem

* **"Det fungerade igår":** Git och backup är viktigt
* **Säkerhetshål:** Googlade mycket och läs dokumentation
* **Tidsbrist:** Prioritera kärnfunktioner först

### Mindre troliga men möjliga

* **MongoDB kraschar:** Ha en backup-plan
* **Google OAuth slutar fungera:** Ha vanlig inloggning som backup

---

## Vad jag ska lämna in

1. **Fungerande kod** som man faktiskt kan köra
2. **README-filer** som förklarar hur allt fungerar
3. **Tester** som visar att koden fungerar
4. **Dokumentation** för framtida mig (eller andra som ska förstå koden)
5. **Reflektion** över vad som gick bra/dåligt och vad jag lärt mig

---

## Avsteg från ursprungsplanen

### Saker jag ändrade under vägen

* **Lade till Docker-compose tidigare:** Visade sig vara ganska svårt än väntat men jätte användbart.
* **Fokuserade mer på säkerhet:** Insåg att det var viktigare än jag trodde mycket att läsa sig och ha koll på.
* **Mindre tid på design:** Prioriterade funktionalitet över utseende under kuserns gång det är planerat att updatera designen med en nytt design skapat i figma.

### Saker som tog längre tid än väntat

* JWT-hantering mellan services
* Få CSRF-skydd att fungera med sessions
* Docker-konfiguration (Docker compose)
* CI/CD
* Firebase alltså google inlogning att fungera.