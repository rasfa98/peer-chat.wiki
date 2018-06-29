# PeerChat

## Bakgrund och problembeskrivning

Detta är en chatt-applikation för webbläsaren som gör det möjligt att på enkelt och smidigt sätt kommunicera med sina vänner genom text, röstsamtal och video, samtidigt som den har ett enkelt gränssnitt med moderna funktioner.      

Många av chatt-applikationerna som finns idag är svåra att förstå och tittar man på t.ex. Skype så finns det mycket funktionalitet som aldrig används och web-versionen är väldigt rörig när det kommer till gränssnittet. På många av dessa applikationer så finns det även funktioner som gör det möjligt att upptäcka nya vänner beroende på omgivningen vilket är något som gör att många undviker t.ex. Skype, och det är inget som bör finnas i en chatt-applikation.

Applikationen riktar sig till de som saknar en enkel chatt-applikation med de mest nödvändiga funktionerna. Vill man bara pratar med en kompis eller skriva till någon i familjen, då är denna applikation ett perfekt val. Du kanske inte orkar skapa ännu ett konto utan vill använda t.ex. ditt Google konto, då är denna applikation något för dig. Oavsett ålder så kommer applikationen vara lätt att förstå och den passar därför de flesta.

## Marknad

Den största konkurrenten till denna typen av applikation är Skype. Denna applikation är anpassad för alla åldrar och den har funnits länge vilket har gjort den till ett självklart val för många. Applikationen är stabil och gör det möjligt att koppla en vanlig telefon till sitt konto samtidigt som den har de mer vanliga funktionerna från en chatt-applikation. Några av nackdelarna med Skype är att du bara kan logga in med ett Microsoft-konto, du får förslag på andra vänner som du kanske inte känner och gränssnittet är rörigt eftersom individuella samtal och gruppsamtal är blandade. 

Några av de funktioner som vår applikation kommer att innehålla är inloggning via vårt eget system, Google eller Facebook. Applikationen kommer även att ha ett simpelt gränssnitt och inga extra funktioner så som rekommendationer. Det kommer även finnas möjlighet att ändra sin profil med diverse inställningar men också olika status-alternativ så som äter, sover, online, borta, stör ej eller egen. Applikationen kommer att använda en Peer2Peer arkitektur vilket innebär att webbläsare kommer att kunna ansluta direkt till varandra (istället för att kommunikationen går via en annan server) vid röst och videosamtal.    

## Tekniker

Applikationen kommer att vara skapad med MEAN-stacken tillsammans med diverse test-ramverk, APIs och moduler. Den kommer att vara skriven för plattformen NodeJS och server-sidan kommer bygga på Express, MongoDB och klient-sidan på JavaScript tillsammans med ramverket Angular. Utöver dessa tekniker så kommer även vanlig HTML att användas tillsammans med WebRTC och SocketIO. Designen kommer att skapas med CSS-ramverket Bulma blandat med egen CSS.

För att testa applikationen genom automatiska enhetstester så kommer Mocha att användas. Applikationen kommer sedan att ligga på en server via tjänsten Digital Ocean som kommer att köra Ubuntu tillsammans med olika verktyg så som Nginx samt PM2.

**Rasmus Falk, WP17**
