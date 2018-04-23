
Für die Datenmodellierung wurde erstmal gesammelt, welche Daten für das Finden von einem Stall wichtig ist. Um keine dieser Daten zu vergessen, wurden in einer Mindmap gesammelt. Diese Daten wurden aus dem Vergleich von verschiedenen Webseiten Ställen gesammelt und den im Basispass Pferdkunde erworbenen Kenntnissen ermittelt. 

![Mindmap Datenstruktur](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/MindmapHorselife.png)

## Datenformat
Das Datenformat ist JSON. JSON ist für JavaScript konzipiert und fügt sich deshalb in Node.JS gut ein.

Im zweiten Schritt wurden die aus der oben erhobenen Daten mehrere verschiedene JSON-Objekte erstellt. Alle User in diesem System bestehen aus einem Username, einer E-Mail-Adresse und einem Passwort. 

## Server
Auf dem Server werden die Daten der Reitställe und der Reiter gespeichert. Diese werden in einer Redis-Datenbank gespeichert. 

### Reitstall
![Reitstall](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/Bildschirmfoto%202018-04-21%20um%2012.56.34.png?raw=true)

### Reiter
![Datenstruktur Reiter](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/Bildschirmfoto%202018-04-21%20um%2012.56.06.png)

## Client
Auf dem Client werden die Daten für Turnier, Prüfungen und Lehrgänge gespeichert. Bei den Prüfungen muss eine bestimmte Form der Ausschreibung vorliegen, diese wird von der FN bestimmt. 