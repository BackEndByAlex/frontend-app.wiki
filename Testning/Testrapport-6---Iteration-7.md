---
title: Testrapport 6 - Iteration 7
---
Rapporten innehåller:

* En **Test Traceability Matrix** som kopplar testfall till användarfall (UC)
* En översikt över vilka delar som täckts av **manuella tester**
* En lista över **automatiska tester**, var de finns och vad de testar
* Resultat på om testerna **godkändes eller misslyckades**
* Tidsuppskattning jämfört med faktisk tid för testningen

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

## Frontend-app

### `tests/controllers/auth/`

| Testfil | Resultat | Beskrivning |
|---------|----------|-------------|
| `formLoginController.spec.js` | :white_check_mark: | Testar traditionell login med e-post och lösenord. |
| `googleLoginController.spec.js` | :white_check_mark: | Testar Google OAuth-login och hantering av access-token. |
| `loginController.spec.js` | :white_check_mark: | Säkerställer hantering av autentiseringsflödet. |
| `logoutController.spec.js` | :white_check_mark: | Verifierar att logout rensar session och cookies. |

### `tests/controllers/feedback/`

<table>
<tr>
<th>

**`getFeedbackController.spec.js`**
</th>
<th>

:white_check_mark:
</th>
<th>

**Testar att anonym feedback kan hämtas från databasen.**
</th>
</tr>
</table>

### `tests/controllers/firebase/`

<table>
<tr>
<th>

**`fireBaseController.spec.js`**
</th>
<th>

**:white_check_mark:**
</th>
<th>

**Simulerar Firebase-funktionalitet vid inloggning.**
</th>
</tr>
</table>

### `tests/controllers/forgotPassword/`

| Testfil | Resultat | Beskrivning |
|---------|----------|-------------|
| `getForgotPasswordController.spec.js` | :white_check_mark: | Kontrollerar rendering av återställningsformulär. |
| `getResetPasswordController.spec.js` | :white_check_mark: | Testar laddning av återställningssida via kod. |
| `postForgotPasswordController.spec.js` | :white_check_mark: | Validerar att återställningsbegäran stickar en e-post om användaren har glömt sin lösenord. |
| `postResetPasswordController.spec.js` | :white_check_mark: | Säkerställer att lösenord uppdateras korrekt. |

### `tests/controllers/page/`

| Testfil | Resultat | Beskrivning |
|---------|----------|-------------|
| `checkSessionController.spec.js` | :white_check_mark: | Testar JWT-verifiering för skyddade sidor. |
| `postVerifyCodeController.spec.js` | :white_check_mark: | Kontrollerar att verifieringskoder jämförs korrekt. |
| `privacyController.spec.js` | :white_check_mark: | Testar visning av integritetspolicy. |
| `renderDashboardController.spec.js` | :white_check_mark: | Bekräftar rendering av dashboard-sidan. |
| `renderHomeController.spec.js` | :white_check_mark: | Testar startsidans renderingslogik. |
| `renderPasswordController.spec.js` | :white_check_mark: | Validerar lösenordssidan med sparade poster. |
| `renderVerifyCodePageController.spec.js` | :white_check_mark: | Testar sidan där användaren anger kod. |
| `termsController.spec.js` | :white_check_mark: | Verifierar att användarvillkor visas korrekt. |

### `tests/controllers/password/`

| Testfil | Resultat | Beskrivning |
|---------|----------|-------------|
| `deletePasswordController.spec.js` | :white_check_mark: | Testar radering av lösenord i databasen. |
| `generatePasswordController.spec.js` | :white_check_mark: | Bekräftar generering av säkra lösenord. |
| `renderPasswordDetailController.spec.js` | :white_check_mark: | Visar enskilda lösenordsdetaljer. |
| `savePasswordController.spec.js` | :white_check_mark: | Verifierar att nya lösenord sparas korrekt. |
| `updatePasswordController.spec.js` | :white_check_mark: | Testar uppdatering av befintliga lösenord. |

### `tests/controllers/register/`

| Testfil | Resultat | Beskrivning |
|---------|----------|-------------|
| `handleRegistrationController.spec.js` | :white_check_mark: | Kontrollerar hela registreringsflödet med validering och databaslagring. |
| `renderRegisterController.spec.js` | :white_check_mark: | Säkerställer att registreringsvyn visas korrekt. |


## Auth-Service

### `tests/`

| Testfil | Plats | Resultat | Beskrivning |
|---------|-------|----------|-------------|
| `emailService.spec.js` | `tests/` | :white_check_mark: | Verifierar att e-posttjänsten genererar och skickar korrekta e-postmeddelanden för verifieringskoder. |
| `generateCode.spec.js` | `tests/` | :white_check_mark: | Kontrollerar att kodgeneratorn producerar unika och giltiga koder enligt specifikation. |
| `login.spec.js` | `tests/` | :white_check_mark: | Testar inloggningsflödet med både giltiga och ogiltiga användardata. |
| `register.spec.js` | `tests/` | :white_check_mark: | Säkrar att registrering hanterar validering och skapande korrekt. |
| `verificationCodeSchema.test.js` | `tests/` | :white_check_mark: | Bekräftar att schemat för verifieringskoder har rätt datatyper och obligatoriska fält. |


## Password-Service

### `tests/`

| Testfil | Resultat | Beskrivning |
|---------|----------|-------------|
| `getPasswordById.spec.js` | :white_check_mark: | Testar hämtning av lösenord via ID. |
| `getUserPasswords.spec.js` | :white_check_mark: | Testar att alla lösenord för användaren hämtas korrekt. |
| `savePassword.spec.js` | :white_check_mark: | Säkerställer korrekt insättning och uppdatering av lösenord i databasen. |

## **Tidsplan**

| Aktivitet | Uppskattad tid | Faktisk tid |
|-----------|----------------|-------------|
| Manuella tester | 30min | 25min |
| Automatiska tester | 2min | 1min |

**Ci-pipeline Frondend-app:**

![image.png](uploads/ebfa448e68ea16c6d96f84164dfa2bff/image.png)

**Ci-pipeline auth-service:**

![image.png](uploads/68f508c934a4048e6b152db573d992f3/image.png)

**Ci-pipeline Password-service:**

![image.png](uploads/6711a6a8740322345f4203debc8ae511/image.png)