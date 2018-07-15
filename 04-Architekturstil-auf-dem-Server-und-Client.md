# Architekturstil des Servers und Clients
In Kapitel 3 wurde sich für die Art den verteilten Paradigma Server-Client-Architektur. Jetzt muss sich zwischen den verschiedenen Architekturstilen ermittelt werden. Es wird zwischen der Schichtarchitektur und der REpresentational State Transfer Architektur entschieden. 

## **RE**presentational **S**tate **T**ransfer Architektur (REST)
REpresentational State Transfer Architektur oder kurz REST oder RESTful Architektur ist eine sehr bekanntes Paradigma. REST baut auf den folgenden vier Merkmalen auf. 
Die Kommunikation erfolgt auf Abruf, sprich, es gibt einen aktiven Client, der von einem passiven Server eine Repräsentation oder modifiziert eine Resource anfordert. Eine Resource ist dabei ein Objekt der Anwendung, welches eine URI besitzt, mit der sie adressiert werden kann. Die Representation einer Resource kann auch als Dokument vom Client angefordert werden. Ein Ressource oder Repräsentationen können auf weitere Resourcen verweisen. Der Server verfolgt keinen Clientstatus. Jede Anfrage an den Server muss alle Informationen beinhalten, die zum Interpretieren der Anfrage notwendig sind.

REST ist durch die HTTP-Verben, wie GET, POST, PUT und DELETE, einfach umsetzbar. Die weiteren Vorteile sind, dass es gut skalierbare ist, das bedeute die Server kann Problemlos erweitert oder verkleinert werden. Es hat  Unabhängig installierbare Komponenten. REST arbeitet Statuslos. [[8]](https://www.oio.de/public/xml/rest-webservices.htm)

## Schicht- Architektur
Bei der Schichtarchitektur wird die Bestandteile einer Applikation, wie Datenbank, die Logik, die Präsentation und in verschiedene Schichten unterteilt wird. ![Schichtarchitektur](https://www.johner-institut.de/blog/wp-content/uploads/2013/04/Schichtenarchitektur.jpg)
Der Vorteil der Schichtarchitektur ist das sich die Schichten unabhängig von einander entwickeln lassen. Die Schichtarchiktur lässt sich auch verschichenen Rechner oder Servern verteilen und kann besser skaliert werden. Ein Schicht kann Problemlos neugeschrieben werden und überarbeitet werden. [[9]](https://www.johner-institut.de/blog/systems-engineering/schichtenarchitektur/)

# Entscheidung
Es wurde sich REpresentational State Transfer Architektur entschieden. Durch die HTTP-Verben und die gute Skalierbarkeit ist REST, die Beste Lösung für Horselife. 