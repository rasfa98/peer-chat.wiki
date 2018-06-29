**Analys av föregående iteration**

Nu får användarna en slumpvist vald profilbild vid registrering och de får även notifikationer vid nya vänförfrågningar samt meddelanden. Jag har även fixat så att det inte längre är möjligt att lägga till sig själv eller en användare som man redan har i sin vän lista. Efter ett avslutat samtal så visas det nu en "loading-bar" tills allt har laddats in. Meddelanden lagras också i databasen och användare kan avbryta ett samtal innan mottagaren har svarat/lagt på. Jag har också jobbat med designen så att det ser mer ut som liknande chattar som man är van vid. Vid de manuella testerna så upptäckte jag lite små saker som jag rättade till i denna iterationen men en del saker kommer jag att fixa i kommande iteration. Bland annat så märkte jag att peer2peer endast fungerar i firefox, vilket jag tror beror på sättet som jag får tillgång till kameran/mikrofonen. Överlag så har iterationen gått bra och applikationen liknar och känns mer som de liknande applikationerna på marknaden. I nästa iteration så kommer jag att fixa lite buggar samt även lägga till en knapp för att logga ut men också för att ta bort tillagda vänner. Jag kommer också att lägga till en informationsruta gällande cookies på startsidan samt även göra det möjligt att ändra sin status och skicka emojis. Slutligen så kommer jag att jobba vidare med de manuella testerna och även med felhantering vid peer2Peer.

**Tidsrapport**

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|:---|:------|:-----|----------:|----------:|
|2.10 - Peer2Peer|Fixa så att applikationen fungerar i Chrome|Ej påbörjat|1.5|-|
|2.15 - Vänner|Göra det möjligt att ta bort vänner|Klart|2.5|1|
|2.9 - Status|Göra det möjligt att ändra sin status|Klart|3|1|
|3.1 - GUI-Design|Visa den inloggade användaren|Klart|2|1|
|2.6 - Inloggning|Lägg till "sign out" knapp på chatt-sidan|Klart|0.5|0.5|
|3.3 - Responsiv design|Fixa så att applikationens olika delar visas korrekt vid mindre skärmar|Klart|2|5.5|
|3.8 - Cookie-information|Lägg till informationsruta där användare accepterar cookies|Klart|1|1|
|3.2 - Emojis|Göra det möjligt att skicka emojis vid textkommunikation|Klart|3|2| 
|2.5 - Text-chatt|Fixa bug vid första meddelandet i en ny konversation|Klart|0.5|0.5|
|3.7 - Manuella tester|Skriv/utför manuella tester för klient-sidan|Klart|3|1|
|2.10 - Peer2Peer, 3.10 - Felhantering|Lägg till felhantering/information vid fel|Klart|3|7|
|-|Handledning|Klart|1|1|
|-|Planera iteration 7|Klart|1|1|
||| **Summa**| **24**|**22.5**|
||| **Tid sedan föregående iteration**||**0**|
||| **Tid totalt i projektet**||**150.5**|