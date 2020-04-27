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
| **/LF30/:**  | Benutzer einloggen | Spieler | Der Benutzer meldet sich auf MUDhub mit registrierter E-Mail-Adresse und Passwort an. |
| **/LF40/:**  | MUD Beitreten | Spieler, MUD-Master des jeweiligen Spiels | Der Spieler kann sich nach Erstellung seines Kontos auf dem MUDhub Server einloggen. Dort erhält er eine Übersicht über alle verfügbaren (öffentlichen) Spiele und kann eine Beitrittsanfrage stellen, die der jeweilige MUD-Master dann annehmen kann. Anschließend gelangt er zur Charakterauswahl. |
| **/LF50/:**  | Charakter erstellen | Spieler | Der Spieler hat die Option beim Betreten eines MUDs einen neuen Charakter zu erstellen. Beim erstmaligen Betreten des MUDs muss er einen neuen Charakter erstellen. Der Spieler erstellt einen individuellen Charakter mit eigenem Namen und kann sich eine Rasse aussuchen. |
| **/LF60/:**  | Charakter auswählen | Spieler | Der Spieler wählt einen bestehenden Charakter aus, mit dem er den MUD betritt. |
| **/LF70/:**  | Charakterrasse hinzufügen | MUD-Master | Der MUD-Master kann eigene Rassen erstellen und diese dem Spiel hinzufügen. |
| **/LF80/:**  | Areas/Räume erstellen | MUD-Master | Der MUD-Master kann ein eigenes Raumsystem aufbauen und verschieden Spiele relevante Attribute wie, Beschreibungstexte, Raum betreten Nachricht, Gegenstände und Gegner hinzufügen, sodass der Raum individualisiert werden kann. |
| **/LF90/:**  | Raum wechseln | Charakter | Der Spieler kann in der Interaktionskonsole einen Text, etwa wie „Gehe nach Norden“ eintippen und bewegt sich dadurch durch die Räume. Bewegen kann er sich in die 4 Himmelsrichtungen. |
| **/LF100/:**  | Landschaften/Umgebung wechseln | Charakter | In bestimmten Räumen ist das Wechseln zwischen verschiedenen Raumsystemen/Ebenen/Gebieten möglich. |
| **/LF110/:**  | Untersuchen | Charakter | Der Spieler tippt in die Interaktionskonsole einen Text ein, etwa wie „untersuche Raum“ und liest den Beschreibungstext des aktuellen Raums oder der Umgebung und wird über alle verfügbaren Interaktionen im Raum aufgeklärt. |
| **/LF120/:**  | Globale Nachricht senden und empfangen | Charakter | In der Chatkonsole kann jederzeit während dem Spiel eine Nachricht an alle Spieler gesendet werden. Parallel werden einkommende Nachrichten empfangen und im Chatfenster angezeigt. |
| **/LF130/:**  | Privatnachricht senden und empfangen | Charakter | In der Chatkonsole kann der Spieler private Nachrichten an einzelne Spieler senden und auch von anderen Spielern private Nachrichten empfangen. |

## 6.2 Kann-Funktionen
| Nummer        | Geschäftsprozess | Akteur | Beschreibung |
|---------------|---------------------|---|---|
| **/LF140/:**  | Ressourcen erstellen | MUD-Master | Der MUD-Master kann eigene Gegenstände erstellen und diese ins Spiel miteinbringen. |
| **/LF150/:**  | Ressourcen sammeln/erwerben | Charakter | Der Spieler besitzt verschieden Möglichkeiten Ressourcen zu bekommen: <br/> <br/> 1.	Der Spieler kann Ressourcen aufsammeln, die in Räumen verteilt sind, durch die Interaktionskonsole mit z.B. dem Befehl „sammle 'Ressource' auf“. Ressourcen sind entweder direkt im Raum verteilt oder können als „Drop“ nach dem Besiegen von MODs vorhanden sein. <br/> <br/> 2.	Der Spieler kann alternative Ressourcen auch über einen Händler mit der Spielewährung kaufen. Hierfür gibt es einen eigenen Dialog sobald mit dem Händler gesprochen wird. <br/> <br/> Die Ressourcen werden anschließendes im Inventar verstaut. |
| **/LF160/:**  | Inventar einsehen | Charakter | Dier Spieler kann mit mithilfe der Interaktionskonsole sein Inventar einsehen. |
| **/LF170/:**  | Mit Ressourcen/Gegenstände interagieren | Charakter | Der Spieler kann einen Zaubertank oder anderen konsumierbaren Gegenstand verzehren und erhält für gewisse Zeit verschiedene Boni. Darüber hinaus können Ausrüstungen und Waffen ausgerüstet werden. |
| **/LF180/:**  | Kämpfe in Räumen | Charakter, MOB | Der Spieler hat die Möglichkeit innerhalb von Räumen gegen MOBs zu kämpfen, diese Räume müssen dafür konfiguriert sein. Der Kampf kann innerhalb eines Raumes über die Interaktionskonsole mit einem Befehl wie z.B. „Kämpfe gegen <Gegner>“ gestartet werden und bekommt in der Interaktionskonsole den Ausgang des Kampfes mitgeteilt. |
| **/LF190/:**  | Charakter stirbt | Charakter | Wenn ein Spieler stirbt, verliert er zufällig 33% seiner Ressourcen und wird in seinem Startraum wiedergeboren. |
| **/LF200/:**  | MOB‘s erstellen | MUD-Master | Der MUD-Master kann eigene MOB’s  erstellen und diese in Räume setzen. |
| **/LF210/:**  | Erfahrungspunkte sammeln | Charakter | Der Spieler hat die Möglichkeit durch Kämpfe und Quests Erfahrungspunkte zu sammeln. |
| **/LF220/:**  | Levelaufstieg | Charakter | Durch Sammeln von Erfahrungspunkten steigt der Charakter auf. |
| **/LF230/:**  | Quests erstellen | MUD-Master | Der MUD-Master hat die Möglichkeit Quests zu erstellen. Dabei müssen verschiedene Parameter definiert werden: <br/> -	Start-Trigger, welcher die Quest startet <br/> -	Aktionen, die ausgeführt werden müssen <br/> -	Abschluss-Trigger, welcher die Quest beendet <br/> -	Belohnung |
| **/LF240/:**  | Quest durchführen | MUD-Master, Charakter | Die Quests werden automatisiert gestartet und gesteuert. Die Quests werden durch vorkonfigurierte Trigger gesteuert. Die Spieler müssen dann verschiedene Aufgaben lösen, um die Quest zu erfüllen. |
| **/LF250/:**  | Mehrere Charaktere auf einem Server | Spieler | Es soll für einen MUD-Spieler möglich sein mehrere Charaktere innerhalb eines MUD’s 	spielen zu können. Außerdem ist es nicht möglich verschiedene Charaktere eines 	Spielers zur gleichen Zeit zu spielen. |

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
