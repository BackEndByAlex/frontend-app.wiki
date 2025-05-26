## Ordlista för Timelock-projektet

**API (Application Programming Interface)**\
Gränssnitt som definierar hur olika mjukvarukomponenter kommunicerar med varandra. I Timelock används RESTful API:er för kommunikation mellan frontend och backend-services.

**Auth-service**\
Mikroservice i Timelock som hanterar användarautentisering, registrering, inloggning, lösenordsåterställning och feedback-funktionalitet.

**Autentisering**\
Process för att verifiera en användares identitet, vanligtvis genom användarnamn och lösenord eller andra säkra metoder som OAuth2.

**Auktorisering**\
Process som avgör vilka resurser eller funktioner en autentiserad användare har tillgång till.

**Backend**\
Serverdelen av applikationen som hanterar affärslogik, databearbetning och kommunikation med databaser. I Timelock består backend av auth-service och password-service.

**CORS (Cross-Origin Resource Sharing)**\
Säkerhetsmekanism som tillåter webbapplikationer att göra förfrågningar till andra domäner än den som serverar webbsidan.

**CSRF (Cross-Site Request Forgery)**\
Säkerhetsattack där en användare lurats att utföra oönskade handlingar på en webbapplikation där de är autentiserade. Skyddas mot med CSRF-tokens.

**Controller**\
Komponent som hanterar HTTP-förfrågningar och svar, samt koordinerar mellan routes och services i **MVC-arkitekturen**.

**Databas**\
System för lagring och organisering av data. Timelock använder MongoDB för flexibel dokumentlagring.

**Deployment**\
Process för att distribuera och installera applikationen i produktionsmiljö, genom Docker-containers.

**Endpoint**\
Specifik URL och HTTP-metod som definierar en tillgänglig API-operation, t.ex. `POST /api/v1/auth/login`.

**Express.js**\
Minimalistiskt webbramverk för Node.js som används för att bygga webbapplikationer och API:er.

**Frontend**\
Klientdelen av applikationen som användaren interagerar med, innehåller användargränssnitt och presentationslogik.

**Frontend-app**\
Mikroservice i Timelock som hanterar användargrässnittet, vyer och klientlogik för hela systemet.

**Hash**\
Envägs kryptografisk funktion som omvandlar data till en fast längd sträng, används för säker lösenordslagring.

**HTTP (HyperText Transfer Protocol)**\
Protokoll för kommunikation mellan webbklienter och servrar, grundläggande för webb-API:er.

**JWT (JSON Web Token)**\
Öppen standard för säker överföring av information mellan parter som JSON-objekt, används för autentisering i Timelock.

**Lösenordshistorik**\
Funktionalitet som sparar tidigare versioner av lösenord för att spåra ändringar och möjliggöra återställning.

**Middleware**\
Mjukvara som fungerar som mellanled mellan olika systemkomponenter, i Express.js funktioner som körs mellan request och response.

**Mikroservice**\
Arkitekturmönster där applikationen delas upp i små, oberoende services som kommunicerar via API:er.

**MongoDB**\
NoSQL-databas som lagrar data som dokument i JSON-liknande format, används i alla Timelock-services.

**Mongoose**\
Object Document Mapper (ODM) för MongoDB och Node.js som förenklar databasoperationer.

**Node.js**\
JavaScript-runtime som möjliggör server-side JavaScript-utveckling, används för alla backend-services i Timelock.

**OAuth2**\
Öppen standard för auktorisering som möjliggör säker tredjepartsautentisering, t.ex. Google-inloggning.

**Password-service**\
Mikroservice i Timelock som hanterar säker lagring, kryptering och hantering av användarnas lösenord.

**REST (Representational State Transfer)**\
Arkitekturstil för webbtjänster som använder HTTP-metoder för CRUD-operationer på resurser.

**Route**\
Definition av hur applikationen svarar på specifika client-requests till en viss endpoint.

**Salt**\
Slumpmässig data som läggs till lösenord innan hashning för att förhindra rainbow table-attacker.

**Service**\
Komponent som innehåller API-logik och hanterar kommunikation med externa system eller databaser, Timelock använder det för att komunisera med auth-service och password-service

**Session**\
Temporary lagring av användardata på servern mellan HTTP-requests för att upprätthålla användarstatus.

**Token**\
Säker sträng som representerar användarens autentisering och auktorisering, används för API-åtkomst.

**Timelock**\
Projektnamnet för hela systemet - en lösenordshanteringsapplikation byggd med mikroservice-arkitektur.

**Verifieringskod**\
Temporär, numerisk kod som skickas via e-post för att verifiera användarens identitet vid känsliga operationer.

**Validation**\
Process för att kontrollera att indata uppfyller specificerade krav och format innan bearbetning.

**Winston**\
Loggbibliotek för Node.js som möjliggör strukturerad loggning på olika nivåer och destinationer.