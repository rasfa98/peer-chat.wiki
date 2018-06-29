**Analys av föregående iteration**

Nu har jag satt upp min utvecklingsmiljö samt en server som applikationen ligger på. Detta gick väldigt bra och tog mindre tid än vad jag estimerat. Visionen och risklistan är även färdig (risklistan kommer att uppdateras under arbetet) och jag har börjat med min projektvision. Det är även möjligt att logga in till chatt-sidan genom att använda sitt Google konto och det finns sidor för "vanlig" inloggning samt registrering. Att implementera denna typen av inloggning tog mycket längre tid än vad jag estimerat. Detta eftersom jag fick mycket CORS problem eftersom klienten gjorde anropen till det Google+ API som användes. Jag löste detta genom att ändra arkitekturen för applikationen dvs. Angular används inte förrän man loggat in till chatt-sidan, vilket gör att inloggning/registrering/start sidorna är statiska och det går därför att göra API anropen utan problem (eftersom de kommer från servern och inte klienten). I den kommande iterationen så kommer jag att göra klart inloggning via vårt eget system samt även Facebook. Jag kommer sedan att sätta upp en websocket server och sedan börja implementera Peer2Peer och få vanlig text kommunikation att fungera. Jag kommer också att börja testa min applikation. 

**Tidsrapport**

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|:---|:------|:-----|----------:|----------:|
|2.11 - Registrering|Implementera registrering av användare|Klart|1|1|
|2.6 - Inloggning|Implementera inloggning via vårt eget system|Klart|1|0.5|
|2.6 - Inloggning|Implementera inloggning via Facebook|Klart|2|1.5|
|2.10 - Peer2Peer|Sätt upp en websocket-server|Klart|2|1.5|
|2.10 - Peer2Peer|Lista de användarna som är anslutna till websocket-servern|Klart|3|3| 
|2.10 - Peer2Peer|Få igång en Peer2Peer anslutning mellan användare|Klart|6|6.5|
|1.5 - Product backlog|Jobba vidare med product backlog|Klart|1|0.5|
|1.8 - Testspecifikation|Börja med testspecifikationen (testplan)|Klart|1.5|1.5|
|3.6 - CSRF|Implementera skydd mot CSRF attacker vid inloggning/registrering|Klart|1|0.5|
|3.4 - Unit-testning|Börja skriva automatiserade tester för klient-sidan|Klart|3.5|1.5|
|-|Handledning|Klart|1|1|
|-|Planera iteration 2|Klart|1|0.5|
||| **Summa**| **24**|**19.5**|
||| **Tid sedan föregående iteration**||**0**|
||| **Tid totalt i projektet**||**48**|
 