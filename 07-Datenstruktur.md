# Datenstruktur
Für die Datenmodellierung wurde erstmal gesammelt, welche Daten für das Finden von einem Stall wichtig ist. Um keine dieser Daten zu vergessen, wurden in einer Mindmap gesammelt. Diese Daten wurden aus dem Vergleich von verschiedenen Webseiten Ställen gesammelt und den im Basispass Pferdkunde erworbenen Kenntnissen ermittelt. 

Das Datenformat ist JSON. JSON ist für JavaScript 

Im zweiten Schritt wurden die aus der oben erhobenen Daten mehrere verschiedene JSON-Objekte erstellt. Alle User in diesem System bestehen aus einem Username, einer E-Mail-Adresse und einem Passwort. 

## Server
`var Reiter = {
	username: "Belle272",
	passwort: "Pony272",
	name: {nachname: "Gäb",
		     vorname: "Debby"},
	Mailadresse: "dgaeb@th-koeln.de",
	adresse: {Strasse: "Rathaustr. 5",
        plz: 53797,
       Stadt: "Lohmar"},
	pferd: {Rasse: "Westphale",
                Alter: 16,
                Geschlecht: "Stute",
                Groesse: 161},
};`

## Client