# Architekturstile 
In diesem Kapitel werden die verschiedenen Architekturstile miteinander verglichen. Nach dieser Analyse wird sich für einen Architekturstil entschieden. Der Architekturstil ist für die Entwicklung von Horselife sehr wichtig. Bei dieser Analyse wird zwischen den Stilen Peer-to-Peer Architektur, Cloud-Computing, Software as a Service, Plattform as a Service und Server-Client-Architektur analysiert.

## Peer-to-Peer Architektur
Die Peer-Peer-Architektur beruht auf dem Paradigma, dass alle Clients miteinander in direkter Verbindung stehen. Dieses ist hier jedoch nicht nützlich, da bei der Suche zu viele Clients angesprochen werden müssten. Jeder Benutzer muss auf jedem Devive eingetragen werden, dass würde die Kapazität übersteigen. 

## Cloud-Computing
Für das Cloud-Computing hat sich noch keine allgemein gültiger Definition durchgesetzen. Die Definition, die von der National Institute of Standards and Technology und der European Network and Information Security Agency genutzt wird ist:

_"Cloud Computing ist ein Modell, das es erlaubt bei Bedarf, jederzeit und überall bequem über ein Netz auf einen geteilten Pool von konfigurierbaren Rechnerressourcen (z. B. Netze, Server, Speichersysteme, Anwendungen und Dienste) zuzugreifen, die schnell und mit minimalem Managementaufwand oder geringer Serviceprovider-Interaktion zur Verfügung gestellt werden können."_ [[1]](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/Literaturverzeichnis)

Beim Cloud-Computering werden Dateien verwaltet und ausgetauscht. Cloud-Computering eignet sich deshalb nicht für Horselife. 

## Software as a Service
Software as a Service (SaaS) ist die Nutzung einer Software online per Cloud-Computing. Der Nutzer kann online arbeiten. Ein gutes Beispiel für einen solchen Service ist GoogleDocs, dort können mehrer Nutzer einem oder mehreren Dokumenten gleichzeitig Arbeiten. Der Vorteil von SaaS ist, dass Updates auf dem Backend aufgespielt werden, der Nutzer hat dadurch immer die neueste Version.  [[2]](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/Literaturverzeichnis)

## Plattform as a Service 
Ein Plattform as a Service- Provider stellt eine komplette Infrastruktur bereit. Der Kunden erhält eine standardisierte Schnittstelle, beispielsweise Datenbankzugriff, Skalierbarkeit und Zugriffskontrolle. Der Kunde hat keinen Zugriff auf unter die Schichten wie Betriebssysteme oder Hardware). Der Kunde kann allerdings eigene Anwendungen drauf laufen lassen. [[1]](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/Literaturverzeichnis)

Plattform as a Service bietet zwar eine stabile Grundlage, jedoch kann es je nach Serverstandort zu Probleme mit dem Datenschutz kommen. Da hier mit privaten und sensible Daten umgegangen wird, könnte dieses problematisch werden. 

## Server-Client-Architektur
Die Server-Client-Architektur ist für Horselife am besten geeignet, da eine Datenhaltung und das Matching auf dem Server laufen kann. Ein Server ist skalierbar und durch Ressourcen kann auch verschiedene User besser verwiesen werden.

Ein weiterer Vorteil ist die Daten zentral auf einem Server liegen. Der Server kann Ressourcen und die Daten  verwalten, die für alle Usern gemeinsam sind, wie eine zentrale Datenbank. Dadurch werden Probleme wie Redundanz und Widersprüchlichkeiten von Daten vermieden. Ein weiterer positiver Punkt ist die verbesserte Sicherheit, da die Anzahl an Eingangspunkten, die Zugang zu den Daten verschaffen geringer ist. Ein Server ist ausbaufähig, es ermöglicht das Löschen oder Hinzufügen von Clients, ohne den Betrieb des Netzwerks zu beeinträchtigen und ohne größere Änderungen vorzunehmen.

## Ergebnis
Es wurde sich für einen Server Client Architektur entschieden. Diese entspricht nicht nur den Projektvorgaben, sondern ist auch die ideale Architektur für das System Horselife.