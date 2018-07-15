In diesem Kapitel wird die Werte für den Datenstruktur und die Datenstrukturen ermittelt.

# Analyse der Daten für die Datenmodellierung
Für die Datenmodellierung wurde erstmal gesammelt, welche Daten für das finden von einem Stall wichtig ist. Um keine dieser Daten zu vergessen, wurden in einer Mindmap gesammelt. Diese Daten wurden aus dem Vergleich von verschiedenen Webseiten Ställen gesammelt und den im Basispass Pferdkunde erworbenen Kenntnissen ermittelt. 

![Mindmap Datenstruktur](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/MindmapHorselife.png)

Nachdem der Reitstall, Reiter und Reittrainer ermittelt wurden, werden nun die wichtigsten Daten für die Verschiedenen Veranstaltung ermittelt. Dabei ist zu beachten, dass bei Turnieren, bestimmte Daten und Information von der Reiterlichen Vereinigung vorgegeben werden. Um sich eine Übersicht zu verschaffen wurde das ganze in einem zweiten Mindmap erstellt. 

![Mindmap Veranstalltung](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/HorselifeVeranstalltungen.png)

# Datenformat
Bei den Datenformaten wird zwischen den zwei geläufigen JavaScript Object Notation (JSON) und Extensible Markup Language (XML) entschieden. JSON und der XML haben beide den Vorteil, das sie selbstbeschreibend und somit für den Menschen lesbar ist. Beide können mit einem HTTP- Request geholt werden, welches bei diesem Server funktioniert. 

## Extensible Markup Language (XML)
XML ist eine hierarchisch, strukturierte Auszeichnungsspache, welche Plattformunabhängig kompatibel ist. Es kann zwischen verschiedenen Sprachen und Systemen konvertiert werden. Diese sind in diesem Projekt, jedoch sehr wichtig. Ein Reitstall kann mehrere freie Boxen haben oder auch mehrer Hallen, RoundPans, Plätze und Außenanlagen haben. Auch Reiter können mehrere Pferde haben.

## JavaScript Object Notation (JSON)
JSON ist ein kompaktes Datenformat zum Austausch zwischen zwei Anwendungen. JSON ist für JavaScript konzipiert und fügt sich deshalb in Node.JS gut ein. 
JSON ist ein einfach umsetzbares Format, welches Arrays nutzen kann. Desweitern ist JSON schnell zu lesen und zu schreiben. 

## Entscheidung 
Es wurde sich für JSON entschieden, da eine JSON- Datei leichter zu lesen und schreiben, als die komplexen in diesem Projekt viele Vorteile bietet. Server und Client werden beide in NodeJS geschrieben. Dieses hat den Vorteil, beide Kompontenten in der gleichen Sprache sind und Problemlos geparst werden können. Auch das Schreiben in die Datenbank Redis funktioniert über JSON besser, genau wie die Nutzung in die Matching Algorithmen. 
 
# Erstellung der JSON- Objekte
Nachdem sich für JSON als das Format der Wahl entschieden wurde. Werden nun die Datenformate für den Reiter, den Reitstall und den Reittrainer erstellt. Neben diesen Usern, werden auch die Daten für Turniere, Prüfungen, Lehrgänge erstellt. Diese sind für das Abonnieren wichtig. 

## User
Alle User haben einen Namen, einen Username, eine E-Mail-Adresse, ein Passwort und eine Adresse. 

### Reitstall
Ein Reitstall hat verschiedene Parameter. Neben den oben genannt Parameter, eine Telefon, einen Twitter-, Instagram-, Facebooklink, ein Haltungsform, Ausstattung, und ggf. freie Boxen. 
![Reitstall](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/DatenstrukturLReitstallJSONFormat.png)

### Reiter
Ein Reiter hat eventuell ein Pferd, dieses hat ein Rasse, ein Alter, ein Geschlecht und eine Größe. 
![Datenstruktur Reiter](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/DatenstrukturReiterJSONFormat.png)

### Reittrainer
Der Reittrainer hat zusätzlich neben dem Reitstil und der Klasse bis wohin er trainiert, Turniererfahrungen und Platzierung, die Ausbildungsart und die Scheine und Zusatzqualifikationen, sowie die Unterrichtsfächer und die Arbeitskreis bestehend aus Wohnort und der Umkreis. 
![Reittrainer](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/DatenstrukturTrainerJSONFormat.png)

## Veranstaltungen 
Jede hat einen Namen, eine Adresse und einen Veranstalter. Die Veranstaltung unterscheiden sich in Prüfung, Turnier und Lehrgang. 

### Turnier 
![Turnier nach WBO und LPO](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/DatenstrukturTurnierImJSONFormat.png)

### Prüfung
![Prüfung](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/DatenstrukturPrüfungenImJSONFormat.png)

### Lehrgang 
![Lehrgang](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/DatenstrukturLehrgangJSONFormat.png)

## Ergebnis und Änderungen im System
In diesem Projekt wurden nur Reiter und der Reitstall umgesetzt. Es wurden außerdem das Pferd des Reiters und die freien Boxen in eigene JSON-Formate geschrieben. Die freien Boxen und die Pferde sollen somit eigene Ressourcen werden, dadurch soll das handeln mit im Matching-Algoritmus vereinfacht werden. Bei beim Lehrgang wurde einige Werte nicht übernommen. Dieses ist der knappen Zeit geschuldet.  
