# Rest Spezifikation User

In Horselife gibt es drei verschiedene Arten von User, den [Reiter](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/07-Datenstruktur#reiter), den Trainer und den [Reitstall](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/07-Datenstruktur#reitstall). Alle drei Userarten haben verschiedene Merkmale, diese werden in Datenstruktur genauer definiert. 

| **Ressource**         | **Methode** | **Sematik**                                      | **Content- Type (req)** | **Content- Type (res)** |
|-----------------------|-------------|--------------------------------------------------|-------------------------|-------------------------|
| /user/*               | GET         | listet alle Reiter, Reitställe und Trainer auf   | text/plain              | application/json        |
| /userReiter/*         | POST        | anlegen es neuen Reiter                          | application/json        | application/json        |
| /userReitstall/*      | POST        | anlegen es neuen Reitstall                       | application/json        | application/json        |
| /userTrainer/*        | POST        | anlegen eines neuen Trainer                      | application/json        | application/json        |
| /userReiter/{id}      | GET         | zurückgeben der Information über andere Reiters  | application/json        | application/json        |
| /userReiter/{id}      | PUT         | aktualisieren eines Reiters                      | application/json        | application/json        |
| /userReiter/{id}      | DELETE      | löschen eines Reiters                            | application/json        | application/json        |
| /userReitstall/{id}   | GET         | zurückgeben der Information über Reitstall       | application/json        | application/json        |
| /userReitstall/{id}   | PUT         | aktualisieren Reitstall                          | application/json        | application/json        |
| /userReitstall/{id}   | DELETE      | löschen eines Reiters                            | application/json        | application/json        |
| /userReittrainer/{id} | GET         | zurückgeben der Informationen über einen Trainer | application/json        | application/json        |
| /userReittrainer/{id} | PUT         | aktualisieren eines Reittrainera                 | application/json        | application/json        |
| /userReittrainer/{id} | DELETE      | löschen eines Trainers                           | application/json        | application/json        |

# Veranstaltungen im Reitsport
Es gibt drei verschiedene Arten von Veranstaltungen. Es gibt Prüfungen, Turnier und Lehrgänge, diese haben verschiedene Darstellungsformen und verschiedene Aufgaben. Um diese Form dazustellt wurde eine Ressource für jede Veranstalltungsart gewählt. 

 **Ressource**                                   | **Methode** | **Sematik**                                                     | **Content- Type (req)** | **Content- Type (res)** |
|-------------------------------------------------|-------------|-----------------------------------------------------------------|-------------------------|-------------------------|
| /Veranstalltung/*                               | GET         | listet alle Veranstaltungen aus                                 | text/plain              | application/json        |
|/userReitstall/{id}/veranstalltungPrüfung/*     | POST        | anlegen einer neuen Veranstaltung (Prüfung)                     | application/json        | application/json        |
| /userReitstall/{id}/veranstalltungPrüfung/*     | POST        | anlegen einer neuen Veranstaltung (Prüfung)                     | application/json        | application/json        |
| /userReitstall/{id}/veranstalltungTurnier/*     | POST        | anlegen einer neuen Veranstaltung (Turnier)                     | application/json        | application/json        |
| /userReitstall/{id}/veranstalltungLehrgang/*    | POST        | anlegen einer neuen Veranstaltung (Lehrgang)                    | application/json        | application/json        |
| /userReitstall/{id}/veranstalltungPrüfung/{id}  | GET         | zurückgeben der Information über eine  Prüfung eines Reitstall  | application/json        | application/json        |
| /userReitstall/{id}/veranstalltungPrüfung/{id}  | POST        | aktualisieren einer Prüfung in einem Reitstalls                 | application/json        | application/json        |
| /userReitstall/{id}/veranstalltungPrüfung/{id}  | DELETE      | löschen einer Prüfung in einem Reitstalls                       | application/json        | application/json        |
| /userReitstall/{id}/veranstalltungTurnier/{id}  | GET         | zurückgeben der Information über eine  Turnier eines Reitstall  | application/json        | application/json        |
| /userReitstall/{id}/veranstalltungTurnier/{id}  | POST        | aktualisieren eines Turnier eines Reitstall                     | application/json        | application/json        |
| /userReitstall/{id}/veranstalltungTurnier/{id}  | DELETE      | löschen der eines Turnier eines Reitstall                       | application/json        | application/json        |
| /userReitstall/{id}/veranstalltungLehrgang/{id} | GET         | zurückgeben der Information über eine  Lehrgang eines Reitstall | application/json        | application/json        |
| /userReitstall/{id}/veranstalltungLehrgang/{id} | POST        | aktualisieren eines Lehrgangs in einem Reitstalls               | application/json        | application/json        |
| /userReitstall/{id}/veranstalltungLehrgang/{id} | DELETE      | löschen eines Lehrgangs in einem Reitstalls                     | application/json        | application/json        |

# Matching
Hier werden die zwei Ressourcen für die Matching Ressourcen. Die Matchings sind für die Trainer suche und die Reitstallsuche. 

**Ressource**      | **Methode** | **Sematik**                                                                                | **Content- Type (req)** | **Content- Type (res)** |
|--------------------|-------------|--------------------------------------------------------------------------------------------|-------------------------|-------------------------|
| /matchingReitstall | POST        | sucht Übereinstimmungen zwischen der Wunschausstattung eines Reitstalls und der Realität.  | application/json        | application/json        |
| /matchingTrainer   | POST        | sucht Übereinstimmungen zwischen der Wunschanforderungen eines Trainier und der Realität   | application/json        | application/json        |

# Mögliche HTTP-Status Codes für dieses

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