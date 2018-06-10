Die Anwendungslogik beschreibt die konkrete Verknüpfung von Bausteinen zu einer Anwendung. Sie schreibt also die Aufrufreihenfolge der einzelnen Bausteine sowie die Parameterübergabe innerhalb der Anwendung vor.

## Server - Anwendungslogik
Die Anwendungslogik auf dem Server ist ein Matching Algorithmus. Die Logik auf dem Server überprüft als erstes, ob das Pferd überhaupt auf dem Hof gehalten werden kann, dieses hängt mit dem Geschlecht (Stute, Wallach oder Hengst), der Pferdegröße und Haltungsform. Sollte die Suche erfolgreich sein, werden danach die Wünsche des Users mit dem Angaben der Reiterhöfe Abgeglichen. 

![Formal für den Matching Algorithmus ](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/Formel_Matching.png)

Um die Minimale Boxengröße zu berechnen ist die Widerisshöhe des Pferdes wichtig.![Berechnung für die minimale Boxengröße in der Pferdehaltung[[4 Seite 39]](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/Literaturverzeichnis)](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/Minimale_Boxengröße.png?raw=true)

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

Die Anwendungslogik besteht aus zwei verschiedenen Punkte der erste Punkt besteht dem Rechner welche Kosten das Pferd monatlich kostet. 

### Kostenrechner
Die Kosten bestehen aus den Besuch beim Schmied, Stallmiete, Impfungen, Wurmkur, Zahnarzt, Reitunterricht, Futter, Zusatzfutter, Haftpflichtversicherung und Tierarzt/ Tierkrankenversichung. Dieses wird in der nun folgenden Tabelle berechnet. Die Kosten werden auf ein Jahr hochgerechnet und durch 12 Monate geteilt. 

Die Stallmiete wird monatlich fällig und sollte selbstständig eingetragen werden. Beim dem Hufschmied soll der User zwischen den drei Möglichkeiten auswuchten, beschlagen und Korrektur beschlagen auswählen. Bei Impfungen kann  zwischen Turnierpferde und Freizeitpferde unterschieden werden. Turnierpferde benötigen neben Tollwut und Tetanus  auch eine Impfung gegen Influenza. Futter wird in Raufaserfutter, Kraftfutter und Saftfutter unterteilt. Zusätzlich gibt es noch Zusatzfutter, dazu zählen sind Leckerli, Nahrungsergänzungsmittel (Zink, Eisen, Magnesium, Vitamine) und Mäsch. Reitunterricht ist ein individueller Kostenfaktor, je nach Stall und Trainer kann es zwischen 12,5 und 50 Euro pro Stunde kosten. Die Haftpflichtversichtung sollte abgeschlossen werden um die Halter bei Unfälle vor höhen Schäden zu schützen. Die Tierarztkosten sollten im Vorfeld gespart werden um teuer Rechnungen abfangen zu können. Die Pferdekrankenversicherung kann monatlich oder jährlich gezahlt werden. 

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

### Leistungsklassen- und Prüfungsrechner
Der Leistungsklassen- und Prüfungsrechner fragt erst ab, ob und welche Prüfungen vorliegen und in welche Klasse der Reiter starten will. Draus wird ermittelt welche Leistungsnachweise in welcher Form vorgelegt werden müssen. Diese können Reitabzeichen, Sachkunde Nachweise oder Turniererfolge sein. Es können aber auch Reitsport fremde Leistungen sein, wie beispielsweise ein polizeiliches Führungszeugnis oder eine Erste Hilfe Schein. Des Weiteren wird berechnet wie lange im besten Fall dauert diese Leistungen erbracht zu haben und wie hoch die Kostet dafür **ungefähr** sind.

Kurz gesagt der Leistungsklassen- und Prüfungsrechner berechnet: Aus den Angaben ich habe und ich will, den Weg, die Dauer und die Kosten.

#### Grundlagen für die Abzeichen, Pässe und die Trainerscheine
1. Zu einer Prüfung gehört immer ein Vorbereitungsworkshop und eine Prüfung. Es gibt ab dem Basispass Pferdekunde/ Reitabzeichen 6 eine Note zwischen 0 und 10, dabei ist 10 die höchst Note. Bestanden ist bei einem Durchschnittswert über 5,0. Bei den Trainerscheine gibt die Benotung des dt. Schulsystems.
2. Bei jeder Prüfung müssen die Vorleistungen vorhanden sein. Teile der Vorleistungen können während eines Lehrgangs nachgeholt werden, z. B. Longierabzeichen 5 im Trainerlehrgang C. 
3. Es gibt ein Pflichtweg bei diesem sind die anderen Prüfungen vorher pflicht oder möglichen Weg bei dieser können Leistungen übersprungen werden oder durch andere ersetzt werden. Aber einer dieser Wege muss gegangen werden.
4. Zwischenzeit: Minimaler Abstand zwischen zwei Prüfungen in Monaten
5. Die Leistungsklasse 7 ersetzt seit 2018 die Leistungsklasse 0, mit der Leistungsklasse 7 kann ein Reiter an allen Wettbewerben der Wettbewerbsordnung (WBO) UND an Klasse E der Leistungsprüfungsordnung (LPO). 
6. Jede Reitdisziplin (Dressur, Springen, Vielseitigkeit, Voltigieren und Fahren) gibt es die Klassen: 
             E = Einsteiger
             A = Anfänger
             L = Leicht
             M = Mittel
             S = Schwer 
7. Ab dem Reitabzeichen 4 einschließlich kann dieses nur Disziplin spezifisch erworben werden. Dabei steigt die Leistungsklasse nur in der eine Disziplin. 
8. Alle Prüfungen sind ein Lebenslang gültig.
9. Das Erweiterte polizeiliche Führungszeugnis darf nicht älter als 6 Monate sein. Und der Erste Hilfe Kurs nicht älter als 2 Jahre. 

![Übersicht der Prüfungen, Abzeichen, Pässe und Leistungsklassen](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/AbzeichenLeistungsklassenTrainer_ersterEntwurf.jpg)
