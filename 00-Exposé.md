# Exposé für Horselife
**Ein Exposé von Deborah Gäb für das Fach Webbasierte Anwendungen 2 – Workshop Teil.** 

## Problemszenario 
Jenny ist 25, wohnt in Wiehl (NRW) und hat ein eigenes Pferd. Sie ist eine passionierte und erfolgreiche Vielseitigkeitsreiterin und braucht deshalb einen Stall mit Springplatz, Geländestrecke und einer Halle für die Arbeit im Winter. 

Durch ihren Hochschulabschluss Abschluss erhält sie ein tolles Jobangebot in Rosenheim (Bayern). Jetzt sucht sie dort einen geeigneten Stall. Es werden ihr zwar viele Ställe angezeigt, jedoch doch fehlen ihr Informationen. Sie muss jedes Mal gucken, wie weit der Stall von ihrer neuen Adresse entfernt ist, wie das Pferd versorgt wird und welche Zusätze der Stall noch bietet. Da Jenny auch nach dem Umzug weiterhin aktiv im Turniersport sein will, braucht sie auch Informationen, welche Ställe und Vereine Turniere anbieten und wo sie einen Trainier finden kann. 

Die Suche nach einem passende Stall ist schwierig die Informationen sind häufig gut versteckt oder nur telefonisch einholbar. Dafür geht viel Zeit drauf. 

Der Reitsport ist mit eins der schönsten Hobbys, leider auch sehr teuer. Monatlich entstehen durchschnittliche [Kosten](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/10-Glossar) von rund 600 – 700,00 €. Deshalb sollte der Stall eine Vollpension bieten und unter 500,00 Euro sein.

## Lösungsansatz 
Das System (Horselife) soll Reiterhöfe motivieren sich anzumelden. Durch diese Anwendung sollen Reiter und Ställe zusammen geführt werden. Der Reiter kann, anhand von verschiedenem Haltungsformen, Trainings- und Ausritts- Möglichkeiten, sowie die Verpflegungsarten oder die Entfernung zur eigenen Wohnung und zwischen den die für ihn wichtigsten Punkte wählen. 
Auch die Frage, ob es einen Platz für das Pferd gibt und die teuer dieser ist, wird durch den Algorithmus behandelt . Anhand diesen Angaben soll eine Rangliste erstellt werden, die die Suche nach einem neuen Stall vereinfachen soll. Die Suche nach einer passenden Reitschule oder einen Trainer soll mit Hilfe dieser Anwendung ebenfalls verbessert werden. Durch verschiedene Parameter kann der Passende Trainer besser gefunden werden. 

Es sollen Veranstaltungsinformationen, wie Lehrgänge, Prüfungen, Turniere oder andere Veranstaltungen angezeigt werden. Diese können anhand von verschiedenen Parameter (die Entfernung zum Heimstall, bestimmte Ställe/ Vereine, eine Startgenehmigung für den eigenen Vereinsverbund, Art der Veranstaltung, Leistungsklasse, Turnierart (Wettbewerbsordnung (WBO) oder Leistungsprüfungsordnung) (LPO)) abonniert werden können. Es können auch bestimmte Hashtags getreckt werden.

Es wird auch ein Prüfungs- und [Leistungsklasse](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/10-Glossar)berechner geben, dieser soll zeigen, welche Prüfungen ein Reiter als Voraussetzung für ein Turnier in einer bestimmten Klasse, einem Trainerschein der Deutschen Reiterlichen Vereinigung (FN) oder die Teilnahme an einem Umzug (Rosenmontagszug, Erntedank, St. Martin, Schützen- oder Trachten Umzüge, direkte Mithilfe auf einem Turnier (Longen Führer beim Voltigieren) oder bei eine bestimmte Ausbildung) gebraucht wird. 

## Architektur und verteilte Anwendungslogik
Es wird auf eine Dienstgeber- Dienstnutzer- Architektur mit REST hinauslaufen. Auf dem Dienstgeber befindet sich eine Datenbank für die User (Reiter, Vereine, Trainier, Reiterhöfe, etc.) und der Matching Algorithmus für die Suche nach dem passenden Stall, Schule und Trainer. Das Matching wird aus verschiedenen Punkte, wie Haltungsform, die Trainingsmöglichkeiten, Versorgung, sowie die Ausstattung und die Wichtigkeit dieser Punkte berechnet. Durch einen Abgleich mit den Datenbankdaten sollen gute Vorschläge für einen Reiterhof gefunden werden. 
Auf dem Dienstnutzer werden die Veranstaltungen und die Logik für das Abonnieren, sowie der Prüfungs- und Leistungsklassenberechner. Es wird auch ein Kostenberechner implementiert werden, dieses solle die Kosten die für das Pferd entstehen, berechnen. Dabei kann relativ individuell berechnet werden was das eigene Pferd und die Art der Unterkunft kostet.  
 
### Welche APIs können wie genutzt werden?
Es werden die APIs für Soziale Medien, wie (Instagram, Twitter und Facebook) genutzt, damit sich die Reitschule, Reiterhöfer, und Gestüte bestmöglich präsentieren können. Um die Entfernung zwischen dem Stall und dem Wohnort zu ermitteln, wird die APIs OpenMap genutzt. 

![Abbildung 1 Dienstgeber und Dienstnehmer Architektur mit der externen Webservice und asynchroner und synchroner Datenübertragung. ](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/RestarchitekturModellWBA2.png?raw=true)
# Exposé für Horselife
**Ein Exposé von Deborah Gäb für das Fach Webbasierte Anwendungen 2 – Workshop Teil.** 

## Problemszenario 
Jenny ist 25, wohnt in Wiehl (NRW) und hat ein eigenes Pferd. Sie ist eine passionierte und erfolgreiche Vielseitigkeitsreiterin und braucht deshalb einen Stall mit Springplatz, Geländestrecke und einer Halle für die Arbeit im Winter. 

Durch ihren Hochschulabschluss Abschluss erhält sie ein tolles Jobangebot in Rosenheim (Bayern). Jetzt sucht sie dort einen geeigneten Stall. Es werden ihr zwar viele Ställe angezeigt, jedoch doch fehlen ihr Informationen. Sie muss jedes Mal gucken, wie weit der Stall von ihrer neuen Adresse entfernt ist, wie das Pferd versorgt wird und welche Zusätze der Stall noch bietet. Da Jenny auch nach dem Umzug weiterhin aktiv im Turniersport sein will, braucht sie auch Informationen, welche Ställe und Vereine Turniere anbieten und wo sie einen Trainier finden kann. 

Die Suche nach einem passende Stall ist schwierig die Informationen sind häufig gut versteckt oder nur telefonisch einholbar. Dafür geht viel Zeit drauf. 

Der Reitsport ist mit eins der schönsten Hobbys, leider auch sehr teuer. Monatlich entstehen durchschnittliche [Kosten](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/10-Glossar) von rund 600 – 700,00 €. Deshalb sollte der Stall eine Vollpension bieten und unter 500,00 Euro sein.

## Lösungsansatz 
Das System (Horselife) soll Reiterhöfe motivieren sich anzumelden. Durch diese Anwendung sollen Reiter und Ställe zusammen geführt werden. Der Reiter kann, anhand von verschiedenem Haltungsformen, Trainings- und Ausritts- Möglichkeiten, sowie die Verpflegungsarten oder die Entfernung zur eigenen Wohnung und zwischen den die für ihn wichtigsten Punkte wählen. 
Auch die Frage, ob es einen Platz für das Pferd gibt und die teuer dieser ist, wird durch den Algorithmus behandelt . Anhand diesen Angaben soll eine Rangliste erstellt werden, die die Suche nach einem neuen Stall vereinfachen soll. Die Suche nach einer passenden Reitschule oder einen Trainer soll mit Hilfe dieser Anwendung ebenfalls verbessert werden. Durch verschiedene Parameter kann der Passende Trainer besser gefunden werden. 

Es sollen Veranstaltungsinformationen, wie Lehrgänge, Prüfungen, Turniere oder andere Veranstaltungen angezeigt werden. Diese können anhand von verschiedenen Parameter (die Entfernung zum Heimstall, bestimmte Ställe/ Vereine, eine Startgenehmigung für den eigenen Vereinsverbund, Art der Veranstaltung, Leistungsklasse, Turnierart (Wettbewerbsordnung (WBO) oder Leistungsprüfungsordnung) (LPO)) abonniert werden können. Es können auch bestimmte Hashtags getreckt werden.

Es wird auch ein Prüfungs- und [Leistungsklasse](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/10-Glossar)berechner geben, dieser soll zeigen, welche Prüfungen ein Reiter als Voraussetzung für ein Turnier in einer bestimmten Klasse, einem Trainerschein der Deutschen Reiterlichen Vereinigung (FN) oder die Teilnahme an einem Umzug (Rosenmontagszug, Erntedank, St. Martin, Schützen- oder Trachten Umzüge, direkte Mithilfe auf einem Turnier (Longen Führer beim Voltigieren) oder bei eine bestimmte Ausbildung) gebraucht wird. 

## Architektur und verteilte Anwendungslogik
Es wird auf eine Dienstgeber- Dienstnutzer- Architektur mit REST hinauslaufen. Auf dem Dienstgeber befindet sich eine Datenbank für die User (Reiter, Vereine, Trainier, Reiterhöfe, etc.) und der Matching Algorithmus für die Suche nach dem passenden Stall, Schule und Trainer. Das Matching wird aus verschiedenen Punkte, wie Haltungsform, die Trainingsmöglichkeiten, Versorgung, sowie die Ausstattung und die Wichtigkeit dieser Punkte berechnet. Durch einen Abgleich mit den Datenbankdaten sollen gute Vorschläge für einen Reiterhof gefunden werden. 
Auf dem Dienstnutzer werden die Veranstaltungen und die Logik für das Abonnieren, sowie der Prüfungs- und Leistungsklassenberechner. Es wird auch ein Kostenberechner implementiert werden, dieses solle die Kosten die für das Pferd entstehen, berechnen. Dabei kann relativ individuell berechnet werden was das eigene Pferd und die Art der Unterkunft kostet.  
 
### Welche APIs können wie genutzt werden?
Es werden die APIs für Soziale Medien, wie (Instagram, Twitter und Facebook) genutzt, damit sich die Reitschule, Reiterhöfer, und Gestüte bestmöglich präsentieren können. Um die Entfernung zwischen dem Stall und dem Wohnort zu ermitteln, wird die APIs OpenMap genutzt. 

![Abbildung 1 Dienstgeber und Dienstnehmer Architektur mit der externen Webservice und asynchroner und synchroner Datenübertragung. ](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/RestarchitekturModellWBA2.png?raw=true)
# Exposé für Horselife
**Ein Exposé von Deborah Gäb für das Fach Webbasierte Anwendungen 2 – Workshop Teil.** 

## Problemszenario 
Jenny ist 25, wohnt in Wiehl (NRW) und hat ein eigenes Pferd. Sie ist eine passionierte und erfolgreiche Vielseitigkeitsreiterin und braucht deshalb einen Stall mit Springplatz, Geländestrecke und einer Halle für die Arbeit im Winter. 

Durch ihren Hochschulabschluss Abschluss erhält sie ein tolles Jobangebot in Rosenheim (Bayern). Jetzt sucht sie dort einen geeigneten Stall. Es werden ihr zwar viele Ställe angezeigt, jedoch doch fehlen ihr Informationen. Sie muss jedes Mal gucken, wie weit der Stall von ihrer neuen Adresse entfernt ist, wie das Pferd versorgt wird und welche Zusätze der Stall noch bietet. Da Jenny auch nach dem Umzug weiterhin aktiv im Turniersport sein will, braucht sie auch Informationen, welche Ställe und Vereine Turniere anbieten und wo sie einen Trainier finden kann. 

Die Suche nach einem passende Stall ist schwierig die Informationen sind häufig gut versteckt oder nur telefonisch einholbar. Dafür geht viel Zeit drauf. 

Der Reitsport ist mit eins der schönsten Hobbys, leider auch sehr teuer. Monatlich entstehen durchschnittliche [Kosten](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/10-Glossar) von rund 600 – 700,00 €. Deshalb sollte der Stall eine Vollpension bieten und unter 500,00 Euro sein.

## Lösungsansatz 
Das System (Horselife) soll Reiterhöfe motivieren sich anzumelden. Durch diese Anwendung sollen Reiter und Ställe zusammen geführt werden. Der Reiter kann, anhand von verschiedenem Haltungsformen, Trainings- und Ausritts- Möglichkeiten, sowie die Verpflegungsarten oder die Entfernung zur eigenen Wohnung und zwischen den die für ihn wichtigsten Punkte wählen. 
Auch die Frage, ob es einen Platz für das Pferd gibt und die teuer dieser ist, wird durch den Algorithmus behandelt . Anhand diesen Angaben soll eine Rangliste erstellt werden, die die Suche nach einem neuen Stall vereinfachen soll. Die Suche nach einer passenden Reitschule oder einen Trainer soll mit Hilfe dieser Anwendung ebenfalls verbessert werden. Durch verschiedene Parameter kann der Passende Trainer besser gefunden werden. 

Es sollen Veranstaltungsinformationen, wie Lehrgänge, Prüfungen, Turniere oder andere Veranstaltungen angezeigt werden. Diese können anhand von verschiedenen Parameter (die Entfernung zum Heimstall, bestimmte Ställe/ Vereine, eine Startgenehmigung für den eigenen Vereinsverbund, Art der Veranstaltung, Leistungsklasse, Turnierart (Wettbewerbsordnung (WBO) oder Leistungsprüfungsordnung) (LPO)) abonniert werden können. Es können auch bestimmte Hashtags getreckt werden.

Es wird auch ein Prüfungs- und [Leistungsklasse](https://github.com/DeborahGaeb/WBA2SS18Gaeb/wiki/10-Glossar)berechner geben, dieser soll zeigen, welche Prüfungen ein Reiter als Voraussetzung für ein Turnier in einer bestimmten Klasse, einem Trainerschein der Deutschen Reiterlichen Vereinigung (FN) oder die Teilnahme an einem Umzug (Rosenmontagszug, Erntedank, St. Martin, Schützen- oder Trachten Umzüge, direkte Mithilfe auf einem Turnier (Longen Führer beim Voltigieren) oder bei eine bestimmte Ausbildung) gebraucht wird. 

## Architektur und verteilte Anwendungslogik
Es wird auf eine Dienstgeber- Dienstnutzer- Architektur mit REST hinauslaufen. Auf dem Dienstgeber befindet sich eine Datenbank für die User (Reiter, Vereine, Trainier, Reiterhöfe, etc.) und der Matching Algorithmus für die Suche nach dem passenden Stall, Schule und Trainer. Das Matching wird aus verschiedenen Punkte, wie Haltungsform, die Trainingsmöglichkeiten, Versorgung, sowie die Ausstattung und die Wichtigkeit dieser Punkte berechnet. Durch einen Abgleich mit den Datenbankdaten sollen gute Vorschläge für einen Reiterhof gefunden werden. 
Auf dem Dienstnutzer werden die Veranstaltungen und die Logik für das Abonnieren, sowie der Prüfungs- und Leistungsklassenberechner. Es wird auch ein Kostenberechner implementiert werden, dieses solle die Kosten die für das Pferd entstehen, berechnen. Dabei kann relativ individuell berechnet werden was das eigene Pferd und die Art der Unterkunft kostet.  
 
### Welche APIs können wie genutzt werden?
Es werden die APIs für Soziale Medien, wie (Instagram, Twitter und Facebook) genutzt, damit sich die Reitschule, Reiterhöfer, und Gestüte bestmöglich präsentieren können. Um die Entfernung zwischen dem Stall und dem Wohnort zu ermitteln, wird die APIs OpenMap genutzt. 

![Abbildung 1 Dienstgeber und Dienstnehmer Architektur mit der externen Webservice und asynchroner und synchroner Datenübertragung. ](https://github.com/DeborahGaeb/WBA2SS18Gaeb/blob/master/pic/RestarchitekturModellWBA2.png?raw=true)
