# Timelock Vision

|  |  |
|--|--|
| Namn | Alexandru Antonescu |
| Användarnamn | aa227wr |
| Studieform | Campus |
| Projektnamn | TimeLock |
| Tekniker | EJS, Nginx, Node.js, Express, Docker, MongoDB, HTML/CSS |

## Bakgrund och problembeskrivning

Många användare upplever osäkerhet kring hantering av lösenord och begränsningar med traditionella lösenords hanterare, som ofta saknar tydlig historik hantering och säkra metoder för att komma åt sparade lösenord. Användarna behöver en lösning där de tryggt kan logga in med en unik kod, lagra sina lösenord säkert, samt se historik över ändringar – utan att tidigare lösenord avslöjas. Applikationen ska dessutom vara tillgänglig både på mobil och dator, vilket stärker säkerheten och ökar transparensen.

## Användar/mål-grupper

Applikationen riktar sig till tre huvudsakliga målgrupper:

Privatpersoner som vill skydda sina digitala konton och slippa oroa sig för lösenords läckor.

Företag och anställda med höga krav på intern datasäkerhet och behov av en tillförlitlig lösenordshantering.

Utvecklare och tekniskt kunniga användare som hanterar många lösenord och efterfrågar transparens, historik spårning och hög säkerhetsnivå.

## Marknad

Det finns idag flera väletablerade lösenords hanterare på marknaden, t.ex. LastPass, 1Password och Dashlane. Dessa system erbjuder:

* Bra användarvänlighet
* Krypterad lagring.
* Integration med webbläsare och appar.

Men de har också begränsningar:

* Saknar tydlig och detaljerad historik över lösenordsändringar.
* Erbjuder inte alltid transparens kring vad som lagras och vem som har åtkomst.
* I vissa fall har utvecklare eller tjänsten själva potentiell åtkomst till känslig data.

Många användare tvingas idag dokumentera lösenords ändringar manuellt, vilket kan leda till misstag, bristande spårbarhet och ökade säkerhetsrisker.

TimeLock positionerar sig som ett komplement – och förbättring – genom att sätta användaren i full kontroll.

## Baskrav/Egenskaper/Features/Unique Selling Points

TimeLock är utformad för att möta moderna säkerhetsbehov på ett sätt som andra lösenords hanterare inte gör. Applikationen fokuserar på integritet, användarkontroll och transparens. Här är de centrala funktionerna:

Säker lösenords lagring - All data lagras med end-to-end-kryptering, vilket innebär att endast användaren har tillgång till innehållet.

* Lösenorden är krypterade både vid överföring och lagring, med starka nycklar och moderna algoritmer.

Historik utan att avslöja tidigare lösenord - Varje ändring av ett lösenord registreras med tidsstämpel, så att användaren kan följa förändringar över tid.

* Tidigare lösenord visas aldrig, endast information om att ett lösenord har ändrats, när och för vilken tjänst.

Tvåfaktorsautentisering - Användaren loggar in med både ett primärt lösenord och en engångskod skickad via e-post.

* Detta skyddar användarkonton även vid läckta eller gissade lösenord.

Ingen åtkomst för utvecklare - Systemet är byggt så att inte ens utvecklaren eller driftansvarig kan dekryptera eller se användarens olagrade lösenord.

* Denna arkitektur säkerställer att användaren har fullständig kontroll över sin data.

Plattformsoberoende tillgänglighet (PWA) Applikationen utvecklas som en Progressive Web App, vilket gör den fullt fungerande både i webbläsare och som installerad app på mobil eller dator.

## Teknik

Teknikvalet för projektet jag har valt är:

- Frontend: Express med EJS för layout och gränssnitt.
- Backend: Node.js med Express för hantering av API, autentisering, lösenordshantering och historik.
- Databashantering: Två MongoDB-databaser separerade via Docker-containrar för säkerhet och modularitet.
- Server och säkerhet: Nginx som reverse proxy med HTTPS, JWT för säker autentisering, RSA-kryptering och rate-limiting.
- Mobilanpassning: Utveckling enligt PWA-standarder med HTML/CSS för responsiv design.