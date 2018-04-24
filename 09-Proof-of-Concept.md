# Openmap
Openmap ist eine Openssorce Karte. In Horselife wird diese API genutzt, die Entfernung zwischen dem Wohnort des Reiters und dem Stall zu berechnen. 

| Kategorrie   | Definition                                                                                                                                                        |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Beschreibung | Openmaps soll genutzt werden, um die Entfernung zwischen dem Wohnort des Reiters und des Reitstalls zu berechnen. Außerdem wird der Umkreis der Trainer berechnet |
| Exit         | Entfernung wird korrekt berechnetet.                                                                                                                              |
| Fail         | Entfernung kann nicht korrekt berechnet werden                                                                                                                    |
| Fallback     | Als Alternative kann Google Maps genutzt werden. Oder die Funktion fliegt raus.                                                                                   |

# Matching

# Soziale Netze 
Soziale Netzwerke, wie Twitter, Instragram und Facebook werden von Unternehmen genutzt um sich gut zu präsentieren, deshalb sollen diese Netze auch auf Horselife implementiert werden. 

## Twitter
| Kategorrie   | Definition                                                                                                               |
|--------------|--------------------------------------------------------------------------------------------------------------------------|
| Beschreibung | Soziale Netzwerke werden genutzt um sich besser darzustellen. Twitter wird zu Darstellung von Kurznachrichten genutzt.  |
| Exit         | Kurz Nachrichten des Reiterhof werden auf der Horselifeseite veröffentlicht.                                             |
| Fail         | API kann nicht auf Node.JS  genutzt werden.                                                                              |
| Fallback     | Es wird einen Link zu Instragramseite geben.                                                                             |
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
| Exit         | Informades Reiterhof werden auf der Horselifeseite veröffentlicht.                                                                              |
| Fail         | API kann nicht auf Node.JS genutzt werden.                                                                                                      |
| Fallback     | Es wird einen Link zu Facebookseite geben.                                                                                                      |