Neben der Suche nach einem passenden Reitstall oder dem Trainer, sollen aber verschiedene Veranstaltungen wie Turniere, Lehrgänge oder Prüfungen angezeigt. Dieses wird über Topics mit einem Publish- Subscribe Architektur gelöst. Publish/ Subscribe ist ein Messaging Pattern, wo der Sender (Herausgeber/ Publisher) von einer Nachricht, über verschiedenen Themen (Topics) an den Empfänger senden. 

Die Vorteile an dem Publish, Subscribe ist das über verschiedene Themen abonniert werden kann. So kann der Abonnent gezielt nach Themen suchen. 

Alle Stakeholder vereint im Reitsport eins, **sie sind alle Reiter.** Alle Reiter sind mehr oder weniger Stark an Turnieren, Prüfungen und Lehrgänge interessiert. Viele Informationen werden im Reitsport, klassisch über ein Schwarzes Brett bekannt gegeben, dort werden auch eigene Veranstaltung veröffentlicht. Durch diese Tatsache und soll es allen Stakeholdern möglich sein Beiträge zu abonnieren. Reitställe, Reitlehrer und Vereine bekommen die Möglichkeit, über alle vier Themen zu posten, da sie solche Veranstaltungen anbieten können. Reitställe, Reittrainer und Reitvereine können die Informationen für sich oder ihre Mitglieder, Schüler oder Einställern weiterzuleiten. 

**Beispiel**.  
_Ein Reitstall kann einer Reitlehrerin gehören._  
_Ein Reitstall kann einem Reitverein direkt angeschlossen sein._  
_Ein Reitstall gehört einem Reitverein._   

**Damit der Abonnent nicht von Nachrichten überflutet wird, soll die Abos einzeln und Interessen spezifisch abgeschlossen werden. **

# Publish/ Subscribe
![Publish Subscribe](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/Publisch%20Subscribe.png)

Es gibt in dem System Horselife die Herausgeber, diese Reitstall, Reittrainer und Reitverein. Diese haben das Recht die verschiedenen Veranstaltungsarten zu posten. Die Abonnenten sind die Reiter, aber auch Reitstall, Reittrainer und Reitvereine.

Damit der Abonnent nicht von Nachrichten überflutet werden, soll die Abos einzeln und Interessen spezifisch abgeschlossen werden. 

# Topic 
Die Topics sind **Prüfungen** für Reitabzeichen, Longierabzeichen, Basispass Pferdekunde, Fahrabzeichen etc.; **Turniere** nach der WBO und der LPO, diese Umfassen von den lustigen Reitwettbewerben über Führzügelwettbewerbe bis hin zu Dressur und Springprüfungen der Klasse S; und **Lehrgänge** wie Sitzschule, Ferienkurse oder Disziplinspezifische Prüfungen. 

Diese Topics können nochmal nach den verschiedenen Parametern **gefiltert** werden:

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