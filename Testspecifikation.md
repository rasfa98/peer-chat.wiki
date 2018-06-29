# Testplan

Klient-sidan testas genom explorativ/manuella tester då applikationen bygger på Peer2Peer samt att användare är inloggade, vilket är svårt att automatisera. Server-sidan testas genom automatiserade unit-tester med hjälp av testverktyget Mocha. Hela systemet testas sedan genom användartester.

**För att starta de automatiserade testerna gör följande:**

1. Installera mocha `$ npm install mocha -g`
2. Navigera till mappens root `$ cd /xxx/xxx/rf222fu-projekt`
3. Starta testerna `$ npm test`

_De automatiserade testerna på server-sidan startas/körs och resultaten visas i ditt terminal-fönster._

# Test-suits

**Inloggning**

- Inloggning med korrekta uppgifter
- Inloggning med felaktig e-postadress
- Inloggning med felaktigt lösenord
- Inloggning via Google
- Inloggning via Facebook
- Logga ut en användare som är inloggad

**Registrering**

- Registrering av en användare som inte finns i systemet
- Registrering av en användare som redan finns i systemet
- Registrering med två lösenord som inte matchar
- Registrering med ogiltigt format för e-postadress

**Peer2Peer**
 
- Starta ett videosamtal
- Starta ett röstsamtal
- Starta ett röst/videosamtal medan ett annat pågår
- Avsluta ett pågående samtal
- Avbryt ett inkommande samtal
- Acceptera ett inkommande samtal
- Lämna/uppdatera webbsidan medan ett samtal pågår
- Avbryt ett samtal innan mottagaren har svarat
- Stäng av kameran
- Stäng av mikrofonen
- Inkommande samtal med ljud avstängt
- Inkommande samtal med ljud påslaget

**Textkommunikation**

- Starta en textkonversation med en användare
- Svara en annan användare
- Starta en ny textkonversation då en annan pågår
- Testa skydd mot XSS-attacker
- Lämna/uppdatera webbsidan då en textkonversation har påbörjats
- Skicka emojis till en annan användare

**Vänner**

- Sök efter en användare som inte finns i systemet
- Sök efter en användare genom att använda namn
- Sök efter en användare genom att använda e-postadress
- Skicka en vänförfrågan till en användare som inte finns i en användares vän lista
- Skicka en vänförfrågan till en användare som finns i en användares vän lista
- Acceptera en vänförfrågan
- Tacka nej till en vänförfrågan
- Visa en användares vänförfrågningar
- Ta bort en vän

**Status**

- Ändra status

**Notifikationer**

- Notifikationer vid nya meddelanden
- Notifikationer vid nya vänförfrågningar

# Manuella tester

## 1.1 Inloggning med korrekta uppgifter

### Krav

2.6 - Inloggning

### Förutsättningar

Att det finns ett konto som är registrerat med e-postadressen **test@test.se** och lösenordet **test**.

### Testdata

E-postadress: **test@test.se**

Lösenord: **test**

### Steg

1. Navigera till https://rasmusfalk.se
2. Skriv in e-postadress i fältet **Email**
3. Skriv in lösenord i fältet **Password**
4. Tryck på **Login** knappen

### Förväntat resultat

Användaren skickas vidare till chatt-sidan.

## 1.2 Inloggning med felaktig e-postadress

### Krav

2.6 - Inloggning

### Förutsättningar

Att det inte finns ett konto som är registrerat med e-postadressen **fel@fel.se**

### Testdata

E-postadress: **fel@fel.se**

Lösenord: **test**

### Steg

1. Navigera till https://rasmusfalk.se
2. Skriv in e-postadress i fältet **Email**
3. Skriv in lösenord i fältet **Password**
4. Tryck på **Login** knappen

### Förväntat resultat

Ett felmeddelande visas med texten ”The username or password is incorrect.” och användaren skickas inte vidare till chatt-sidan.

## 1.3 Inloggning med felaktigt lösenord

### Krav

2.6 - Inloggning

### Förutsättningar

Att det finns ett konto som är registrerat med e-postadressen **test@test.se** och lösenordet **test**.

### Testdata

E-postadress: **test@test.se**

Lösenord: **fel**

### Steg

1. Navigera till https://rasmusfalk.se
2. Skriv in e-postadress i fältet **Email**
3. Skriv in lösenord i fältet **Password**
4. Tryck på **Login** knappen

### Förväntat resultat

Ett felmeddelande visas med texten ”The username or password is incorrect.” och användaren skickas inte vidare till chatt-sidan.

## 1.4 Inloggning via Google

### Krav

2.6 - Inloggning

### Förutsättningar

Att användaren har ett Google konto.

### Testdata

-

### Steg

1. Navigera till https://rasmusfalk.se
2. Tryck på **Google** knappen

### Förväntat resultat

Användaren skickas vidare till sidan för inloggning via Google och efter lyckad inloggning så skickas användare sedan vidare till chatt-sidan.

## 1.5 Inloggning via Facebook

### Krav

2.6 - Inloggning

### Förutsättningar

Att användaren har ett Facebook konto.

### Testdata

-

### Steg

1. Navigera till https://rasmusfalk.se
2. Tryck på **Facebook** knappen

### Förväntat resultat

Användaren skickas vidare till sidan för inloggning via Facebook och efter lyckad inloggning så skickas användare sedan vidare till chatt-sidan.

## 1.6 Logga ut en användare som är inloggad

### Krav

2.6 - Inloggning

### Förutsättningar

Att användaren är inloggad.

### Testdata

-

### Steg

1. Navigera till https://rasmusfalk.se/signout
2. Navigera till https://rasmusfalk.se/chat

### Förväntat resultat

Användaren skickas vidare till sidan för inloggning både efter steg ett men även efter steg två.

## 2.1 Registrering av en användare som inte finns i systemet

### Krav

2.11 - Registrering

### Förutsättningar

Att det inte finns ett konto som är registrerat med e-postadressen **test@test.se** och lösenordet **test**.

### Testdata

Namn: **test**

E-postadress: **test@test.se**

Lösenord: **test**

Upprepa lösenord: **test**

### Steg

1. Navigera till https://rasmusfalk.se/register
2. Skriv in namn i fältet **Full name**
3. Skriv in e-postadress i fältet **Email**
4. Skriv in lösenord i fältet **Password**
5. Skriv in upprepa lösenord i fältet **Repeat password**
6. Tryck på **Register** knappen

### Förväntat resultat

Användaren skickas vidare till sidan för inloggning.

## 2.2 Registrering av en användare som redan finns i systemet

### Krav

2.11 - Registrering

### Förutsättningar

Att det finns ett konto som är registrerat med e-postadressen **test@test.se** och lösenordet **test**.

### Testdata

Namn: **test**

E-postadress: **test@test.se**

Lösenord: **test**

Upprepa lösenord: **test**

### Steg

1. Navigera till https://rasmusfalk.se/register
2. Skriv in namn i fältet **Full name**
3. Skriv in e-postadress i fältet **Email**
4. Skriv in lösenord i fältet **Password**
5. Skriv in upprepa lösenord i fältet **Repeat password**
6. Tryck på **Register** knappen

### Förväntat resultat

Ett felmeddelande med visas med texten ”A user with this email already exists, you might have signed in with Facebook/Google?” och användaren skickas inte vidare till sidan för inloggning.

## 2.3 Registrering med två lösenord som inte matchar

### Krav

2.11 - Registrering

### Förutsättningar

-

### Testdata

Namn: **test**

E-postadress: **test@test.se**

Lösenord: **test**

Upprepa lösenord: **fel**

### Steg

1. Navigera till https://rasmusfalk.se/register
2. Skriv in namn i fältet **Full name**
3. Skriv in e-postadress i fältet **Email**
4. Skriv in lösenord i fältet **Password**
5. Skriv in upprepa lösenord i fältet **Repeat password**
6. Tryck på **Register** knappen

### Förväntat resultat

Ett felmeddelande med visas med texten ”The passwords do not match!” och användaren skickas inte vidare till sidan för inloggning.

## 2.4 Registrering med ogiltigt format för e-postadress

### Krav

2.11 - Registrering

### Förutsättningar

-

### Testdata

Namn: **test**

E-postadress: **test**

Lösenord: **test**

Upprepa lösenord: **test**

### Steg

1. Navigera till https://rasmusfalk.se/register
2. Skriv in namn i fältet **Full name**
3. Skriv in e-postadress i fältet **Email**
4. Skriv in lösenord i fältet **Password**
5. Skriv in upprepa lösenord i fältet **Repeat password**
6. Tryck på **Register** knappen

### Förväntat resultat

Fältet för e-postadressen blir markerat och det visas en varning som säger att e-postadressen är felaktigt formaterad.

## 3.1 Starta ett videosamtal

### Krav

2.4 - Videosamtal

### Förutsättningar

Användaren har lagt till en vän som också är online.

### Testdata

-

### Steg

1. Tryck på din vän i listan till vänster
2. Tryck sedan på **kamera** knappen
3. Acceptera eventuella förfrågningar gällande tillgång till webbkamera samt mikrofon

### Förväntat resultat

Ett ljud för uppringning av användare startas och när mottagaren har accepterat/svarat så skickas användaren vidare till en ny sida där användarna efter ett tag kommer att kunna se/höra varandra.

## 3.2 Starta ett röstsamtal

### Krav

2.3 - Röstsamtal

### Förutsättningar

Användaren har lagt till en vän som också är online.

### Testdata

-

### Steg

1. Tryck på din vän i listan till vänster
2. Tryck sedan på **mikrofon** knappen
3. Acceptera eventuella förfrågningar gällande tillgång till mikrofon

### Förväntat resultat

Ett ljud för uppringning av användare startas och när mottagaren har accepterat/svarat så skickas användaren vidare till en ny sida där användarna efter ett tag kommer att kunna höra varandra.

## 3.3 Starta ett röst/videosamtal medan ett annat pågår

### Krav

2.10 - Peer2Peer

### Förutsättningar

Användaren måste ha ett pågående röst/videosamtal. Användaren måste även ha en till vän tillagd som också är online.

### Testdata

-

### Steg

1. Navigera till https://rasmusfalk.se/chat
2. Tryck på din andra vän som du inte pratar med
3. Tryck sedan på **kamera** eller **mikrofon** knappen

### Förväntat resultat

Det pågående samtalet avslutas och det nya samtalet kommer sedan att kunna startas.

## 3.4 Avsluta ett pågående samtal

### Krav

2.10 - Peer2Peer

### Förutsättningar

Användaren måste ha ett pågående röst/videosamtal.

### Testdata

-

### Steg

1. Tryck på knappen med **telefonen**

### Förväntat resultat

Samtalet avslutas och användaren skickas tillbaka till chatt-sidan. Kameran stängs eventuellt av om ett videosamtal pågick.

## 3.5 Avbryt ett inkommande samtal

### Krav

2.10 - Peer2Peer

### Förutsättningar

Användaren får ett inkommande samtal.

### Testdata

-

### Steg

1. Tryck på **Hang up** knappen

### Förväntat resultat

Rutan med alternativen försvinner och ringsignalen stoppas.

## 3.6 Acceptera ett inkommande samtal

### Krav

2.10 - Peer2Peer

### Förutsättningar

Användaren får ett inkommande samtal.

### Testdata

-

### Steg

1. Tryck på **Answer knappen**

### Förväntat resultat

Rutan med alternativen försvinner och ringsignalen stoppas. Användaren skickas sedan vidare till en nya sida där användarna sedan kommer att kunna se/höra varandra.

## 3.7 Lämna/uppdatera webbsidan medan ett samtal pågår

### Krav

2.10 - Peer2Peer

### Förutsättningar

Användaren har ett pågående samtal.

### Testdata

-

### Steg

1. Uppdatera webbsidan

### Förväntat resultat

Samtalet avslutas och användarna skickas tillbaka till chatt-sidan.

## 3.8 Avbryt ett samtal innan mottagaren har svarat

### Krav

2.10 - Peer2Peer

### Förutsättningar

Användaren har en vän som är online.

### Testdata

-

### Steg

1. Starta ett röst/videosamtal med en av dina vänner
2. Tryck sedan på **Cancel** knappen

### Förväntat resultat

Uppringningen avbryts för båda användarna.

## 3.9 Stäng av kameran

### Krav

2.10 - Peer2Peer

### Förutsättningar

Användaren har ett pågående samtal.

### Testdata

-

### Steg

1. Tryck på knappen med **kameran**

### Förväntat resultat

Användaren visas inte längre för mottagaren.

## 3.10 Stäng av mikrofonen

### Krav

2.10 - Peer2Peer

### Förutsättningar

Användaren har ett pågående samtal.

### Testdata

-

### Steg

1. Tryck på knappen med **mikrofonen**

### Förväntat resultat

Mottagaren hör inte längre användaren.

## 3.11 Inkommande samtal med ljud avstängt

### Krav

2.10 - Peer2Peer

### Förutsättningar

Användaren har en vän som är online.

### Testdata

-

### Steg

1. Vänta på ett inkommande samtal

### Förväntat resultat

Användaren hör ingen ringsignal.

## 3.12 Inkommande samtal med ljud påslaget

### Krav

2.10 - Peer2Peer

### Förutsättningar

Användaren har en vän som är online.

### Testdata

-

### Steg

1. Tryck på knappen med **högtalaren** längst upp till vänster
2. Vänta på ett inkommande samtal

### Förväntat resultat

Användaren hör en ringsignal.

## 4.1 Starta en textkonversation med en användare

### Krav

2.5 - Text-chatt

### Förutsättningar

Användaren har lagt till en vän som också är online.

### Testdata

Meddelande: **Detta är ett testmeddelande**

### Steg

1. Tryck på din vän i listan till vänster
2. Skriv in meddelandet i textrutan längst ned till höger
3. Tryck på **Send** knappen

### Förväntat resultat

Meddelandet skickas iväg och visas i konversationsflödet för användarna. Meddelandet som skickades iväg ska visas med vit bakgrund till höger i flödet för den som skickat iväg det, och med lila bakgrund och till vänster för mottagaren.

## 4.2 Svara en annan användare

### Krav

2.5 - Text-chatt

### Förutsättningar

Användaren måste ha fått ett textmeddelande av en annan vän.

### Testdata

Meddelande: **Detta är ett svar**

### Steg

1. Tryck på din vän i listan till vänster
2. Skriv in meddelandet i textrutan längst ned till höger
3. Tryck på **Send** knappen

### Förväntat resultat

Meddelandet skickas iväg och visas i konversationsflödet för användarna. Meddelandet som skickades iväg ska visas med vit bakgrund till höger i flödet för den som skickat iväg det, och med lila bakgrund och till vänster för mottagaren.

## 4.3 Starta en ny textkonversation då en annan pågår

### Krav

2.5 - Text-chatt

### Förutsättningar

Användaren måste ha en pågående textkonversation och en annan vän online.

### Testdata

Meddelande: **Detta är ett testmeddelande**

### Steg

1. Tryck på din andra vän som du inte skriver med
2. Skriv in meddelandet i textrutan längst ned till höger
3. Tryck på **Send** knappen

### Förväntat resultat

Meddelandet skickas iväg och visas i konversationsflödet för användarna. Meddelandet som skickades iväg ska visas med vit bakgrund till höger i flödet för den som skickat iväg det, och med lila bakgrund och till vänster för mottagaren. Den redan pågående konversationen avbryts ej.

## 4.4 Testa skydd mot XSS-attacker

### Krav

2.5 - Text-chatt

### Förutsättningar

Användaren är inloggad och befinner sig på chatt-sidan. Användaren har även lagt till en vän som också är online.

### Testdata

Meddelande: **< + meta http-equiv="refresh" content="1; url=http://lmgtfy.com/?q=validation+of+user+input" + >**

### Steg

1. Tryck på din vän i listan till vänster
2. Skriv in meddelandet i textrutan längst ned till höger
3. Tryck på **Send** knappen

### Förväntat resultat

Meddelandet skickas iväg som vanligt och användaren skickas inte vidare till någon annan sida.

## 4.5 Lämna/uppdatera webbsidan då en textkonversation har påbörjats

### Krav

2.5 - Text-chatt

### Förutsättningar

Användaren har en pågående textkonversation.

### Testdata

-

### Steg

1. Uppdatera webbsidan

### Förväntat resultat

De meddelanden som tidigare skrivits finns kvar.

## 4.6 Skicka emojis till en annan användare

### Krav

2.5 - Text-chatt

### Förutsättningar

Användaren har en pågående textkonversation.

### Testdata

Kod: **:happy:**

### Steg

1. Tryck på knappen med den glada gubben
2. Tryck på en emoji i listan
3. Skriv in koden i textfältet
3. Skicka iväg meddelandet

### Förväntat resultat

Det skickas iväg ett meddelande som innehåller två stycken emojis.

## 5.1 Sök efter en användare som inte finns i systemet

### Krav

2.7 - Vänförfrågningar

### Förutsättningar

Det finns inget konto registrerat med namn **finns ej**.

### Testdata

Söktext: **finns ej**

### Steg

1. Skriv in söktexten i fältet **Search for a user…**

### Förväntat resultat

Vänlistan byts ut mot en ny lista där texten ”No matching users…” skrivits ut.

## 5.2 Sök efter en användare genom att använda namn

### Krav

2.7 - Vänförfrågningar

### Förutsättningar

Det finns ett konto registrerat med namn **Kalle Svensson**.

### Testdata

Söktext: **Kalle Svensson**

### Steg

1. Skriv in söktexten i fältet **Search for a user…**

###Förväntat resultat

Den hittade användaren visas i listan tillsammans med en pil för att lägga till denna.

## 5.3 Sök efter en användare genom att använda e-postadress

### Krav

2.7 - Vänförfrågningar

### Förutsättningar

Det finns ett konto registrerat med e-postadressen **kalle@svensson.se**.

### Testdata

Söktext: **kalle@svensson.se**

### Steg

1. Skriv in söktexten i fältet **Search for a user…**

### Förväntat resultat

Den hittade användaren visas i listan tillsammans med en pil för att lägga till denna.

## 5.4 Skicka en vänförfrågan till en användare som inte finns i en användares vän lista

### Krav

2.7 - Vänförfrågningar

### Förutsättningar

Det finns ett konto registrerat med e-postadressen **kalle@svensson.se** och användaren har inte lagt till någon vän.

### Testdata

Söktext: **kalle@svensson.se**

### Steg

1. Skriv in söktexten i fältet **Search for a user…** 
3. Tryck på knappen bredvid användaren som hittats

### Förväntat resultat

Ett meddelande visas som indikerar att vänförfrågan har skickats iväg. När mottagaren har accepterat vänförfrågan så visas respektive användare i användarnas vänlistor.

## 5.5 Skicka en vänförfrågan till en användare som finns i en användares vän lista

### Krav

2.7 - Vänförfrågningar

### Förutsättningar

Användaren har lag till en vän med e-postadressen **kalle@svensson.se**.

### Testdata

Söktext: **kalle@svensson.se**

### Steg

1. Skriv in söktexten i fältet **Search for a user…** 
3. Tryck på knappen bredvid användaren som hittats

### Förväntat resultat

Mottagaren får ingen vänförfrågan och det visas ett meddelande som säger att användaren redan är tillagd.

## 5.6 Acceptera en vänförfrågan

### Krav

2.7 - Vänförfrågningar

### Förutsättningar

Användaren måste ha fått en vänförfrågan.

### Testdata

-

### Steg

1. Tryck på **Friend requests** knappen
2. Tryck på **pilen** bredvid användaren som visas
3. Tryck sedan på **accept**

### Förväntat resultat

Ett meddelande visas som indikerar att den nya vännen har lagts till. Användaren skickas tillbaka till vänlistan och den tillagda användaren finns med i listan.

## 5.7 Tacka nej till en vänförfrågan

### Krav

2.7 - Vänförfrågningar

### Förutsättningar

Användaren måste ha fått en vänförfrågan.

### Testdata

-

### Steg

1. Tryck på **Friend requests** knappen
2. Tryck på **pilen** bredvid användaren som visas
3. Tryck sedan på **decline**

### Förväntat resultat

Ett meddelande visas som indikerar att den nya vännen inte har lagts till. Användaren skickas tillbaka till vänlistan och den tillagda användaren finns inte med i listan.

## 5.8 Visa en användares vänförfrågningar

### Krav

2.7 - Vänförfrågningar

### Förutsättningar

Användaren måste ha fått minst en vänförfrågan.

### Testdata

-

### Steg

1. Tryck på **Friend requests** knappen

### Förväntat resultat

Användarens vänförfrågningar visas.

## 5.9 Ta bort en vän

### Krav

2.15 - Vänner

### Förutsättningar

Användaren måste ha minst en vän tillagd.

### Testdata

-

### Steg

1. Tryck på din vän i listan till vänster
2. Tryck på knappen med **soptunnan**

### Förväntat resultat

Användarna skickas tillbaka till "Welcome" meddelandet och de kan inte längre se varandra i listan till vänster. Det visas även ett meddelande som säger att användaren har tagits bort. Har man en pågående konversation med en annan användare så skickas man inte tillbaka till "Welcome" meddelandet.

## 6.1 Ändra status

### Krav

2.9 - Status

### Förutsättningar

Användaren måste ha minst en vän tillagd.

### Testdata

-

### Steg

1. Tryck på **online** texten med pilen längst upp under användarens namn
2. Ändra statusen till **away**

### Förväntat resultat

Statusfärgen för den inloggade användaren ändras från grön till gul och det samma sker för de vänner som har användaren i sin vän lista.

## 7.1 Notifikationer vid nya meddelanden

### Krav

2.8 - Notifikationer

### Förutsättningar

Användaren måste ha en pågående textkonversation.

### Testdata

-

### Steg

1. Navigera till https://rasmusfalk.se/chat
2. Vänta på ett nytt textmeddelande
3. Tryck på konversationen med cirkeln

### Förväntat resultat

När användaren får ett nytt meddelande så visas det en cirkel bredvid konversationen som meddelandet tillhör. När användaren sedan trycker på konversationen så försvinner denna. Det kommer även upp en popup ruta som försvinner av sig själv.

## 7.2 Notifikationer vid nya vänförfrågningar

### Krav

2.8 - Notifikationer

### Förutsättningar

Användaren får en vänförfrågan.

### Testdata

-

### Steg

1. Tryck på **Friend requests** knappen

### Förväntat resultat

När användaren får en ny vänförfrågan så visas det en cirkel på **Friend requests** knappen samt en popup ruta. När användaren sedan trycker på knappen så försvinner cirkeln och popup rutan försvinner av sig själv.