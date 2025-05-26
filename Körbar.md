# Körbar version av Timelock

## Publikt tillgänglig applikation

**URL:** https://timelock.se

Applikationen är live och fullt funktionell på ovanstående adress. Alla funktioner som beskrivs i dokumentationen är tillgängliga för testning.

---

## Kom igång

### Skapa konto

Du kan komma igång på två sätt:

1. **Registrera nytt konto:** Använd registreringsformuläret med din e-postadress
2. **Google-inloggning:** Logga in direkt med ditt Google-konto via OAuth2

Inga fördefinierade testanvändare finns - systemet är designat för att man ska kunna registrera sig själv och utforska funktionaliteten.

---

## Funktioner att testa

### Grundfunktioner

1. **Registrering:** Skapa nytt konto via registreringsformuläret
2. **Inloggning:** Logga in med ditt nyregistrerade konto
3. **Google OAuth:** Alternativ inloggning med Google-konto
4. **Lösenordshantering:** Skapa, visa, redigera och ta bort sparade lösenord

### Avancerade funktioner

1. **Lösenordsgenerator:** Generera säkra, slumpmässiga lösenord
2. **Glömt lösenord:** Testa återställningsfunktionen (mejl skickas till din registrerade adress)
3. **Verifieringskoder:** E-postverifiering vid känsliga operationer
4. **Feedback:** Skicka feedback via kontaktformuläret
5. **Lösenordshistorik:** Se tidigare versioner av sparade lösenord när du redigerar dem

---

## Teknisk information

### Deployment

* **Hosting:** HostUp
* **Databas:** MongoDB
* **E-posttjänst:** Gmail SMTP för verifieringsmejl och lösenordsåterställning
* **SSL:** Aktiverat via TailScale
* **Mellan Man:** Mellan servern och hostup

### Arkitektur i produktion

![image.png](uploads/d6791e915dd1c6bebfd1b9afc06f3376/image.png){width=415 height=276}

Alla services körs i separata Docker-containers med cloadflare enga fuuntioner for reverse proxy.

---

## Tips för testning

1. **Använd riktig e-post:** För att testa verifieringsfunktioner och lösenordsåterställning
2. **Prova båda inloggningsmethoderna:** Både formulärregistrering och Google OAuth
3. **Testa lösenordsgeneratorn:** För att se hur säkra lösenord skapas automatiskt
4. **Skapa flera lösenordsinlägg:** För att testa CRUD-funktionaliteten
5. **Redigera lösenord:** För att se historikfunktionen i aktion