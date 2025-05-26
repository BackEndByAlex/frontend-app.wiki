---
title: Testrapport 5 - Iteration 6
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
| [TC4.4 – Kodförsök](https://gitlab.lnu.se/1dv613/student/aa227wr/project/-/wikis/Testning/Testspecifikation#tc44--kodf%C3%B6rs%C3%B6k) | 1/OK | \- |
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

## Testöversikt

| Test | Fil | Resultat | Beskrivning |
|------|-----|:--------:|-------------|
| emailService.spec.js | `tests/emailService.spec.js` | ✅ | Verifierar att e-posttjänsten genererar och skickar korrekta e-postmeddelanden vid begäran om verifieringskod. |
| generateCode.spec.js | `tests/generateCode.spec.js` | ✅ | Kontrollerar att kodgeneratorn skapar unika och giltiga koder med avseende på längd, teckenuppsättning och format. |
| login.spec.js | `tests/login.spec.js` | ✅ | Testar inloggningsfunktionen med både giltiga och ogiltiga användaruppgifter för att säkerställa korrekt autentisering. |
| register.spec.js | `tests/register.spec.js` | ✅ | Säkrar att registreringsflödet validerar inskickade data korrekt och skapar nya användarkonton enligt specifikation. |
| verificationCodeSchema.test.js | `tests/verificationCodeSchema.test.js` | ✅ | Validerar att schemat för verifieringskod uppfyller förväntade regler för datatyp, obligatoriska fält och format. |
| fireBaseController.spec.js | `tests/fireBaseController.spec.js` | ✅ | Testar integrationen mot Firebase genom simulering av läs- och skrivoperationer samt korrekt felhantering. |
| generatePassword.spec.js | `tests/generatePassword.spec.js` | ✅ | Kontrollerar att lösenordsgeneratorn framställer lösenord med rätt komplexitet, längd och teckenvariation. |
| pageController.spec.js | `tests/pageController.spec.js` | ✅ | Säkrar att sidkontrollern hanterar inkommande förfrågningar och routning enligt definierade regler och vyer. |
| renderDashboard.spec.js | `tests/renderDashboard.spec.js` | ✅ | Testar att dashboard-vyn renderas korrekt med förväntade komponenter och data från backend. |
| renderLogin.spec.js | `tests/renderLogin.spec.js` | ✅ | Verifierar att inloggningssidan renderas felfritt i alla avsedda användarscenarier och enhetsstorlekar. |
| getPasswordById.spec.js | `tests/getPasswordById.spec.js` | ✅ | Testar hämtning av en enskild lösenordspost baserat på unikt ID samt hantering av icke-existerande eller felaktiga ID. |
| getUserPasswords.spec.js | `tests/getUserPasswords.spec.js` | ✅ | Kontrollerar att alla lösenord som tillhör en viss användare hämtas korrekt och presenteras i rätt ordning. |
| savePassword.spec.js | `tests/savePassword.spec.js` | ✅ | Säkrar att sparfunktionaliteten för lösenord hanterar insättning och uppdatering i databasen samt felhantering. |


## **Tidsplan**

| Aktivitet | Uppskattad tid | Faktisk tid |
|-----------|----------------|-------------|
| Manuella tester | 30min | 30min |
| Automatiska tester | 5min | 2min |


![image.png](uploads/5b11d6fefa2397e10133c81a918d5c00/image.png){width=460 height=216}

![image.png](uploads/204552cda8e3e0eb4a400056a4ffa863/image.png){width=469 height=242}

![image.png](uploads/bdac96f00724795e85c0185d74e4a85b/image.png){width=474 height=251}