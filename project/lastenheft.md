# 1 Allgemeine Daten

| Gruppenname:           | MUDhub             |
|------------------------|--------------------|
| **Gruppenteilnehmer:** | Sven Stoll         |
|                        | Paul Finkbeiner    |
|                        | Stephan Uhl        |
|                        | Mario Lang         |
|                        | Benita Dietrich    |
|                        | Marvin Schöller    |
|                        | Moris Kotsch       |
| **Kunden:**            | Antonius van Hoof  |
|                        | Charlotte Chichlow |

# 2 Einleitung
Das vorliegende Lastenheft enthält die an das zu entwickelte Produkt gestellten Anforderungen. Es dient als Basis für die Vertragsgestaltung und bildet somit die Vorgabe für die Angebotserstellung. Mit den Anforderungen werden die Rahmenbedingungen für die Entwicklung festgelegt, die vom Auftragnehmer im Pflichtenheft detailliert ausgestaltet werden.

# 3 Zielbestimmung
Der Kunde soll durch das Produkt in die Lage versetzt werden, ein MUD-Server aufzusetzen und zu betreiben.

Später können zwei verschiedene Arten an Akteuren mit dem Spiel interagieren. Zum einen der MUD-Master, welche die MUD-Spiele anlegen und konfigurieren kann und zum anderen die MUD-Spieler, welche den MUD-Spielen beitreten können und spielen können.

# 4 Produkteinsatz
Das Produkt dient dem Endanwender zur Unterhaltung. Außerdem soll es möglich sein in verschiedenen Gruppen zu kommunizieren. Die Architektur des Produktes soll Personen, mit den jeweiligen Berechtigungen, so viel Freiheiten bei der Spielgestaltung geben wie möglich.

# 5 Prduktübersicht
![Produktübersicht](project/resources/produktuebersicht.png)

# 6 Produktfunktionen
## 6.1 Muss-Funktionen
| Nummer        | Geschäftsprozess | Akteur | Beschreibung |
|---------------|---------------------|---|---|
| **/LF10/:**  | Benutzer Registrieren | Spieler | Jeder Spieler kann sich auf MUDhub registrieren indem er Passwort und E-Mail-Adresse angibt. |
| **/LF20/:**  | MUD-Master Registrieren | MUD-Master, Serveradministrator | Möchte der Akteur als MUD-Master auf dem MUD-Server beitreten, muss dieser sich 	wie andere Spieler, als normaler Spieler registrieren. Anschließend kann ihm durch 	einen Serveradministrator die Rolle als MUD-Master gegeben werden. |
## 6.2 Kann-Funktionen

# 7 Produktdaten
*/LD10/:* Chatdaten

*/LD20/:* Spielerdaten

*/LD30/:* Ressourcenbeschreibungen

*/LD40/:* Rassenbeschreibung

*/LD50/:* Charakterressourcen

*/LD60/:* MOB Beschreibungen

*/LD70/:* Raumbeschreibungen

*/LD80/:* Umgebungsbeschreibungen

Alle Größen der Produktdaten sollen skalierbar sein.

# 8 Produktleistungen
*/LL10/:* Reaktionszeit aller Charakterinteraktionen dürfen bis zu 2 Sekunden dauern.

# 9 Qualitätsanforderungen
| Produktqualität     | ++ | + | 0 | - | -- |
|---------------------|----|---|---|---|----|
| **Funktionalität**  |    |   | X |   |    |
| **Zuverlässigkeit** |    | X |   |   |    |
| **Benutzbarkeit**   | X  |   |   |   |    |
| **Effizienz**       |    |   | X |   |    |
| **Änderbarkeit**    |    | X |   |   |    |
| **Übertragbarkeit** |    | X |   |   |    |

# 10 Ergänzungen
![Charakter/Spieler/MUD](project/resources/characterMUDSpieler.png)

### Raumsystem
Das Raumsystem enthält die Anordnung der Räume, wobei ein solches Raumsystem eines von mehreren Gebieten im Spiel darstellt. Der Spieler kann von Raum zu Raum wandern und bei Betreten eines Raumes verschiedene Interaktionsmöglichkeiten zur Verfügung gestellt.

### Umgebung und Landschaften
Umgebung und Landschaften werden rein textuell beschrieben und von Raumsystemen dargestellt. Der Spieler kann sich in einer Umgebung in die Himmelsrichtungen bewegen und bekommt die Möglichkeit Ressourcen zu finden, mit vom Computer gesteuerten Figuren zu interagieren oder gegen sie oder Monster kämpfen.

### Ressourcen und Gegenstände
Neben den klassischen Ressourcen wie Währungsmittel, Wert- oder missionsrelevanten Gegenständen kann der Spieler sowohl Zaubertränke als auch andere konsumierbare Gegenstände, Waffen oder Ausrüstungen im Spiel finden oder bei einem Händler erwerben. Diese Ressourcen und Gegenstände sind im Inventar verstaut, das der Spieler jederzeit aufrufen und einsehen kann.

### Soziale Komponenten
Mithilfe diverser Komponenten, wie einer Chat-Funktion, soll es den Spielern möglich sein miteinander zu kommunizieren und sich auszutauschen. Hierbei kann wahlweise mit den Spielern im selben Raum oder allen aktiven Spielern.

### Login
Um den Spielstand zu speichern meldet sich ein neuer Spieler mit einem Benutzername und einem Kennwort an. Optional kann auch eine E-Mail-Adresse angegeben werden, zu der das Passwort im Falle des Vergessens geschickt wird.

### Charaktere
Jeder Spieler kann bei erstmaligem Betreten eines MUDs einen individuellen Charakter erstellen. Hierbei kann er seine Rasse wählen. Je nach Wahl erhält der Charakter unterschiedliche Attribute, Fähigkeiten und Kampfverhalten. Durch das Sammeln von Erfahrungspunkten kann der Charakter einen höheren Level erreichen und somit weitere Fähigkeiten freischalten.
 
### Kämpfe
In einigen Räumen besteht die Möglichkeit gegen NPC’s zu kämpfen und durch Sieg Erfahrungspunkte, Ressourcen oder Gegenstände zu sammeln.

### Abenteuer/Quests
Ziel des Spiels ist das Bestehen von Abenteuern, wobei die Inhalte, Schwierigkeitsgrade und Dauer der Einzelnen sich gänzlich unterscheiden.
Der MUD Master kann während des Spiels Abenteuer interaktiv starten und nach Abschluss den Spielern Belohnungen zuweisen.
