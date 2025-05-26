## Källkodsdokumentation för Timelock

### Kodstandard och arkitektur

**Mikroservicearkitektur med konsekvent struktur:**

* Alla tre services (frontend, auth-service, password-service) följer samma strukturella mönster med separata `controllers/`, `routes/`, `services/` och `config/` mappar
* Enhetlig namngivning: camelCase för JavaScript-funktioner, kebab-case för URL-endpoints
* Konsekvent användning av ESLint (Airbnb-regler) och Prettier för kodformatering

**Separation of Concerns:**

* Frontend hanterar endast presentation och användarinteraktion
* Auth-service ansvarar för användarautentisering, verifieringskoder och feedback
* Password-service hanterar säker lösenordslagring med kryptering och historik

### Kodkvalitetsprinciper som implementerats

**Undvikande av dåliga praktiker:**

* Inga globala variabler - all konfiguration hanteras via miljövariabler
* Konstanter definieras i separata config-filer istället för hårdkodning

**DRY-princip (Don't Repeat Yourself):**

* Gemensam JWT-hantering i `lib/JsonWebToken.js`
* Återanvändbar email-service för alla typer av utskick
* Centraliserad felhantering via middleware

### Säkerhetsaspekter i koden

**Autentisering och auktorisering:**

* JWT-baserad autentisering med middleware-skydd
* CSRF-skydd i frontend
* Hastighetsbegränsning för känsliga endpoints

**Datahantering:**

* Lösenordskryptering med bcrypt
* Krypterade lösenordsinlägg i password-service
* Validering av input-data på både klient- och serversida

### Testbarhet och underhållbarhet

**Teststruktur:**

* Enhetstester med Vitest för alla services
* Separata testfiler per funktionalitet
* Mock-objekt för databas- och API-anrop
* Manuela tester för vy underhållning

**Loggning och debugging:**

* Winston för applikationsloggar
* Morgan för HTTP-request-loggning
* Strukturerad felhantering med beskrivande felmeddelanden

### Framtida underhållbarhet

**Skalbarhet:**

* Mikroservice-arkitektur möjliggör oberoende skalning
* Databas-abstraktion via Mongoose för enkel databasmigrering
* Modulär frontend-struktur för enkel feature-tillägg