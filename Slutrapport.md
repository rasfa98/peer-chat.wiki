# **PeerChat**

Rasmus Falk, 2018-05-27

## Abstrakt

Rapporten beskriver utvecklingen av applikationen PeerChat som har skapats i samband med kursen 1DV430 vid Linnéuniversitetet, Kalmar. Applikationen är skapad med MEAN-stacken tillsammans med CSS-ramverket Bulma och denna rapport beskriver applikationen, syfte och mål med projektet, arbetssätt, använda tekniker samt de erfarenheter som jag fått under projektets gång. Bland annat det positiva med att testa ett nytt ramverk men även det negativa med att samtidigt utveckla en större applikation, det positiva med att utföra manuella tester kontinuerligt samt även att skapa en applikation som använder sig av Peer2Peer. Slutligen så nämner jag konsekvenserna med att vara för petig och samtidigt ändra saker som inte är planerade i en iteration. 

## Inledning och bakgrund

### Syfte och mål

Syftet med projektet var att få ökade kunskaper inom de tekniker som används för dagens chatt-applikationer samt även att utveckla en applikation genom att använda MEAN-stacken, där största del syftade på att lära sig ramverket Angular. Målet med projektet var att ha en fungerande chatt-applikation där användare kan kommunicera med sina vänner genom text, röst och video.

### Produkten

PeerChat är en chatt-applikation som gör det möjligt för användare att lägga till varandra och sedan kommunicera genom text, röst och video. Röst och videosamtal sker genom Peer2Peer och textkommunikation sker genom en websocket server. Användare har också möjlighet att ändra sin status och de kan även slå på/av ljudet för signaler vid inkommande samtal/uppringning av användare. Applikationen har även felhantering och användaren får feedback vid olika operationer och händelser, t.ex. vid vänförfrågningar, borttagning av vänner, nya meddelanden med mera.  

### Arbetssätt

Applikationen har utvecklats genom att använda en SCRUM liknande process där projektet har varit indelat i iterationer. Varje vecka så har det gjorts en analys av föregående iteration och sedan så har nästa vecka planerats. Det har även utförts manuella tester kontinuerligt och de fel som har upptäckts har sedan blivit fixade i nästkommande iteration. Varje vecka så har det också varit handledarmöten där man har fått förklara vad man gjort föregående vecka samt om man har stött på några problem. Den dokumentation som hör till projektet har skrivits in i projektets wiki och koden har versionshanterats genom tjänsten GitHub där det har gjorts regelbundna commits.

### Tekniker

_klient-sidan_

- Angular 4
- Bulma
- Socket.IO
- Ionicons
- Vanilla JavaScript
- Vanilla CSS

_Server-sidan_

- Node.js
- Express
- MongoDB
- Passport

_Testning_

- Mocha
- Chai

_Produktion_

- DigitalOcean
- Nginx
- PM2
- Let’s Encrypt

## Positiva erfarenheter

Jag publicerade min applikation väldigt tidigt vilket var bra då jag kunde utföra tester i den verkliga miljön redan från början. Jag utförde sedan tester kontinuerligt och jag hittade väldigt mycket buggar som kunde lösas tidigt, vilket bidrog till en stabilare produkt med en bättre användarupplevelse.

Jag är också glad över att jag använde Angular för detta projekt, då jag kunde lägga väldigt mycket tid på att lära mig ramverket och de kunskaper som jag fått kommer jag att kunna applicera om jag i framtiden testar nya ramverk. Jag insåg också hur kraftfullt Angular faktiskt är och hur lätt det är att skapa avancerade SPA-applikationer. Detta är verkligen en teknik som jag kommer att fortsätta jobba med i framtiden.

Jag testade även på Peer2Peer vilket var väldigt spännande. Det är en teknik som enligt mig är svårt att använda/automatisera vilket jag tycker att jag lyckades med och om jag ska göra något liknande i framtiden så vet jag hur man kan göra då jag har en fungerande applikation som använder tekniken.

Projektets dokumentation, planeringar och tider har uppdaterats regelbundet och jag har planerat nästkommande iteration i slutet av varje vecka. Detta har gjort så att mitt projekt har gått framåt då jag hela tiden har vetat vad jag ska göra och det har varit lätt att hitta viktig information i min wiki. Jag märker också nu i slutet av projektet att jag inte behöver lägga en massa tid på att strukturera min wiki och kolla igenom sprint  backlogs med mera, då jag hela tiden har uppdaterat dessa dokument.

## Negativa erfarenheter

Även då jag är glad över att jag använde Angular så märkte jag väldigt snabbt att det var svårt att samtidigt utveckla en enligt mig avancerad applikation. Att kombinera så mycket nya tekniker och skapa en bra produkt vara svårare än vad jag tänkt mig och det gjorde mig väldigt stressad. Detta eftersom det var mycket nya saker att tänka på gällande arkitektur och hur viss funktionalitet skulle implementeras. I framtiden om jag kommer att testa nya större tekniker så kommer jag istället att utveckla en simplare applikation.

Jag har följt min planering varje vecka men många gånger så har jag hittat mindre saker som jag har fixat även fast de inte funnits med i planeringen. Detta tillsammans med att jag ibland varit för petig och velat få dessa saker perfekta har lett till att oviktiga detaljer har varit klara och att mindre tid har spenderats på de delar som faktiskt varit viktiga. I framtiden så kommer jag att undvika detta genom att skriva upp saker som jag hittar och sedan planera in dessa i nästa iteration. Jag kommer också att vara mindre petig i början av ett nystartat projekt och istället fokusera på att få grunden för applikationen/systemet färdig. 

## Sammanfattning

Jag är väldigt nöjd med min produkt och den blev bättre än vad jag tänkt mig. Jag har under projektet lärt mig väldigt mycket både när det kommer till nya tekniker men även fördelarna med att planera samt hur man utvecklar en större applikation. Det har också varit kul att kunna lägga så mycket tid på att utveckla en valfri produkt och det är ett projekt som jag kommer att jobba vidare med.

Applikationen har såklart mycket saker som kan förbättras och jag har även mycket som jag vill lägga till. Bland annat möjlighet att skapa gruppsamtal, ändra sin profilinformation, dela filer med mera. Även fast applikationen inte kan jämföras med t.ex. Skype så känner jag att det är en applikation som jag skulle kunna tänka mig att använda och om jag lägger ner mer tid så skulle jag kunna tänka mig att släppa applikationen på "riktigt".

Jag är nöjd med min egen insats och jag känner att jag har lagt ner mycket tid på applikationen men även på planering/dokumentation. Även här så finns det saker som kan förbättras bland annat att i framtida projekt inte vara så petig i början av projektet och att bli bättre på att följa min planering och inte börja fixa småsaker innan grunden för applikationen är klar.

## Länkar

- [Peer2Peer](https://sv.wikipedia.org/wiki/P2P-n%C3%A4tverk)
- [Websocket](https://sv.wikipedia.org/wiki/Websocket)
- [SCRUM](https://sv.wikipedia.org/wiki/Scrum)
- [Versionshantering](https://sv.wikipedia.org/wiki/Versionshantering)
- [SPA-applikation](https://en.wikipedia.org/wiki/Single-page_application)