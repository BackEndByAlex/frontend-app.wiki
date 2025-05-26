---
title: Testrapport 2 - Iteration 3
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
| [TC1.7 – Fel data → 401](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc17--felaktiga-login-data-ger-401) | 1/OK | 1/NA |
| [TC1.8 – Register-formulär visas](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc17--felaktiga-login-data-ger-401) | 1/OK | \- |
| [TC2.1 – Dashboard renderas (form)](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc21--dashboard-renderas-med-formul%C3%A4r-login) | 1/OK | \- |
| [TC2.2 – Dashboard renderas (Google)](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc22--dashboard-renderas-med-google-login) | 1/OK | \- |
| [TC2.3 – Obehörig åtkomst → redirect](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc23-redirect-fr%C3%A5n-dashboard-utan-login) | 1/OK | \- |
| [TC3.1 – Säker kod genereras](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc31-generering-av-s%C3%A4ker-kod) | 1/OK | \- |
| [TC3.2 – E-post skickas (mock)](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc32--utskicksfunktion-av-verifieringskod) | 1/OK | \- |
| TC3.3 – Kod lagras i databasen | \- | \- |

## Manual Test Coverage

| Test | RegisterView | GoogleLogin | AuthController | Session | Dashboard |
|------|--------------|-------------|----------------|---------|-----------|
| TC1.1 | OK | NA | NA | NA | NA |
| TC1.2 | OK | OK | OK | OK | OK |
| TC1.3 | OK | NA | NA | OK | NA |
| TC2.3 | NA | NA | OK | OK | OK |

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
| Manuella tester | 2h | 1h |
| Automatiska tester | 2h | 2h |

Automatiskt test Check:

![image.png](uploads/6dde07577db369e3ac887dd788b96470/image.png){width="406" height="266"}

![image.png](uploads/341e81cc6db2a05e982e427f410bc6a6/image.png)