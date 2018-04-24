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
