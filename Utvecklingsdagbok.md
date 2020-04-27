2020-01-16
* Bestämt ide. Vilket blev en sida där man kan lägga upp annonser som olika användare och ge betyg på användare.
* Gjort ER diagram
  * Kommit på en många till många relation i diagrammet (kategorier)
  * Skapat tables som Ad, Users och Kategorier
  * Skapat relations tabell mellan Ads och kategorier

![ER](https://github.com/itggot-daniel-persson/storprojekt20/blob/master/ER-Diagram.png?raw=true)

2020-01-23
* Har skapat SQL databas utifrån ER-diagrammet
* Har skapat restful routes
* Har börjat koda sida med ett fungerande inloggningssystem
* Samt registrering av användare och validering av registrerings data

2020-01-30
* Har validerat input i "create ad"
* Lade till dynamiska routes för varje specifik ad. Tex "localhost:4567/ads/4" där 4 = id.

2020-02-06
* Fixat så att man kan kolla på andra användares annonser.
* Fixat så att man bara kan se ads som är publika när man besöker andra sidor.
* Samt att man kan se både publika och privata annonser när man är på ens egen användar sida.

2020-02-17
* Fixat css för startsidan och några delsidor.
* Försökt integrera ett jquery script som selectar flera element från en dropdown meny. (Detta ska användas för att välja flera kategorier)
* Fixat en helper funktion som kollar om man är inloggad på sidan.
* Lade till en betyg sammanställare som lägger ihop alla betyg en säljare har och ger ut ett snitt betyg.

2020-02-20
* Migrerade alla sql förfrågringar till model.rb enligt MVC
* Flyttade några valideringar till model.rb. (Det finns några kvar att flytta)

2020-02-27
* Tog bort post route på sökfunktionen och integrerade den i en get route. Pga för stora sökresultat för session cookies att hantera.
* Implementerade bild fuktionallitet där man kan ladda upp bilder på sitt föremål och spara den på servern i /ads_img/ mapp.
* Rensade upp lite onödig kod och kommentarer.

2020-03-05
* Lade till redigerings funktion till annonser. 
* Flyttade resten av validerings funktionerna från app.rb till model.rb.

2020-03-19
* Lade till så att man kan använda kategorier för sina ads.
* Skapade en relationstabell för kategorierna.

2020-03-26
* Fixade en bugg där en tom kategori krashade sidan när man lade till en ny annons. 
* Fixade validering när man lämnar omdömen på en annons. Tidigare har man kunnat ändra i html:en och ge ömdöme till vilken person som heslt.
* Delete fuktionen är uppdaterad så att den tar bort bilder samt tar bort ad_id i kategori relationstabellen.
* Update är också fullt fungerande nu.
* Hela CRUD är klart. Nästa gång blir det finslip.

2020-04-16
* Började att implementera yardoc dokumentation. 
* Lade till att när en sak är såld får den ett märke över sig som visar att den är såld.

2020-04-23
* Lade till så kategorin en ad har visar sig när man är inne på en specifik ad.
* Lade till en köp knapp.
* Fortsatte med yardoc impelemtation. För att yardoc skulle fungera i model.rb behövde jag lägga allt i model.rb som en modul som hette "module Model". Då kan man länka till funktioner i yardoc genom "@see Model#funktion"

2020-04-26
* Lade till funktionallitet på köp knappen. Nu kan man köpa varor och då syns det en "såld" stämpel direkt på annonsen
* Lade till en admin sida där admin kan se de senaste transaktionerna och se alla användare på sidan.
* Yardoc klart