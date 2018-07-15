# Google Maps API Matrix 
Google Maps API Matrix ist eine Google Maps Tool. In Horselife wird diese API genutzt, die Entfernung zwischen dem Wohnort des Reiters und dem Stall zu berechnen. 

| Kategorrie   | Definition                                                                                                                                                        |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Beschreibung | Google Maps API Matrix soll genutzt werden, um die Entfernung zwischen dem Wohnort des Reiters und des Reitstalls zu berechnen. Außerdem wird der Umkreis der Trainer berechnet |
| Exit         | Entfernung wird korrekt berechnetet.                                                                                                                              |
| Fail         | Entfernung kann nicht korrekt berechnet werden.                                                                                                                    |
| Fallback     | Als Alternative werden Städte mit einander vergleichen. Diese ist zwar nicht so genau wie Google Matrix aber als Alternative für dieses Projekt ok. |

# Matchingalgorithmus
Der Matchinalgorithmus ist wichtig für die Suche nach einem Reitstall, er sollte mindestens einen Stellplatz für das Pferd anzeigen. Aber auch die anderen Parameter sollten mit berücksichtigt werden. 

| Kategorrie   | Definition                                                                                                                                                                                            |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Beschreibung | Der Matchingalgorithmus ist Elementar wichtig für den Suche nach dem Reitstall.                                                                                                                       |
| Exit         | Der Algorithmus findet einige Ställe.                                                                                                                                                                 |
| Fail         | Es kann kein Stall gefunden werden.                                                                                                                                                                   |
| Fallback     | Die Haltungsform muss geändert werden oder Radius für die Suche muss erweitert werden. Wohnt ein Reiter in den Innenstadt einer großen Stadt, so kann der nächste Stall etwas weiter außerhalb sein.  |

# Soziale Netze 
Soziale Netzwerke, wie Twitter, Instragram und Facebook werden von Unternehmen genutzt um sich gut zu präsentieren, deshalb sollen diese Netze auch auf Horselife implementiert werden. 

## Twitter
| Kategorrie   | Definition                                                                                                               |
|--------------|--------------------------------------------------------------------------------------------------------------------------|
| Beschreibung | Soziale Netzwerke werden genutzt um sich besser darzustellen. Twitter wird zu Darstellung von Kurznachrichten genutzt.  |
| Exit         | Kurz Nachrichten des Reiterhof werden auf der Horselifeseite veröffentlicht.                                             |
| Fail         | API kann nicht auf Node.JS  genutzt werden.                                                                              |
| Fallback     | Es wird einen Link zu Twitterseite geben.                                                                             |
## Instagram

| Kategorrie   | Definition                                                                                            |
|--------------|-------------------------------------------------------------------------------------------------------|
| Beschreibung | Soziale Netzwerke werden genutzt um sich besser darzustellen. Instagram wird für die Bilder genutzt.  |
| Exit         | Bilder des Reiterhof werden auf der Horselifeseite veröffentlicht.                                    |
| Fail         | API kann nicht auf Node.JS  genutzt werden.                                                           |
| Fallback     | Es wird einen Link zu Twitter seite geben.                                                          |

## Facebook
| Kategorrie   | Definition                                                                                                                                      |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Beschreibung | Soziale Netzwerke werden genutzt um sich besser darzustellen. Facebook wird zu Darstellung von Bildern, Informationen und Nachrichten genutzt.  |
| Exit         | Informationen, Bilder und Neuigkeiten über Reiterhof werden auf der Horselifeseite veröffentlicht.         |
| Fail         | API kann nicht auf Node.JS genutzt werden.                                                                                                      |
| Fallback     | Es wird einen Link zu Facebookseite geben.                                                                                                      |