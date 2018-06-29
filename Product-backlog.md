|ID|Prioritet|Namn|Typ| Status| Beskrivning|Beroenden|Testfall|
|:-|:--------|:---|:--|:------|:-----------|:--------|:---|
|1.1|Hög|Projektvision|Projekt|Klart|Alla delar ska finnas med|-|-|
|1.5|Hög|Product backlog|Projekt|Klart|Lista de saker som behöver göras|-|-|
|2.1|Hög|MEAN-stack|Funktionellt|Klart|Sätt upp utvecklingsmiljön|-|-|
|2.2|Hög|Server|Funktionellt|Klart|Sätt upp en server med Express, MongoDB samt HTTPS|-|-|
|2.10|Hög|Peer2Peer|Funktionellt|Klart|Röst/video ska gå mellan webbläsarna|-|3.1 - 3.12|
|2.3|Hög|Röstsamtal|Funktionellt|Klart|Användare ska kunna prata med varandra genom röstsamtal|2.10|3.2|
|2.4|Hög|Videosamtal|Funktionellt|Klart|Användare ska kunna prata med varandra genom videosamtal|2.10|3.1|
|2.5|Hög|Text-chatt|Funktionellt|Klart|Användare ska kunna skriva med varandra|-|4.1 - 4.6|
|2.6|Hög|Inloggning|Funktionellt|Klart|Inloggning via Google, Facebook samt vår egen tjänst|-|1.1 - 1.6|
|2.7|Hög|Vänförfrågningar|Funktionellt|Klart|Användare ska kunna lägga till varandra|-|5.1 - 5.8|
|2.11|Hög|Registrering|Funktionellt|Klart|Användare ska kunna registrera sig|-|2.1 - 2.4|
|2.15|Hög|Vänner|Funktionellt|Klart|Användare ska kunna ta bort sina vänner|-|5.9|
|3.4|Hög|Unit-testning|Kvalitetskrav|Klart|Testning av de olika komponenterna|-|-|
|3.5|Hög|XSS|Kvalitetskrav|Klart|Skydd mot XSS-attacker|-|4.4|
|3.6|Hög|CSRF|Kvalitetskrav|Klart|Skydd mot CSRF-attacker|-|-|
|3.7|Hög|Manuella tester|Kvalitetskrav|Klart|Manuell testning av systemet samt vid integrering|-|-|
|3.10|Hög|Felhantering|Kvalitetskrav|Klart|Om fel inträffar så ska felmeddelanden visas|-|-|
|1.7|Medel|Testrapport|Projekt|Klart|Alla delar ska finnas med|1.8|-|
|1.8|Medel|Testspecifikation|Projekt|Klart|Alla delar ska finnas med|-|-|
|1.10|Medel|Domännamn|Projekt|Klart|Fixa ett domännamn för projektet|-|-|
|2.8|Medel|Notifikationer|Funktionellt|Klart|Användare ska få notifikationer vid händelser|-|7.1, 7.2|
|2.12|Medel|Profil-inställningar|Funktionellt|Ej påbörjat|Användare ska kunna ända sin profilinformation|2.11|-|
|2.14|Medel|Bekräftelsemail|Funktionellt|Ej påbörjat|Vid registrering ska ett bekräftelsemail skickas ut|2.11|-|
|2.16|Medel|Profilbilder|Funktionellt|Påbörjat|Användare ska få/ha en profilbild|-|-|
|3.1|Medel|GUI-Design|Kvalitetskrav|Klart|Design av applikation|-|-|
|3.3|Medel|Responsiv design|Kvalitetskrav|Påbörjat|Applikationen ska fungera vid olika skärmstorlekar|3.1|-|
|3.8|Medel|Cookie-information|Kvalitetskrav|Klart|Information gällande cookies|-|-|
|3.9|Medel|Explorativ testning|Kvalitetskrav|Klart|Fri testning av applikationen|-|-|
|3.11|Medel|Refactoring|Kvalitetskrav|Klart|Koden som skrivs ska ses över och snyggas till/förbättras|-|-|
|1.3|Låg|Risklista|Projekt|Klart|Lista de olika riskerna i projektet|-|-|
|1.6|Låg|Slutrapport|Projekt|Klart|Slutrapport för projektet (post mortem)|-|-|
|1.9|Låg|Demonstrationsfilm|Projekt|Klart|Film som visar hur applikationen fungerar|-|-|
|2.9|Låg|Status|Funktionellt|Klart|Användare ska kunna ändra sin status|-|6.1|
|2.13|Låg|Dela filer|Funktionellt|Ej påbörjat|Användare ska kunna dela bilder och videoklipp med varandra|2.10|-|
|2.17|Låg|Gruppsamtal|Funktionellt|Ej påbörjat|Användare ska kunna vara flera personer i ett samtal|2.10|-|
|2.18|Låg|Kod-snippets|Funktionellt|Ej påbörjat|Användare ska kunna skicka formaterade kod-snippets|2.5|-|
|2.19|Låg|Ljud-snippets|Funktionellt|Ej påbörjat|Användare ska kunna skicka ljud-snippets|2.5|-|
|3.2|Låg|Emojis|Kvalitetskrav|Klart|Användare ska kunna använda emojis|2.5|4.6|
|3.12|Låg|Favicon|Kvalitetskrav|Klart|Ikon för webbplatsen som visas vid sidans titel i en flik|-|-|
|3.13|Låg|Startsida|Kvalitetskrav|Klart|Startsida som beskriver applikationen med mera|-|-| 