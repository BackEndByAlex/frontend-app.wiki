**Sprint Backlog v4 – Reflektion**

> Under den senaste sprinten har jag uppdaterat verifieringskodflödet så att användaren nu får en engångskod som är giltig i 15 minuter, istället för att en ny kod genereras vid varje inloggning. Jag har också refaktorerat projektet genom att dela upp all logik i små, välavgränsade moduler: varje funktion har sin egen fil, och relaterade funktioner grupperas i gemensamma mappar. Samma struktur har införts i `services` för alla API-anrop samt separerat funktion filerna där auth och password api ligger i olika mappar. Routing har omorganiserats så att varje funktionskategori—till exempel autentisering, lösenordshantering och feedback—har en egen router-fil, och dessa är nu samlade i en huvudrouter (`pageRoutes.js`). Slutligen har jag integrerat testautomatisering i CI-pipelinen, med 4–7 enhets- och integrationstester per microservice.
>
> Även under veckan har jag skapa veckans efter iteration, updaterat product backlog, testspecifikation, risklist, arkitesturen och sist deltagit på standup och grupparbetet.

[:white_check_mark:](/Testning/Testrapport)- klart

:x: - icke klart

#### Tidsrapport

<table>
<tr>
<th align="center">Uppgift</th>
<th>Krav</th>
<th>Teststatus</th>
<th>Skattad tid</th>
<th>Verklig tid</th>
</tr>
<tr>
<td align="center">Quality assurance</td>
<td>Slutför QA (Quality assurance). Dokumentera eventuella buggar som hittas i detta läge och fixa</td>
<td>

[:white_check_mark:](/Testning/Testrapport)
</td>
<td>16</td>
<td>16</td>
</tr>
<tr>
<td>Kod refactor</td>
<td>Börjar strukturera om funktioner och mappar för lättare förståelse auth-service passowrd-service</td>
<td>

[:white_check_mark:](/Testning/Testrapport)
</td>
<td>2</td>
<td>4</td>
</tr>
<tr>
<td align="center">ny sprint backlog</td>
<td>iteration 8</td>
<td>

[:white_check_mark:](/Testning/Testrapport)
</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td align="center">product backlog</td>
<td>Kontinuera</td>
<td>

[:white_check_mark:](/Testning/Testrapport)
</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td align="center">testspecifikation</td>
<td>Färdigställa</td>
<td>

[:white_check_mark:](/Testning/Testrapport)
</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td align="center">Skapa</td>
<td>Testrapport 6 - Iteration 7</td>
<td>

[:white_check_mark:](/Testning/Testrapport)
</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td align="center">Risklist</td>
<td>Färdigställa</td>
<td>

[:white_check_mark:](/Testning/Testrapport)
</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td align="center">Arkitestur</td>
<td>Färdigställa</td>
<td>

[:white_check_mark:](/Testning/Testrapport)
</td>
<td>2</td>
<td>1</td>
</tr>
<tr>
<td align="center">Standup</td>
<td>Delta/Diskutera</td>
<td>

[:white_check_mark:](/Testning/Testrapport)
</td>
<td>2</td>
<td>4</td>
</tr>
<tr>
<td>Grupparbete Presentera</td>
<td>

* Demonstrera era projekt (färdig applikation, dokumentation) till varandra
* Planera för gruppresentationen kommande vecka
* Besvara veckans examinationsfrågor
</td>
<td>

[:white_check_mark:](/Testning/Testrapport)
</td>
<td>6</td>
<td>6</td>
</tr>
<tr>
<td>Design</td>
<td>Påbörjar, en väll utvekla designen via figma</td>
<td>

[:white_check_mark:](/Testning/Testrapport)
</td>
<td>5</td>
<td>5</td>
</tr>
<tr>
<td align="center">

</td>
<td>

</td>
<td>Summa</td>
<td>38</td>
<td>42</td>
</tr>
<tr>
<td align="center">

</td>
<td>Tid sedan föregående iteration</td>
<td>

</td>
<td>268</td>
<td>284</td>
</tr>
<tr>
<td align="center">

</td>
<td>Tid totalt i projektet</td>
<td>

</td>
<td>306</td>
<td>326</td>
</tr>
</table>

