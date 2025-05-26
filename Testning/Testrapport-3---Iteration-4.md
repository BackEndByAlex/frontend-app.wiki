---
title: Testrapport 3 - Iteration 4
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

## Manual Test Coverage

| **Test** | **RegisterView** | **GoogleLogin** | **AuthController** | **Session** | **Dashboard** |
|----------|------------------|-----------------|--------------------|-------------|---------------|
| **TC1.1 – Registreringssida visas** | OK | NA | NA | NA | NA |
| **TC1.2 – Google-login** | NA | OK | OK | OK | OK |
| **TC1.3 – Misslyckad login med endast lösenord** | OK | NA | OK | OK | NA |
| **TC1.4 – Tomma registerfält** | OK | NA | OK | NA | NA |
| **TC1.5 – Login-sida visas** | OK | NA | NA | NA | NA |
| **TC1.6 – Fel lösenord** | OK | NA | OK | OK | NA |
| **TC1.7 – Fel data → 401** | OK | NA | OK | OK | NA |
| **TC1.8 – Register-formulär visas** | OK | NA | NA | NA | NA |
| **TC2.1 – Dashboard renderas (form)** | NA | NA | OK | OK | OK |
| **TC2.2 – Dashboard renderas (Google)** | NA | OK | OK | OK | OK |
| **TC2.3 – Obehörig åtkomst → redirect** | NA | NA | OK | OK | OK |
| **TC3.1 – Säker kod genereras** | NA | NA | OK | NA | NA |
| **TC3.2 – E-post skickas (mock)** | NA | NA | OK | NA | NA |
| **TC3.3 – Kod lagras i databasen** | NA | NA | OK | NA | NA |
| **TC4.1 – Timeout** | NA | NA | OK | OK | NA |
| **TC4.2 – Återvända till inloggningssidan** | NA | NA | OK | OK | NA |
| **TC4.3 – Felfeedback** | OK | OK | OK | OK | NA |
| **TC4.4 – Kodförsök** | NA | NA | NA | OK | NA |


## Automatiserade tester

| Test | Fil | Resultat | Beskrivning |
|------|-----|----------|-------------|
| TC1.4 – Tomma fält i register | `registerEmpty.test.js` | :white_check_mark: | Felmeddelande vid tomma inmatningar |
| TC1.5 – Login-sida visas | `loginPage.test.js` | :white_check_mark: | Testar GET `/login` |
| TC1.6 – Fel lösenord | `loginWrongPassword.test.js` | :white_check_mark: | Felmeddelande visas |
| TC1.7 – Felaktig data → 401 | `login.test.js` | :white_check_mark: | Autentisering misslyckas |
| TC1.8 – Register-sida visas | `registerPage.test.js` | :white_check_mark: | GET `/register` visar formulär |
| TC2.1 – Dashboard (form) | `dashboard.test.js` | :white_check_mark: | E-post-login renderar rätt dashboard |
| TC2.2 – Dashboard (Google) | `dashboard.test.js` | :white_check_mark: | Google-login renderar rätt dashboard |
| TC3.1 – Säker kod genereras | `generateCode.test.js` | :white_check_mark: | Koden är 6 tecken lång |
| TC3.2 – E-post skickas (mock) | `emailService.test.js` | :white_check_mark: | Mock av nodemailer |
| TC3.3 – Kod lagras i databasen | `verificationCodeSchema.test.js` | :white_check_mark: | Schema sparar korrekt data |

## **Tidsplan**

| Aktivitet | Uppskattad tid | Faktisk tid |
|-----------|----------------|-------------|
| Manuella tester | 2h | 20min |
| Automatiska tester | 2h | 10min |

Automatiskt test Check:

![image.png](uploads/6dde07577db369e3ac887dd788b96470/image.png){width="406" height="266"}

![image.png](uploads/341e81cc6db2a05e982e427f410bc6a6/image.png)