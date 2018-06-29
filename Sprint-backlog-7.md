**Analys av föregående iteration**

Iterationen har överlag gått bra och jag har hittat några buggar som måste fixas. Jag har implementerat en del saker så som borttagning av vänner, emojis, möjlighet att ändra status samt gjort applikationen mer responsiv och lagt till felhantering. Jag lade ner mer tid på designen än vad jag tänkt mig då så som jag tidigare gjort inte fungerade då den skulle vara responsiv. Detsamma gäller för felhanteringen, just nu har jag olika meddelanden för olika fel vid peer2peer och det fungerar rätt bra, men det finns fortfarande saker att lägga till gällande felhantering under ett pågående samtal och inte bara vid anslutning. Jag har även ett fel där man inte kan starta ett nytt samtal av motsatt typ efter ett annat, då man får ett felmeddelande. Förutom att fixa dessa buggar så kommer jag att implementera mer funktionalitet vid videosamtal så som att stänga av mikrofonen med mera, timer vid uppringning, samt även att göra en refactoring och lägga till mer feedback/felhantering i applikationen vid saker så som vänförfrågningar.

**Tidsrapport**

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|:---|:------|:-----|----------:|----------:|
|3.11 - Refactoring|Refactoring, Kommentera koden|Klart|3|2.5|
|2.3 - Röstsamtal, 2.4 - Videosamtal|Lägg till mer funktionalitet under ett samtal|Klart|5|6|
|2.10 - Peer2Peer|Lägg till uppringnings-timer|Klart|2|0.5|
|2.10 - Peer2Peer|Ta användaren till den aktiva konversationen efter avslutat samtal|Klart|2|1|
|2.10 - Peer2Peer|Fixa stream error vid nytt samtal av annan typ|Klart|3|1|
|2.7 - Vänförfrågningar|Lägg till feedback vid vänförfrågningar|Klart|1.5|1|
|2.8 - Notifikationer|Lägg till popup vid nya meddelanden/vänförfrågningar|Klart|0.5|0.5|
|3.9 - Explorativ testning|Fri testning av systemet|Klart|1|1|
|3.7 - Manuella tester|Skriv/utför manuella tester för klient-sidan|Klart|1|0.5|
|3.10 - Felhantering|Lägg till felhantering/information vid fel|Klart|5|4|
|3.1 - GUI-Design, 3.3 - Responsiv design|Gör visa delar i designen tydligare|Klart|1.5|3|
|2.3 - Röstsamtal|Fixa fel vid röstsamtal|Klart|1|1|
|2.10 - Peer2Peer|Fixa fel vid första samtalet efter servern är startad|Klart|2|1|
|2.10 - Peer2Peer|Fixa bugg med autoplay policy (Chrome)|Klart|2|3|
|-|Handledning|Klart|1|1|
|-|Planera iteration 8|Klart|1|0.5|
||| **Summa**| **32.5**|**27.5**|
||| **Tid sedan föregående iteration**||**0**|
||| **Tid totalt i projektet**||**178**|
