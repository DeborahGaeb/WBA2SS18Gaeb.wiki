# Auswahl der Programmiersprache
Bei den Programmiersprachen musste jeweils eine für den Server und den Client ausgewählt werden. 

## Programmiersprache für den Server
Für den Server stehen die folgende zwei Programmiersprachen zu Verfügung. Die Sprachen sind C und Node.JS in den ein Server programmiert werden kann.
 
### Programmiersprache C
Die Programmiersprach C wurde 1972 von Dennis Ritchie und Bell Labs gegründet. [[3]](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/Literaturverzeichnis)
C ist für die Programmierung von Betriebssystemen wichtig. Die meisten Betriebssysteme sind in C geschrieben. 

Die Nachteile sind das eine allzu große Freiheit beim Kodieren kann dazu führen, dass schwer lesbarer Code geschrieben wird. C wird sehr Hardwarenahr programmiert, dass bedeutet, dass bei einem Umzug auch die Teile des Codes geändert und angepasst werden müssen. 

### Node.JS
Node.JS ist ein auf JavaScript basiert Sprache, die für die serverseitige Entwicklung genutzt wird. 

Node.js bieten den Vorteil, der Server durch die Einbindung von verschiedenen Modulen gut und einfach anpassbar ist. Die benötigten Ressourcen können mit Hilfe von den generischen HTTP-Verben gut implementiert werden. Ein Server ist somit auch gut Skalierbarkeit. Da eine Ressource mehrere Repräsentationen haben könnte, jedoch immer nach einer festgelegten Semantik arbeiten sollte, ergibt sich die Entwicklung des Servers als REST API. 

Für die sicher und persistente Datenhaltung wird REDIS genutzt, da mehrere Zehntausend Schreibvorgänge pro Sekunde möglich sind und dies ebenfalls die Skalierbarkeit des Servers garantiert. 

## Programmiersprache für den Client
Um die Programmiersprache für den Client festzulegen musste erstmal beschlossen werden welche Art der Client ist eine Webseite oder ein Smartphone Applikation. Es wird einen Client-Server, der ebenfalls in Node.JS geben, dieser ist  mit Webseite. Die Webseite soll regelmäßig für interessierte genutzt werden, da die Nutzung auch im Stall erfolgen kann, sollte die Webseite responive sein. Desweitern soll der User verschiedene Veranstaltungen wie  Turniere nach der WBO oder LPO, Training, Prüfungen und Lehrgänge abonnieren können.  