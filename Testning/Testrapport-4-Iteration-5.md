---
title: Testrapport 4 - Iteration 5
---
## **Test Traceability Matrix**

| Testfall | UC1 | UC2 |
|----------|----:|-----|
| [TC1.1 – Registreringssida visas](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc11--registreringssida-visas) | 1/OK | \- |
| [TC1.2 – Google-login](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc12--registrera-med-google) | 1/OK | \- |
| [TC1.3 – Misslyckad login med endast lösenord](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc13--misslyckad-login-med-endast-l%C3%B6senord) | 1/OK | \- |
| [TC1.4 – Tomma registerfält](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc14--hantering-av-tomma-registerf%C3%A4lt) | 1/OK | 1/OK |
| [TC1.5 – Login-sida visas](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc15--visning-av-login-sida) | 1/OK | 1/OK |
| [TC1.6 – Fel lösenord](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc16--fel-l%C3%B6senord) | 1/OK | \- |
| [TC1.7 – Fel data → 401](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc17--felaktiga-login-data-ger-401) | 1/OK | 1/OK |
| [TC1.8 – Register-formulär visas](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc17--felaktiga-login-data-ger-401) | 1/OK | \- |
| [TC2.1 – Dashboard renderas (form)](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc21--dashboard-renderas-med-formul%C3%A4r-login) | 1/OK | \- |
| [TC2.2 – Dashboard renderas (Google)](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc22--dashboard-renderas-med-google-login) | 1/OK | \- |
| [TC2.3 – Obehörig åtkomst → redirect](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc23-redirect-fr%C3%A5n-dashboard-utan-login) | 1/OK | \- |
| [TC3.1 – Säker kod genereras](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc31-generering-av-s%C3%A4ker-kod) | 1/OK | \- |
| [TC3.2 – E-post skickas (mock)](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc32--utskicksfunktion-av-verifieringskod) | 1/OK | \- |
| TC3.3 – Kod lagras i databasen | \- | \- |
| [TC4.1 – Timeout](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc41--timeout) | 1/OK | \- |
| [TC4.2 – Återvända till inloggningssidan om man inte är inloggad](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc42--%C3%A5terv%C3%A4nda-till-inloggningssidan-om-man-inte-%C3%A4r-inloggad) | 1/OK | \- |
| [TC4.3 – Felfeedback](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc43--felfeedback) | 1/OK | \- |
| [TC4.4 – Kodförsök](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc44--kodf%C3%B6rs%C3%B6k) | 1/NA | \- |
| [TC5.1 – Generera nytt lösenord](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc51--generera-nytt-l%C3%B6senord) | 1/OK | \- |
| [TC5.2 – Spara lösenord i vault](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc52--spara-l%C3%B6senord-i-vault) | 1/OK | \- |

## Manual Test Coverage

| **Test** | **RegisterView** | **GoogleLogin** | **Auth** | **Session** | **Dashboard** |
|----------|------------------|-----------------|----------|-------------|---------------|
| **TC1.1 – Registreringssida visas** | OK |  |  |  |  |
| **TC1.2 – Google-login** |  | OK | OK | OK | OK |
| **TC1.3 – Misslyckad login med endast lösenord** | OK |  | OK | OK |  |
| **TC1.4 – Tomma registerfält** | OK |  | OK |  |  |
| **TC1.5 – Login-sida visas** | OK |  |  |  |  |
| **TC1.6 – Fel lösenord** | OK |  | OK | OK |  |
| **TC1.7 – Fel data → 401** | OK |  | OK | OK |  |
| **TC1.8 – Register-formulär visas** | OK |  |  |  |  |
| **TC2.1 – Dashboard renderas (form)** |  |  | OK | OK | OK |
| **TC2.2 – Dashboard renderas (Google)** |  | OK | OK | OK | OK |
| **TC2.3 – Obehörig åtkomst → redirect** |  |  | OK | OK | OK |
| **TC3.1 – Säker kod genereras** |  |  | OK |  |  |
| **TC3.2 – E-post skickas (mock)** |  |  | OK |  |  |
| **TC3.3 – Kod lagras i databasen** |  |  | OK |  |  |
| **TC4.1 – Timeout** |  |  | OK | OK |  |
| **TC4.2 – Återvända till inloggningssidan** |  |  | OK |  |  |
| **TC4.3 – Felfeedback** | OK | OK | OK | OK |  |
| **TC4.4 – Kodförsök** |  |  |  |  |  |
| **TC5.1 – Generera nytt lösenord** |  |  |  |  | OK |
| **TC5.2 – Spara lösenord i vault** |  |  |  |  | OK |

## Automatiserade tester

| Test | Fil | Resultat | Beskrivning |
|------|-----|----------|-------------|
| TC1.4 – Tomma fält i register | `registerEmpty.test.js` | :x: | Felmeddelande vid tomma inmatningar |
| TC1.5 – Login-sida visas | `loginPage.test.js` | :x: | Testar GET `/login` |
| TC1.6 – Fel lösenord | `loginWrongPassword.test.js` | :x: | Felmeddelande visas |
| TC1.7 – Felaktig data → 401 | `login.test.js` | :x: | Autentisering misslyckas |
| TC1.8 – Register-sida visas | `registerPage.test.js` | :x: | GET `/register` visar formulär |
| TC2.1 – Dashboard (form) | `dashboard.test.js` | :x: | E-post-login renderar rätt dashboard |
| TC2.2 – Dashboard (Google) | `dashboard.test.js` | :x: | Google-login renderar rätt dashboard |
| TC3.1 – Säker kod genereras | `generateCode.test.js` | :x: | Koden är 6 tecken lång |
| TC3.2 – E-post skickas (mock) | `emailService.test.js` | :x: | Mock av nodemailer |
| TC3.3 – Kod lagras i databasen | `verificationCodeSchema.test.js` | :x: | Schema sparar korrekt data |

## **Tidsplan**

| Aktivitet | Uppskattad tid | Faktisk tid |
|-----------|----------------|-------------|
| Manuella tester | 2h | 30min |
| Automatiska tester | 2h | 0min |

