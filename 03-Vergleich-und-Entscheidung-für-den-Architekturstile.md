# Architekturstile 
In diesem Kapitel werden die verschiedenen Architekturstile mit einanderen verglichen. Nach dieser Analyse wird sich für einen Architekturstil entschieden. Der Architektursturstil ist für die Entwicklung von Horselife sehr wichtig. Bei dieser Analyse wird zwischen den Stilen  Peer-to-Peer, Serverclient und Internet as a Server verglichen. 

## Peer-to-Peer Architektur
Die Peer-Peer-Architektur beruht auf dem Paradigma das alle Clients mit einander direkt in Verbindung stehen. Dieses ist hier jedoch nicht nützlich, da bei der Suche zu viele Clients an getriggert werden müssten. Jeder Benutzer muss auf jedem Devive eingetragen werden, dass würde die Kapazität übersteigen. 

## Cloud-Computing
Es gibt noch keine allgemein gültiger Definition des Begriffes Cloud-Computing durchsetzen. Die Definition, die von der National Institute of Standards and Technology und der European Network and Information Security Agency genutzt wird ist:

_"Cloud Computing ist ein Modell, das es erlaubt bei Bedarf, jederzeit und überall bequem über ein Netz auf einen geteilten Pool von konfigurierbaren Rechnerres-sourcen (z. B. Netze, Server, Speichersysteme, Anwendungen und Dienste) zuzu-greifen, die schnell und mit minimalem Managementaufwand oder geringer Serviceprovider-Interaktion zur Verfügung gestellt werden können."_ [[1]](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/Literaturverzeichnis)

Beim Cloud-Computering werden Dateien verwaltet und ausgetauscht. Cloud-Computering eignet sich deshalb nicht für Horselife. 

## Software as a Service
Software as a Service (SaaS) ist die Nutzung einer Software online per Cloud-Computing. Die Nutzer kann online arbeiten. Ein gutes Beispiel für einen solchen Service ist GoogleDocs. Der Vorteil von SaaS ist, dass Updates auf dem Backend aufgespielt werden, der Nutzer hat dadurch immer die neueste Version hat. [[2]](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/Literaturverzeichnis)

## Plattform as a Service 
Ein Plattform as a Service- Provider stellt eine komplette Infrastruktur bereit. Der Kunden erhält eine standardisierte Schnittstelle, beispielsweise Datenbankzugriff m Skalierbarkeit und Zugriffskontrolle. Der Kunde hat einen Zugriff unter die Schichten wie Betriebssysteme oder Hardware). Der Kunde kann allerdings eigene Anwendungen drauf laufen lassen. [[1]](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/Literaturverzeichnis)

Plattform as a Service bietet zwar eine stabile Grundlage, jedoch kann es je nach Serverstandort zu Probleme mit dem Datenschutz kommen. Da hier mit privaten und sensible Daten umgegangen wird, könnte dieses problematisch werden. 

## Server Client Architektur
Die Server-Client Architektur ist für Horselife am besten geeignet, da eine Datenhaltung und das Matching auf dem Server laufen kann. Ein Server ist skalierbar und durch Routen kann wird auf die einzelnen Screens und Datendarstellung verwiesen werden. 

Ein weiterer Vorteil sind die zentralisierten Ressourcen, der Server steht in der Mitte des Netzwerks. Der Server kann Ressourcen verwalten, die für alle Usern gemeinsam sind, wie eine zentrale Datenbank, um Probleme der Redundanz und Widersprüchlichkeit zu vermeiden. Eine verbesserte Sicherheit, da die Anzahl an Eingangspunkten, die Zugang zu den Daten verschaffen, geringer ist. Die Verwaltung ist auf dem Server, die Clients sind in diesem Modell eher irrelevant und müssen daher nicht verwaltet werden. Ein Server ist ein ausbaufähiges Netzwerk, diese Architektur ermöglicht das Löschen oder Hinzufügen von Clients, ohne den Betrieb des Netzwerks zu beeinträchtigen und ohne größere Änderungen.

## Ergebnis
Es wurde sich für einen Server Client Architektur entschieden. Diese entspricht nicht nur den Projektvorgaben, sondern ist auch die ideale Architektur für das System Horselife. 