# Anwendungslogik

## Server - Anwendungslogik
Die Anwendungslogik auf dem Server ist ein Matching Algorithmus. Die Logik auf dem Server überprüft als erstes, ob das Pferd überhaupt auf dem Hof gehalten werden kann, dieses hängt mit dem Geschlecht (Stute, Wallach oder Hengst), der Pferdegröße und Haltungsform. Sollte die Suche erfolgreich sein, werden danach die Wünsche des Users mit dem Angaben der Reiterhöfe Abgeglichen. 

![Formal für den Matching Algorithmus ](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/Formel_Matisch.png)

Um die Minimale Boxengröße zu berechnen ist die Widerisshöhe des Pferdes wichtig.![Berechnung für die minimale Boxengröße in der Pferdehaltung[[4 Seite 39]](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/Literaturverzeichnis)](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/Minimale%20Boxengröße.png)

Diese Parameter gehören verschiedenen Kategorien an: 
**Trainings- und Bewegungsmöglichkeiten**
* Reithalle
* Weide, Koppel
* Paddock
* Springplatz
* Führanlage
* Laufband
* Roundpan
* Longierhalle
* Geländestrecke/ Geländehinternisse
* Sandbahn
* Anschluss an Reitwege oder bereitbare Wege
 
**Ausstattung**
* Waschplatz 
* Putzplatz
* Solarium
* Hängerstellplätze, Parkplatze

**Sonstiges**
* Stübchen
* Reitschule / Reitunterricht
* Waschmaschine

Der Wichtigkeitsfakor kann in drei Stufen werden in Muss dieses sollte auf jeden Fall erfüllt werden, in kann wenn das gibt gut, wenn nicht schade und in "Nice to have" muss nicht wäre aber nett. 

| Wichtigkeitsfaktor | Punkte |
|--------------------|--------|
| Muss               |    3   |
| Kann               |    2   |
| Nice to Have       |    1   |


## Client - Anwendungslogik

Die Anwendungslogik besteht aus zwei verschiedenen Punkte der erste Punkt 

| Kosten                          | wöchentlich | alle 2 Wochen | monatlich | 6 Wochen | 1/4 jährlich | halb jährlich | jährlich | Gesamt |
|---------------------------------|-------------|---------------|-----------|----------|--------------|---------------|----------|--------|
| Stallmiete                      |             |               |           |          |              |               |          |        |
| Impfungen                       |             |               |           |          |              |               |          |        |
| Wurmkur                         |             |               |           |          |              |               |          |        |
| Hufe /Beschlag                  |             |               |           |          |              |               |          |        |
| Zahnarzt                        |             |               |           |          |              |               |          |        |
| Reitunterricht                  |             |               |           |          |              |               |          |        |
| Futter                          |             |               |           |          |              |               |          |        |
| Zusatzfutter                    |             |               |           |          |              |               |          |        |
| Haftplichversicherung           |             |               |           |          |              |               |          |        |
| Tierarzt/ Tierkrankenversichung |             |               |           |          |              |               |          |        |
| monatlich Gesamt                |             |               |           |          |              |               |          |        |