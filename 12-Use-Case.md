# Registrierung
Die User sollen sich registrieren, für jeden User steht ein individuelles Registrierungsformular zu Verfügung. Jeder User hat seine eigenen wichtige Parameter. Exemplarisch werden hier der Reiter und der Reitställen genommen.

## Reiter anmelden 

| USE CASE  ID          | 1 - Reiter registriert sich                                                                   |
|-----------------------|-----------------------------------------------------------------------------------------------|
| Primare Actor         | Reiter                                                                                        |
| Goal in Context       | Ein Reiter will sich bei Horselife registrieren.                                              |
| Scope                 | Server von Horselife                                                                          |
| Preconditions         | Der User will sich bei Horselife registrieren.                                                |
| Success End Condition | Der User ist registriert.                                                                     |
| Failed End Condition  | Der User ist nicht registriert.                                                               |
| Scondary Actors       | --                                                                                            |
| Trigger               | Der User möchte sich auf Horselife registrieren, da er einen Stall oder einen Trainer sucht.  |
| Desscription          | 1. Der User wählt den User Reiter aus.                                                        |
|                       | 2. Der User gibt seine privaten Daten.                                                        |
|                       | 3. Der User sendet die Daten an den Server.                                                   |


## Reitstall registrieren
| USE CASE  ID          | 2 - Reitstall registriert sich                                                          |
|-----------------------|-----------------------------------------------------------------------------------------|
| Primare Actor         | Reitstall                                                                               |
| Goal in Context       | Ein Reitstall will sich bei Horselife registrieren.                                     |
| Scope                 | Server von Horselife                                                                    |
| Preconditions         | Der User will sich bei Horselife registrieren.                                          |
| Success End Condition | Der User ist registriert.                                                               |
| Failed End Condition  | Der User ist nicht registriert.                                                         |
| Scondary Actors       | --                                                                                      |
| Trigger               | Der User möchte sich auf Horselife registrieren, da er seinen Stall präsentieren will.  |
| Desscription          | 1. Der User wählt den User Reiter aus.                                                  |
|                       | 2. Der User gibt seine privaten Daten.                                                  |
|                       | 3. Der User sendet die Daten an den Server.                                             |

# Matching durchführen 

## Matching Reitstall
| USE CASE  ID          | 3 - Matching Reitstall                                                                 |
|-----------------------|----------------------------------------------------------------------------------------|
| Primare Actor         | Reiter                                                                                 |
| Goal in Context       | Reiter will einen Reitstall finden                                                     |
| Scope                 | Server von Horselife                                                                   |
| Preconditions         | Der User (Reiter) will einen neuen Reitstall finden.                                   |
| Success End Condition | Der User findet einige gute Ställe                                                     |
| Failed End Condition  | User findet nichts                                                                     |
| Scondary Actors       | Reitställe                                                                             |
| Trigger               | Der User möchte sich auf Horselife registrieren, da er sich besser präsentieren will.  |
| Desscription          | 1. User loggt sich ein                                                                 |
|                       | 2. Der User gibt die Parameter für seine Suche an                                      |
|                       | 3. Parameter werden mit den Daten in der Datenbank abgeglichen                         |
|                       | 4. Scorewert wird mit der Former berechnet                                             |
|                       | 5. Scorewerte werden sortiert und ausgegeben                                           |

## Matching Trainer
| USE CASE  ID          | 4 - Matching Tainier                                             |
|-----------------------|------------------------------------------------------------------|
| Primare Actor         | Reiter                                                           |
| Goal in Context       | Reiter will einen Reitstall finden                               |
| Scope                 | Server von Horselife                                             |
| Preconditions         | Der User (Reiter) will einen guten Reitlehrer/ Trainer.l finden. |
| Success End Condition | Der User findet einige gute Reitlehrer/ Trainer.                 |
| Failed End Condition  | User findet nichts                                               |
| Scondary Actors       | Reitlehrer, Reitträiner                                          |
| Trigger               | Der User sucht einen passenden Trainer oder einen Reitlehrer.    |
| Desscription          | 1. User loggt sich ein                                           |
|                       | 2. Der User gibt die Parameter für seine Suche an.               |
|                       | 3. Parameter werden mit den Daten in der Datenbank abgeglichen   |
|                       | 4. Scorewert wird mit der Former berechnet                       |
|                       | 5. Scorewerte werden sortiert und ausgegeben                     |