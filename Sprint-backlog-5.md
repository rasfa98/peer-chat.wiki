**Analys av föregående iteration**

Vid inkommande samtal så kommer det nu upp en ruta oavsett vart på sidan man befinner sig, där man kan svara eller avbryta samtalet. Det finns även ljudsignaler både för den som ringer samt för den som blir uppringd. Det finns även med typ av samtal samt vem som ringer vid ett inkommande samtal. När man söker efter användare så uppdateras även resultaten i realtid och man kan också söka efter en användare genom att använda e-postadress. Det har även gjorts en refactoring på den skrivna koden samt även manuella tester. Buggen med kameran finns fortfarande kvar och det är något som jag kommer att vänta med då det inte sker särskilt ofta. I nästa iteration så kommer jag att implementera lagring av textmeddelanden samt även vissa notifikationer vid nya meddelanden, vänförfrågningar med mera. Jag kommer också att fixa lite mer med designen av de olika sidorna men också lägga till standard-profilbilder för användarna. Jag kommer göra så att det är möjligt att avbryta ett samtal när man börjat ringa och även lägga till validering vid vänförfrågningar så att man inte kan skicka till de som man redan har lagt till eller till sig själv. Som vanligt så kommer jag även att utföra de manuella tester som skrivits.

**Tidsrapport**

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|:---|:------|:-----|----------:|----------:|
|2.8 - Notifikationer|Lägg till notifikationer vid nya meddelanden samt vid vänförfrågningar|Klart|1.5|2|
|2.7 - Vänförfrågningar|Lägg till validering|Klart|1|1.5|
|2.7 - Vänförfrågningar|Fixa den långsamma laddningen av vänner efter avslutat samtal|Klart|1|3.5|
|2.5 - Text-chatt|Implementera lagring av meddelanden i databasen|Klart|2|2.5|
|3.1 - GUI-Design|Ändra design för meddelanden, vänlistan samt vänförfrågningar|Klart|3.5|5.5|
|2.10 - Peer2Peer|Göra det möjligt att avbryta ett samtal när användaren börjat ringa|Klart|4|1|
|2.16 - Profilbilder|Designa standard-profilbilder|Klart|2|0.5|
|2.16 - Profilbilder|Implementera slumpmässigt valda standard-profilbilder|Klart|5|0.5| 
|3.7 - Manuella tester|Utför manuella tester för klient-sidan|Klart|1.5|1|   
|-|Planera iteration 6|Klart|1|1|
||| **Summa**| **22.5**|**19**|
||| **Tid sedan föregående iteration**||**0**|
||| **Tid totalt i projektet**||**128**|