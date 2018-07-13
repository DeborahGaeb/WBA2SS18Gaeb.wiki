In Kapitel [3](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/03-Vergleich-und-Entscheidung-für-die-Art-verteilte-Architekturstile) und [4](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/04-Architekturstil-auf-dem-Server-und-Client) wurde sich für den Architekturstil der verteilten Anwendung und einzelnen Komponenten entschieden. Nun wird sich für den Datenbank und die Programmiersprache entschieden. 

# Programmiersprache den Dienstnutzer und Dienstgeber
Dieses Projekt wird aus einem Dienstnutzer und Dienstgeber bestehen. Für Dienstnutzer und Dienstgeber stehen die folgende zwei Programmiersprachen **C** und **Node.JS** zur Verfügung.
 
## Programmiersprache C
Die Programmiersprach C wurde 1972 von Dennis Ritchie und Bell Labs gegründet. [[3]](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/Literaturverzeichnis)
C ist für die Programmierung von Betriebssystemen wichtig. Die meisten Betriebssysteme sind in C geschrieben. 

Die Nachteile sind das eine allzu große Freiheit beim Programmieren hat dazu führen, dass schwer lesbarer Code geschrieben wird. C wird sehr hardwarenah programmiert, dass bedeutet, dass bei einem Umzug auch die Teile des Codes geändert und angepasst werden müssen. 

## Node.JS
Node.JS basiert auf JavaScript und ist für die serverseitige Entwicklung von Anwendungen nutzbar. 

Node.js bieten den Vorteil, der Server durch die Einbindung von verschiedenen Modulen gut und einfach anpassbar ist. Die benötigten Ressourcen können mit Hilfe von den generischen HTTP-Verben gut implementiert werden. Ein Server ist somit auch gut Skalierbarkeit. Da eine Ressource mehrere Repräsentationen haben könnte. 

## Entscheidung
Für den Dienstnutzer und Dienstgeber wurde für Node.JS entschieden. Node.JS lässt sich Hardwareunabhängig programmieren. Es ist gut Skalierbar und hat einfache Prüfmechanismen. Auch das Einbinden von API und Ressourcen funktioniert über Node.JS sehr gut.  


# Datenbanksprache
Um eine persistente Datenhaltung zu gewährleisten soll im Rahmen dieses Projektes eine Datenbank genutzt werden. Zur Auswahl stehen SQL, MySQL und Redis. 

## SQL 
SQL ist eine relationalen Datenbanken von Oracle. Diese Datenbank ist ideal für große Datenbestände und hat viele mächtige Feature. Die Nachteile Für commerziellen Betrieb wird eine Lizenz benötigt. Es verbraucht sehr viel Ram. Auch passt SQL nicht zum Architekturstil, da dieser eine RESTful ist.

## MySQL
MySQL ist eines der weltweit relationalen Datenbankverwaltungssysteme. 
Die Vorteile ist schlank und verbraucht kaum RAM. MySQL ist leicht zu installieren, läuft stabil und hat einen guten Support. Die Nachteile sind, dass es nicht alle Feature wie Orcale hat. Der Objektbasierte passt nicht zum Architekturstil.

## Redis
Die Redis ist eine NoSQL Datenbank. Redis ist aktuell ein der Besten Key Value Datenbanksysteme auf dem aktuellen Markt. Durch mehrere Zehntausend Schreibvorgänge pro Sekunde können vielen Daten gut und schnell verarbeitet werden. Ein weiterer Vorteil ist Redis ist einfach in implementieren und passt sich gut der REST Architektur an. 


## Ergebnis
Für die sicher und persistente Datenhaltung wird REDIS genutzt, da mehrere Zehntausend Schreibvorgänge pro Sekunde möglich sind und dies ebenfalls die Skalierbarkeit des Servers garantiert. 

# Programmiersprache Präsentationslogik
Die Präsentationslogik wird als Webseite festgelegt, daher ist die einfachste Variante die Nutzung von HTML bzw. (EJS), CSS und JavaScript. 
In Kapitel [3](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/03-Vergleich-und-Entscheidung-für-die-Art-verteilte-Architekturstile) und [4](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/04-Architekturstil-auf-dem-Server-und-Client) wurde sich für den Architekturstil der verteilten Anwendung und einzelnen Komponenten entschieden. Nun wird sich für den Datenbank und die Programmiersprache entschieden. 

# Programmiersprache den Dienstnutzer und Dienstgeber
Dieses Projekt wird aus einem Dienstnutzer und Dienstgeber bestehen. Für Dienstnutzer und Dienstgeber stehen die folgende zwei Programmiersprachen **C** und **Node.JS** zur Verfügung.
 
## Programmiersprache C
Die Programmiersprach C wurde 1972 von Dennis Ritchie und Bell Labs gegründet. [[3]](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/Literaturverzeichnis)
C ist für die Programmierung von Betriebssystemen wichtig. Die meisten Betriebssysteme sind in C geschrieben. 

Die Nachteile sind das eine allzu große Freiheit beim Programmieren hat dazu führen, dass schwer lesbarer Code geschrieben wird. C wird sehr hardwarenah programmiert, dass bedeutet, dass bei einem Umzug auch die Teile des Codes geändert und angepasst werden müssen. 

## Node.JS
Node.JS basiert auf JavaScript und ist für die serverseitige Entwicklung von Anwendungen nutzbar. 

Node.js bieten den Vorteil, der Server durch die Einbindung von verschiedenen Modulen gut und einfach anpassbar ist. Die benötigten Ressourcen können mit Hilfe von den generischen HTTP-Verben gut implementiert werden. Ein Server ist somit auch gut Skalierbarkeit. Da eine Ressource mehrere Repräsentationen haben könnte. 

## Entscheidung
Für den Dienstnutzer und Dienstgeber wurde für Node.JS entschieden. Node.JS lässt sich Hardwareunabhängig programmieren. Es ist gut Skalierbar und hat einfache Prüfmechanismen. Auch das Einbinden von API und Ressourcen funktioniert über Node.JS sehr gut.  


# Datenbanksprache
Um eine persistente Datenhaltung zu gewährleisten soll im Rahmen dieses Projektes eine Datenbank genutzt werden. Zur Auswahl stehen SQL, MySQL und Redis. 

## SQL 
SQL ist eine relationalen Datenbanken von Oracle. Diese Datenbank ist ideal für große Datenbestände und hat viele mächtige Feature. Die Nachteile Für commerziellen Betrieb wird eine Lizenz benötigt. Es verbraucht sehr viel Ram. Auch passt SQL nicht zum Architekturstil, da dieser eine RESTful ist.

## MySQL
MySQL ist eines der weltweit relationalen Datenbankverwaltungssysteme. 
Die Vorteile ist schlank und verbraucht kaum RAM. MySQL ist leicht zu installieren, läuft stabil und hat einen guten Support. Die Nachteile sind, dass es nicht alle Feature wie Orcale hat. Der Objektbasierte passt nicht zum Architekturstil.

## Redis
Die Redis ist eine NoSQL Datenbank. Redis ist aktuell ein der Besten Key Value Datenbanksysteme auf dem aktuellen Markt. Durch mehrere Zehntausend Schreibvorgänge pro Sekunde können vielen Daten gut und schnell verarbeitet werden. Ein weiterer Vorteil ist Redis ist einfach in implementieren und passt sich gut der REST Architektur an. 


## Ergebnis
Für die sicher und persistente Datenhaltung wird REDIS genutzt, da mehrere Zehntausend Schreibvorgänge pro Sekunde möglich sind und dies ebenfalls die Skalierbarkeit des Servers garantiert. 

# Programmiersprache Präsentationslogik
Die Präsentationslogik wird als Webseite festgelegt, daher ist die einfachste Variante die Nutzung von HTML bzw. (EJS), CSS und JavaScript. 
