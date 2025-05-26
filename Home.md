# Timelock - Säker Lösenordshantering

_Ett lösenordshanteringssystem byggt med mikroservice-arkitektur_

![image.png](uploads/674c640947e5f54c94dd0c8c05c08e8d/image.png){width=456 height=231}

## Projektöversikt

Timelock är ett fullständigt lösenordshanteringssystem utvecklat som ett demonstrationsprojekt för moderna webbutvecklingstekniker. Systemet består av tre mikroservices som tillsammans skapar en säker och användarvänlig plattform för lösenordshantering.

### 🌐 Live Demo

**https://timelock.se**

Prova applikationen direkt! Registrera ett konto eller logga in med Google för att utforska alla funktioner.

---

## Vad är Timelock?

Timelock löser problemet med att säkert hantera och lagra lösenord genom att erbjuda:

* **Säker lösenordslagring** med kryptering
* **Automatisk lösenordsgenerering** för starka, unika lösenord
* **Google OAuth2-integration** för smidig inloggning
* **Lösenordshistorik** för att spåra ändringar
* **E-postverifiering** för säkra operationer

---

## Systemarkitektur

![image.png](uploads/fc77f643bcdfc0b39a91002f99526121/image.png){width=513 height=341}

---

## Teknisk Stack

* **Backend:** Node.js, Express.js
* **Frontend:** EJS-mallar, HTML5, CSS3, JavaScript
* **Databas:** MongoDB med Mongoose
* **Autentisering:** JWT, Google OAuth2, bcrypt
* **Säkerhet:** CSRF-skydd, hastighetsbegränsning
* **Deployment:** Docker, nginx, ubuntu server, hostup
* **Tester:** Vitest för enhetstester