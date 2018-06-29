**Analys av föregående iteration**

Nu är det möjligt att logga in med sitt Facebook konto samt via vårt eget system. Användare kan också registrera sig. Det finns nu även en websocket-server som användare ansluts till när de loggat in, alla anslutna användare visas sedan i en lista på chatt-sidan. Det går också att skriva till en annan användare genom Peer2Peer och meddelanden loggas ut i webbläsarens konsol. Jag har också tänkt om lite gällande text-kommunikationen, då jag tidigare trott att man kunde skriva med flera användare samtidigt när man använde Peer2Peer. Jag har kommit fram till att jag endast behöver Peer2Peer vid röst/video. Text-kommunikationen kommer istället att ske genom en websocket-server som redan är implementerad. Det finns även skydd mot CSRF-attacker vid inloggning och registrering. Jag har också börjat skriva unit-tester för min applikation vilket har varit svårt då jag inte har så många komponenter, men det kommer att bli lättare ju mer min applikation utvecklas. I nästa iteration så kommer jag att implementera de olika kommunikationssätten för min applikation samt även att fortsätta med mina tester.

**Tidsrapport**

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|:---|:------|:-----|----------:|----------:|
|3.1 - GUI-Design|Skapa en design för chatt-sidan|Klart|3|2|
|2.5 - Text-chatt|Implementera text-kommunikation mellan användare|Klart|3|2|
|2.3 - Röstsamtal, 2.4 - Videosamtal|Implementera röst/videosamtal mellan användare|Klart|8|10.5|
|1.8 - Testspecifikation|Fortsätt med testspecifikationen (testplan samt test-suits|Klart|1|1|
|3.4 - Unit-testning|Skapa automatiserade unit-tester för server-sidan|Klart|2|4|
|3.7 - Manuella tester|Skapa/utför manuella tester för klient-sidan|Klart|2|0.5|
|-|Handledning|Klart|1|0.5|
|-|Planera iteration 3|Klart|1|0.5|
||| **Summa**| **21**|**21**|
||| **Tid sedan föregående iteration**||**0**|
||| **Tid totalt i projektet**||**69**|