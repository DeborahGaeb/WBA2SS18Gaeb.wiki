# Installationsanleitung
**Diese Anleitung ist für Mac OS geschrieben.**
## Benötige Software 

* Node.JS
* Datenbank Redis

## Anleitung 

### Teil Redis
* öffnen Sie das Terminal und gehen in mit `cd` und dem Pfand in den Ordner Redis.
* mit dem Befehl `sumo make install` wird die Datenbank installiert.
* mit den Befehl `make test` kann der Erfolg überprüft werden.
* starten Sie nun den Server der Datenbank entweder im Ordner manuell oder durch `sudo apt-get install redis-server `
* starten Sie nun den Client.

### Anwendung Node
* öffnen Sie ein weiteres Terminal und gehen in mit `cd` und dem Pfand in den Ordner `IHRPFAD/WBA2SS18Gaeb/WBA2SS18Gaeb/Horselife/client`
* installieren Sie mit `npm install ` die Module Body-Perser, Cors, Express, Morgen, Redis, Faye und Ejs.
* starten sie nun den Server mit `node client.js`
* Der Client sollte nun auf Port: 8000 Laufen.
* Wiederholen Sie diesen Schritt mit 
* öffnen Sie das Terminal und gehen in mit `cd` und dem Pfand in den Ordner `IHRPFAD/WBA2SS18Gaeb/WBA2SS18Gaeb/Horselife/server`
* installieren Sie mit `npm install ` die Module Body-Perser, Cors, Express, Morgen, Redis, Faye und Ejs.
* starten sie nun den Server mit `node server.js`
* Der Server sollte nun auf Port 3000 laufen.