**Analys av föregående iteration**

Nu går det att lägga till andra användare som sedan visas i användarens kontaktlista. Man kan även välja om man vill svara vid ett inkommande samtal. Designen för login/register sidorna samt chatt-sidan och röst/videosamtal-sidan har även fått en ny design. Kameran är också bara igång när man påbörjat ett samtal men den stängs inte alltid av, vilket jag kommer att fixa i nästa iteration. Applikationen fungerar också nu även i Firefox och jag har lagt till en TURN-server så att Peer2Peer fungerar bättre. Utöver dessa saker så har jag även utfört manuella tester med fokus på Peer2Peer dvs. jag har testat röst/video samtal samt även vänförfrågningar och textkommunikation. I nästa iteration så kommer jag att göra en refactoring av koden som skrivits samt även att skriva kommentarer till denna. Jag kommer också att fixa de saker/problem som kommit upp vid de manuella testerna. Jag kommer att lägga mycket fokus på att få det som i nuläget är implementerat, att fungera så bra som möjligt innan jag lägger till ny funktionalitet så som möjlighet att skicka filer med mera.  

**Tidsrapport**

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|:---|:------|:-----|----------:|----------:|
|3.11 - Refactoring|Refactoring, Kommentera koden|Klart|5|7|
|2.8 - Notifikationer|Implementera ljud vid uppringning/mottagande av samtal|Klart|3|1|
|2.7 - Vänförfrågningar|Implementera sökning via e-postadress|Klart|1|0.5|
|2.7 - Vänförfrågningar|Implementera uppdatering av sökresultat i realtid|Klart|2.5|1.5|
|2.10 - Peer2Peer|Fixa kamera bug (kameran stängs inte alltid av efter avslutat samtal)|Ej påbörjat|1.5|-|
|2.3 - Röstsamtal, 2.4 - Videosamtal|Lägg till mer information vid inkommande samtal|Klart|1|0.5|
|2.3 - Röstsamtal, 2.4 - Videosamtal|Lägg till pop-up vid inkommande samtal|Klart|2.5|4|
|3.7 - Manuella tester|Skapa/utför manuella tester för klient-sidan|Klart|2|5|
|-|Handledning|Klart|1|1|
|-|Planera iteration 5|Klart|1|0.5|
||| **Summa**| **20.5**|**21**|
||| **Tid sedan föregående iteration**||**0**|
||| **Tid totalt i projektet**||**109**|