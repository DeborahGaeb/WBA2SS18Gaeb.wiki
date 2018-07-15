# Rest Spezifikation User

In Horselife gibt es drei verschiedene Arten von User, den [Reiter](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/07-Datenstruktur#reiter), den Trainer und den [Reitstall](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/07-Datenstruktur#reitstall). 
Es wurden aktuell für dieses Projekt nur den Reiter und den Reitstall mit einen freien Boxen und die Pferde des Reiters umgesetzt. Es wurde aus kosmetischen Gründung das Wort "user" vor dem Reitstall und dem Reiter entfernt. 

| **Ressource**                     | **Methode **| **Sematik **                                        | **Content- Type Request** | **Content- Type  Response** |
|-------------------------------|---------|-------------------------------------------------|----------------------|------------------------|
| /reiter                       | GET     | zeigt alle Reiter an                            | application/json     | application/json       |
| /reiter                       | POST    | erstellt einen Reiter                           | application/json     | application/json       |
| /reiter/:id                   | GET     | zeigt einen Reiter an                           | application/json     | application/json       |
| /reiter/:id                   | PUT     | ndert einen Reiter                              | application/json     | application/json       |
| /reiter/:id                   | DELETE  | lscht einen Reiter                              | application/json     | application/json       |
| /reiter/:id/Pferd             | GET     | zeigt alle Pferde eines Reiters an              | application/json     | application/json       |
| /reiter/:id/Pferd             | POST    | erstellt ein Pferd eines bestimmten Reiter      | application/json     | application/json       |
| /reiter/:id/Pferd/:id         | GET     | zeigt ein Pferd eines bestimmten Reiter         | application/json     | application/json       |
| /reiter/:id/Pferd/:id         | PUT     | ndert ein Pferd eines bestimmten Reiter         | application/json     | application/json       |
| /reiter/:id/Pferd/:id         | DELETE  | lscht ein Pferd eines bestimmten Reiter         | application/json     | application/json       |
| /reitstall                    | GET     | zeigt alle Reitstlle an                         | application/json     | application/json       |
| /reitstall                    | POST    | erstellt einen Reitstall                        | application/json     | application/json       |
| /reitstall/:id                | GET     | zeigt einen Reitstall an                        | application/json     | application/json       |
| /reitstall/:id                | PUT     | ndert einen Reitstall                           | application/json     | application/json       |
| /reitstall/:id                | DELETE  | lscht einen Reitstall                           | application/json     | application/json       |
| /reitstall/:id/freieBoxen     | GET     | zeigt alle freien Boxen eines Reitstalls an     | application/json     | application/json       |
| /reitstall/:id/freieBoxen     | POST    | erstellt einen freien Boxen eines Reitstalls an | application/json     | application/json       |
| /reitstall/:id/freieBoxen/:id | GET     | zeigt eine freien Boxen eines Reitstalls an     | application/json     | application/json       |
| /reitstall/:id/freieBoxen/:id | PUT     | ndert eine freien Boxen eines Reitstalls an     | application/json     | application/json       |
| /reitstall/:id/freieBoxen/:id | DELETE  | lscht eine freien Boxen eines Reitstalls an     | application/json     | application/json       |


# Veranstaltungen im Reitsport
Es gibt drei verschiedene Arten von Veranstaltungen. Es gibt Prüfungen, Turnier und Lehrgänge, diese haben verschiedene Darstellungsformen und verschiedene Aufgaben. Um diese Form dazustellt wurde eine Ressource für jede Veranstalltungsart gewählt. In diesem Projekt wurde nur die der Lehrgang für Reitstall exemplarisch umgesetzt.  

 Ressource                   | Methode | Sematik                                   | Content- Type Reqest | Content- Type  respons |
|-----------------------------|---------|-------------------------------------------|----------------------|------------------------|
| /reitstall/:id/lehrgang     | GET     | zeige alle Lehrgange eines Reitstalls      | application/json     | application/json       |
| /reitstall/:id/lehrgang     | POST    | erstellle einen Lehrgange eines Reitstalls | application/json     | application/json       |
| /reitstall/:id/lehrgang/:id | GET     | zeige einen Lehrgange eines Reitstalls     | application/json     | application/json       |
| /reitstall/:id/lehrgang/:id | PUT     | ndere einen Lehrgange eines Reitstalls     | application/json     | application/json       |
| /reitstall/:id/lehrgang/:id | DELETE  | lsche einen Lehrgange eines Reitstalls     | application/json     | application/json       |


# Matching
Hier werden die zwei Ressourcen für die Matching Ressourcen. Die Matchings sind für die Trainer suche und die Reitstallsuche. Für diese Umsetzung wurde nur das Matching der Reitstalls durchgeführt.  

**Ressource**      | **Methode** | **Sematik**                                                                           | **Content- Type (req)** | **Content- Type (res)** |
|--------------------|-------------|--------------------------------------------------------------------------------------------|-------------------------|-------------------------|
| /matchingReitstall | POST        | sucht Übereinstimmungen zwischen der Wunschausstattung eines Reitstalls und der Realität.  | application/json        | application/json        |


Zusätzlich wurde ein Ressource name Wunschstall erstellt. Diese soll nur eine POST und eine DELETE- Methode haben. Um den Matching besser starten zu können.

| Ressource        | Methode | Sematik                                     | Content- Type Reqest | Content- Type  respons |
|------------------|---------|---------------------------------------------|----------------------|------------------------|
| /wunschstall/:id | POST    | erstellt einen Wunschstall für das matching | application/json     | application/json       |
| /wunschstall/:id | DELETE  | läscht einen Wunschstall                    | application/json     | application/json       |


# HTTP-Status Codes für dieses Projekt
Die HTTP- Status Codes sollen für möglichst alle Routen genutzt werden, zusätzlich werden das Modul Morgan zusätzlich zum Loggen der Stati genutzt. Die Stati in der unterstehenden Tabelle soll genau so in den Methoden umgesetzt werden. 

|GET|PUT|POST|DELETE|
|----|----|----|-----|
|[200 ok](http://www.restapitutorial.com/httpstatuscodes.html)|[200 ok](http://www.restapitutorial.com/httpstatuscodes.html)|[200 ok](http://www.restapitutorial.com/httpstatuscodes.html)|[200 ok](http://www.restapitutorial.com/httpstatuscodes.html)|
||[201 Created](http://www.restapitutorial.com/httpstatuscodes.html)|[201 Created](http://www.restapitutorial.com/httpstatuscodes.html)||
||||[204 No Content](http://www.restapitutorial.com/httpstatuscodes.html)|
|[400 Bad Request](http://www.restapitutorial.com/httpstatuscodes.html)|[400 Bad Request](http://www.restapitutorial.com/httpstatuscodes.html)|[400 Bad Request](http://www.restapitutorial.com/httpstatuscodes.html)|[400 Bad Request](http://www.restapitutorial.com/httpstatuscodes.html)|
|[401 Unauthorized](http://www.restapitutorial.com/httpstatuscodes.html)|[401 Unauthorized](http://www.restapitutorial.com/httpstatuscodes.html)|[401 Unauthorized](http://www.restapitutorial.com/httpstatuscodes.html)|[401 Unauthorized](http://www.restapitutorial.com/httpstatuscodes.html)|
|[404 Not Found](http://www.restapitutorial.com/httpstatuscodes.html)|[404 Not Found](http://www.restapitutorial.com/httpstatuscodes.html)|[404 Not Found](http://www.restapitutorial.com/httpstatuscodes.html)|[404 Not Found](http://www.restapitutorial.com/httpstatuscodes.html) |[404 Not Found](http://www.restapitutorial.com/httpstatuscodes.html)|
||[409 Conflict](http://www.restapitutorial.com/httpstatuscodes.html)|||
| [500 Internal Server Error](http://www.restapitutorial.com/httpstatuscodes.html)| [500 Internal Server Error](http://www.restapitutorial.com/httpstatuscodes.html)| [500 Internal Server Error](http://www.restapitutorial.com/httpstatuscodes.html)| [500 Internal Server Error](http://www.restapitutorial.com/httpstatuscodes.html)