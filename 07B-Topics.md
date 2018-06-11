Neben der Suche nach einem passenden Reitstall oder dem Trainer, sollen aber verschiedene Veranstaltungen wie Turniere, Lehrgänge oder Prüfungen angezeigt. Dieses wird über Topics mit einem Publish- Subscribe Architektur gelöst. Publish/ Subscribe ist ein Messaging Pattern, wo der Sender (Herausgeber/ Publisher) von einer Nachricht, über verschiedenen Themen (Topics) an den Empfänger senden. 

Die Vorteile an dem Publish, Subscribe ist das über verschiedene Themen abonniert werden kann. So kann der Abonnent gezielt nach Themen suchen. 

Reitställe, Reitlehrer und Vereine bekommen die Möglichkeit, über alle vier Themen zu posten, da sie solche Veranstaltungen anbieten können. Ein Stall kann einer Reitlehrerin gehören, diese auch Vorsitzen oder Besitzer des Reitvereins ist. Reitställe, Reitlehrer, Vereine **und** der Reiter können Abonnenten sein, diese sind an Lehrgängen für sich selbst oder für andere Einsteller die dann veröffentlicht werden sollen. 

Damit der Abonnent nicht von Nachrichten überflutet werden, soll die Abos einzeln und Interessen spezifisch abgeschlossen werden. 

# Publish/ Subscribe
![Publish Subscribe](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/Publisch%20Subscribe.png)
Es gibt in dem System Horselife die Herausgeber Reitstall, Reittrainer und Reitverein. Diese haben das Recht die verschiedenen Veranstaltungsarten zu posten. Die Abonnenten sind die Reiter, aber auch Reitstall, Reittrainer und Reitvereine, die können die Informationen an ihre Schüler oder Einsteller weitergeben, die diese Anwendung nicht nutzen. 

Damit der Abonnent nicht von Nachrichten überflutet werden, soll die Abos einzeln und Interessen spezifisch abgeschlossen werden. 

# Topic 
Die Topics sind **Prüfungen** für Reitabzeichen, Longierabzeichen, Basispass Pferdekunde, Fahrabzeichen etc.; **Turniere** nach der WBO und der LPO, diese Umfassen von den lustigen Reitwettbewerben über Führzügelwettbewerbe bis hin zu Dressur und Springprüfungen der Klasse S; und **Lehrgänge** wie Sitzschule, Ferienkurse oder Disziplinspezifische Prüfungen. 

Diese Topics können nochmal nach den verschiedenen Parametern gefiltert werden:

**Turnier:**
* Turnierart WBO, LPO
* Disziplin,
* Leistungsklasse 
* Schwierigkeitsgrad 
* eingeladene Vereine 
* Veranstalter

**Prüfungen:**
* Prüfungsart/ Name
* Datum 
* Preis

**Lehrgang:**
* Leistungsniveau,
* Schwerpunkte, 
* Interessen 
* Veranstalter
* Zeitraum
* Kosten