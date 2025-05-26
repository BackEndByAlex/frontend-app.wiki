**Product Backlog**

<table>
<tr>
<th>ID</th>
<th>Namn</th>
<th>Typ</th>
<th>Status</th>
<th>Beskrivning</th>
<th>Motsägelsefullt</th>
<th>Prioritet</th>
<th>Beroenden</th>
</tr>
<tr>
<td>

[1](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/1 "Node.js-miljö")
</td>
<td>Node.js-miljö</td>
<td>Projektkrav</td>
<td>klart</td>
<td>Applikationen måste köras i en servermiljö med Node.js installerat.</td>
<td>icke</td>
<td>10</td>
<td>

\-
</td>
</tr>
<tr>
<td>

[2](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/2 "Express.js installerat")
</td>
<td>Express.js installerat</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Backend använder Express för routing & logik.</td>
<td>icke</td>
<td>10</td>
<td>1</td>
</tr>
<tr>
<td>

[3](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/3 "MongoDB via Docker")
</td>
<td>MongoDB via Docker</td>
<td>Infrastrukturkrav</td>
<td>klart</td>
<td>Två separata databaser (auth-db, password-db) ska köras via Docker.</td>
<td>icke</td>
<td>8</td>
<td>1</td>
</tr>
<tr>
<td>

[4](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/4 "NGINX konfigurerad")

\`
</td>
<td>NGINX konfigurerad</td>
<td>Infrastrukturkrav</td>
<td>klart</td>
<td>En omvänd proxy måste vara konfigurerad för att dirigera trafik till Auth- och Password-servern</td>
<td>icke</td>
<td>2</td>
<td>1,2,3</td>
</tr>
<tr>
<td>

[5](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/5 "EJS-motor aktiv")
</td>
<td>EJS-motor aktiv</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Används för att server-rendera views till klienten.</td>
<td>icke</td>
<td>10</td>
<td>1, 2</td>
</tr>
<tr>
<td>

[6](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/6 "Indexsida med inloggningsknapp")
</td>
<td>Indexsida med login-knapp</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>En tydlig login-knapp ska visas på startsidan.</td>
<td>icke</td>
<td>9</td>
<td>1,2,5</td>
</tr>
<tr>
<td>

[7](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/7 "Login-sida")
</td>
<td>Login-sida</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Login-sidan ska ha formulär för e-post & lösenord.</td>
<td>icke</td>
<td>7</td>
<td>1,2,5</td>
</tr>
<tr>
<td>

[8](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/8 "Register-sida")
</td>
<td>Register-sida</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Användare ska kunna registrera sig och spara till auth-db.</td>
<td>icke</td>
<td>6</td>
<td>1,2,3,5</td>
</tr>
<tr>
<td>

[9](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/9 "Autentisering med databas")
</td>
<td>Autentisering med databas</td>
<td>Infrastrukturkrav</td>
<td>klart</td>
<td>Login måste verifieras mot auth-db.</td>
<td>icke</td>
<td>5</td>
<td>1,2,3,5,7</td>
</tr>
<tr>
<td>

[10](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/10 "Omdirigering till lösenordssida efter inloggning")
</td>
<td>Omdirigering efter login</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Efter inloggning ska användaren skickas till /dashboard.</td>
<td>icke</td>
<td>5</td>
<td>1,2,3,5,7,9</td>
</tr>
<tr>
<td>

[11](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/11 "Sessionshantering i frontend")
</td>
<td>Sessionshantering</td>
<td>Infrastrukturkrav</td>
<td>klart</td>
<td>Efter inloggning sparas JWT payload i session för skyddade vyer.</td>
<td>icke</td>
<td>8</td>
<td>1,2,3,5,7,9,10</td>
</tr>
<tr>
<td>

[12](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/12 "Dashboard-sida")
</td>
<td>Dashboard</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>En personlig dashboard visas när användaren är inloggad.</td>
<td>icke</td>
<td>8</td>
<td>1,2,3,5,7,9,10,11</td>
</tr>
<tr>
<td>

[13](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/13 "Skydd av dashboard")
</td>
<td>Skyddad dashboard</td>
<td>Kvalitetskrav</td>
<td>klart</td>
<td>Om inte inloggad redirectas man till /login.</td>
<td>icke</td>
<td>9</td>
<td>1,2,3,5,7,9,10,11,12</td>
</tr>
<tr>
<td>

[14](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/14 "Logout-funktion")
</td>
<td>Logout-funktion</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Användaren ska kunna logga ut (session ska tas bort).</td>
<td>icke</td>
<td>6</td>
<td>1,2,3,5,7,9,10,11</td>
</tr>
<tr>
<td>

[15](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/15 "Google-inloggning via Firebase")
</td>
<td>Google-inloggning via Firebase</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Inloggning via Firebase och popup ska vara möjlig.</td>
<td>Om denna parallellt existerar med manuell login och kod verifiering, kan det leda till konflikter eller oklara användarflöden antagligen.</td>
<td>10</td>
<td>1,2,15</td>
</tr>
<tr>
<td>

[16](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/16 "Användarbesök på startsidan")
</td>
<td>Användarbesök på startsidan</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Applikationen ska registrera varje gång en användare besöker hemsidan.</td>
<td>icke</td>
<td>2</td>
<td>1,2,5</td>
</tr>
<tr>
<td>

[17](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/17 "Anonym feedback på startsidan")
</td>
<td>Anonym feedback-funktion</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Användare ska kunna skicka in feedback på startsidan utan att vara inloggade</td>
<td>icke</td>
<td>2</td>
<td>1,2,5</td>
</tr>
<tr>
<td>

[18](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/18 "E-postkod för att hämta lösenord")
</td>
<td>Verifiering via mejl efter inloggning</td>
<td>Funktionellt krav (Säkerhetskrav)</td>
<td>klart</td>
<td>Efter lyckad inloggning skickas ett mejl med en kod. Denna kod krävs på dashboard-sidan för att kunna visa användarens lösenord.</td>
<td>Risk för konflikt om olika metoder för inloggning (Firebase vs egen auth) hanterar verifiering olika.</td>
<td>8</td>
<td>1,2,5,7,9,10,11,12,13,15</td>
</tr>
<tr>
<td>

[19](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/19 "Dashboard-knapp för att generera lösenord")
</td>
<td>Dashboard-knapp för att generera lösenord</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>En knapp i dashboarden ska kunna skapa ett nytt, säkert lösenord.</td>
<td>icke</td>
<td>7</td>
<td>1,2,5,11,1</td>
</tr>
<tr>
<td>

[20](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/20 "Spara lösenord i användarens vault")
</td>
<td>Spara lösenord i användarens vault</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Lösenord som genereras eller matas in ska lagras i användarens dashboard.</td>
<td>icke</td>
<td>9</td>
<td>1,2,3,5,11,12</td>
</tr>
<tr>
<td>

[21](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/21 "Inputfält för e-postkodverifiering")
</td>
<td>Inputfält för e-postkodverifiering</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Användaren ska kunna ange kod som skickats via e-post vid registrering.</td>
<td>Kan orsaka problem om kod hantering inte är korrekt implementerad mellan registrering och login.</td>
<td>8</td>
<td>1,2,5,18</td>
</tr>
<tr>
<td>

[22](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/22 "Automatisk utloggning vid inaktivitet")
</td>
<td>Automatisk utloggning av inaktiv användare</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Systemet ska logga ut användaren efter inaktivitet (t.ex. 15 minuter).</td>
<td>icke</td>
<td>6</td>
<td>1,2,3,5,11</td>
</tr>
<tr>
<td>

[23](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/23 "Glömt lösenord-hantering")
</td>
<td>Glömt lösenord-hantering</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Användaren ska kunna påbörja återställning av lösenordet via sin e-postadress.</td>
<td>Tydlig hantering av e-post, sessions och kod – kan skapa konflikt om koden inte är väll strukturerat</td>
<td>5</td>
<td>1,2,3,5,7,9,18</td>
</tr>
<tr>
<td>

[24](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/24 "Egen lösenordssida")
</td>
<td>Egen lösenordssida</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>En separat sida där användaren kan välja mellan olika altermativ</td>
<td>icke</td>
<td>7</td>
<td>1,2,5,7,20</td>
</tr>
<tr>
<td>

[25](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/25 "Historik för lösenord")
</td>
<td>Historik för lösenord</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Användaren ska kunna komma åt lösenordssida och kunna ser en historik angående lösenorden.</td>
<td>icke</td>
<td>6</td>
<td>1,2,5,7,20</td>
</tr>
<tr>
<td>

[26](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/26 "Postkodverifiering updateras")
</td>
<td>Postkodverifiering updateras</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Användaren ska kunna använda samma kod om nyckeln inte "expired"</td>
<td>

Om nyckeln inte "expired" – detta kan motsäga säkerhetsprinciper där en kod normalt är **engångsbruk**.
</td>
<td>5</td>
<td>1,2,5,7,18,21</td>
</tr>
<tr>
<td>

[27](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/27 "Säkerhet")
</td>
<td>Säkerhet</td>
<td>Icke funtionela krav</td>
<td>klart</td>
<td>Alla lösenord ska sparas hashade (bcrypt). JWT måste vara signerat med RSA.</td>
<td>icke</td>
<td>10</td>
<td>1,2,3</td>
</tr>
<tr>
<td>

[28](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/28 "Tillgänglighet")
</td>
<td>Tillgänglighet</td>
<td>Icke funtionela krav</td>
<td>klart</td>
<td>Webbsidan ska kunna användas i moderna webbläsare (Chrome, Firefox, Safari)</td>
<td>icke</td>
<td>10</td>
<td>1,2,5</td>
</tr>
<tr>
<td>

[29](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/29 "Robusthet")
</td>
<td>Robusthet</td>
<td>Icke funtionela krav</td>
<td>klart</td>
<td>Systemet ska hantera fel (t.ex. databaskrascher) utan att användaren får en vit sida.</td>
<td>icke</td>
<td>10</td>
<td>1,2,3</td>
</tr>
<tr>
<td>

[30](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/30 "Lösenordssida")
</td>
<td>Lösenord sida</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>Användaren ska kunna komma åt lösenord sidan som ska fungerar som en CRUD.</td>
<td>icke</td>
<td>10</td>
<td>1,2,3,5,12,20</td>
</tr>
<tr>
<td>

[31](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/31 "Kodstruktur")
</td>
<td>Kod struktur</td>
<td>Icke funtionela krav</td>
<td>klart</td>
<td>Kod strukturen ska vara vällstrukturerat för lätt att förstår.</td>
<td>icke</td>
<td>7</td>
<td>1,2,5</td>
</tr>
<tr>
<td>

[32](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/32 "Lint-check")
</td>
<td>Lint check</td>
<td>Icke funtionela krav</td>
<td>klart</td>
<td>alla microservices ska har gott genom lint och blivit godkända.</td>
<td>icke</td>
<td>5</td>
<td>1,2,3,5</td>
</tr>
<tr>
<td>

[33](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/issues/33 "Nedladdningsbar webbapplikation")
</td>
<td>Nedladningsbar webbapplikation</td>
<td>Funktionellt krav</td>
<td>klart</td>
<td>användaren ska kunna ladda ner webbapplikationen och använda den online.</td>
<td>icke</td>
<td>4</td>
<td>1,2,5,30</td>
</tr>
</table>

