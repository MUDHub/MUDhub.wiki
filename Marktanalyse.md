# 1. Allgemeines
## Multi User Dungeon
Ein Multi User Dungeon (MUD) ist ein Textbasiertes Rollenspiel. Dabei werden alle Elemente der
Spielwelt wie in einem Buch nur durch einen Text beschrieben, so dass der Spieler die Welt und die
Geschichte mit seiner Phantasie erschafft und belebt. Ein Game Master oder auch Dungeon Master
genannt, erstellt die Spielwelt auf einem Server, auf dem mehrere Spieler mit ihren selbst erstellten
Charakteren zusammenspielen können.

Die Vorgänger der heutigen MUDs sind die früheren Textadventures. Das erste Textadventure wurde
Anfang der 1970er Jahre von Will Crowther entwickelt. Diese Adventures waren eine Anlehnung an
seine Erfahrungen als Höhlenforscher und wurden erst später durch Donald Woods durch
phantastische Elemente der Welt von J. R. R. Tolkiens _Herr der Ringe_ erweitert. Crowther und
Woods nannten das Spiel ADVENT bzw. Adventure. Dies war namengebend für das Genre
Adventurespiele.

In den Jahren 1979 und 1980 besorgte sich Roy Trubshaw den Source-Code von ADVENT und
entwickelte zusammen mit seinem Studienkollegen Richard Bartle von der Universität Essex in
England, ein Mehrbenutzer-Adventure, welches in Echtzeit lief. Mit dem Namen des Spiels Multi-User-
Dungeon prägten sie den Begriff MUD. Zu Beginn der MUDs wurden diese lediglich in
Universitätsnetzen gespielt. Erst 1984 konnte Trubshaw und Bartle das Spiel unter den Namen MUD1
bei CompServe USA und CompuNet Großbritannien platzieren, wo er enormen Zulauf erhielt.

Diese rein auf Text basierten Spiele konnten sich gegen die modernen Rollenspiele, die mit immer
technisch besser werdenden Grafiken die gesamte Spielwelt darstellen, nicht durchsetzen. Doch die
Gemeinschaften hinter diesen Spielen sind gut strukturiert und der Zusammenhalt ist stark, denn ein
Kernelement in einem MUD, ist der soziale Charakter. Denn die Spieler arbeiten und kämpfen
gemeinsam, um die Aufgaben zu bewältigen, die sie immer tiefer in die Spielwelt eintauchen lasen
und die komplexen Geschichten erzählt werden. So gibt es auch heute noch viele Spiele die in ihrer
Vielfalt sehr Variieren.

## Anforderungen an den Prototypen
Der Prototyp sollte die Möglichkeit bereit stellen sich an dem MUD anzumelden, wozu eine
Benutzerverwaltung notwendig ist. Nachdem der Spieler sich angemeldet hat, befindet er sich in
einer Welt (einem MUD) und kann sich in diesem frei bewegen.

Für den Prototypen ist es auch wichtig den sozialen Merkmalen solcher MUDs gerecht zu werden.
Dafür ist die Implementierung eines Chats notwendig. Neben einem globalen Chat, um mit allen
anderen Spielern des MUDs zu kommunizieren, wird auch pro Raum einen Chat geben. Damit hat
jeder Spieler jederzeit zwei Chats zur Verfügung.

Der Spieler kann sich frei in einer vorprogrammierten Welt bewegen, was bedeutet, dass er
zwischen vordefinierten Räumen wechseln kann. Sobald er einen Raum verlässt, verlässt er auch den
Raum-Chat und tritt dem neuen bei. So haben Spieler, die sich im gleichen Raum befinden die
Möglichkeit sich miteinander zu verständigen.

Jeder Raum besitzt eine Beschreibung und eine “Enter-Message“, welche dem Spieler beim Betreten
eines Raumes angezeigt wird. Die Beschreibung wird dem Spieler angezeigt, sobald er sich in einem
Raum über die Zugänge zu angrenzenden Räumen informieren möchte.

![Konzept-Raum_Relation](resources/konzept_raum_relation.png)

Um mehrere Räume zu einem Gebiet zu ordnen, werden
Gebiete als zweidimensionales Array aufgefasst. In den
Zellen dieses Arrays werden die Räume gespeichert und
über die Beziehung der angrenzenden Zellen werden die
Raum-Beziehungen dargestellt.

Jedes "X" stellt hier ein Raum dar. Es muss nicht in jeder
Zelle ein Raum sein.

In der fertigen Anwendung wird es die Möglichkeit geben,
dass der Dungeon-Master neue MUDs erzeugt und
konfiguriert. Diese Möglichkeit wird es in dem Prototyp nicht
geben. Nachdem sich ein Spieler eingeloggt hat, befindet sich er sich in einem durch den
Programmierer erstellten MUD. Im Prototyp wird außerdem auf Unittests verzichtet.

![Beispiel-Raum-Relation](resources/beispiel_raum_relation.png)

# 2. Übersicht über themenrelevante Applikationen
Hauptsächlich wurde für die Recherche mud.de (Morgengrauen) genutzt. Bei Morgengrauen handelt
es sich um ein deutschsprachiges MUD, welches in einem Fantasy-Setting spielt. Der Zugang wird
über einen speziellen Software-MUD-Client oder über Telnet realisiert und ist unter mg.mud.de
erreichbar. Gehostet wird Morgengrauen von NetCologne.

Aardwolf spielt ebenfalls in einer Fantasy-Welt, holt aber im Gegensatz zu Morgengrauen mehr
Inspiration von der realen Welt und ist englischsprachig. So ist die in-game Welt der Erdgeographie
nachempfunden. Aardwolf bietet wie auch Morgengrauen die Option via Telnet zu spielen, als auch
über einen der angebotenen Clients.

# 3. Übersicht über IT-Spezifikationen

![Architektur](resources/architektur.png)

Klassische Mud Server bauen in der Regel auf das Telnet Protokoll auf. Das Telnet Protokoll ist ein
Textorientiertes Protokoll, welches auf dem TCP-Protokoll aufbaut. Dadurch ist es ideal für die Idee
welches ein MUD umsetzten möchte, besitzt jedoch durch die reine Textbasierte Kommunikation
auch Schwächen. Um komplexe Kommunikationen zu realisieren muss sowohl auf Client- als auch
auf Serverseite ein Interpreter für die Kommunikation entwickelt werden. So können nur durch
zusätzliche Kommunikationsschichten Informationen effektiv ausgetauscht werden. Deshalb haben
wir uns für eine alternative Architektur entschieden, die unseren Anforderungen nach einem
generischen MUD Server besser erfüllen.

Die Technologie „SignalR“ von Microsoft wird für alle "Echtzeit"-Kommunikationen genutzt, wie z.B.
der Chat oder auch die Steuerung des Charakters oder auch für Events, die vom Server zum Client
geschickt werden sollen.

Eine zusätzliche Representational-State-Transfer (REST) Web-API stellt alle mehr oder weniger
persistenten Daten bereit, wie z.B. das Inventar des Charakters oder die Weltkarte aber auch das
Konfigurieren eines MUDs lässt sich durch diese Schnittstelle sehr gut realisieren.

# 4. Konkurrenzprodukte
## Soziale Komponenten der MUDs
MUDs werden von den Spielern gerne als Chat-Medium benutzt. Es gibt je nach MUD verschiedene
Herangehensweisen solch eine Chat-Funktion zu implementieren. Das herausstechende Ziel aller
Chats ist der Austausch unter den Spielern, um so die Möglichkeit zu schaffen auch erfahrenere Spieler
um Tat und Rat zu bitten. Spielt ein Spieler das erste Mal ein MUD, so wird die Steuerung des
Charakters und die Interaktion mit der Umwelt eine Herausforderung darstellen. Dazu werden in den
meisten MUD schon während dem Tutorial die Chat-Funktion eines MUDs vorgestellt. Bei vielen MUDs
werden erfahrene Spieler darum gebeten, sich um neue MUD Spieler zu "kümmern", um diesen die
Eingewöhnung in die Spielwelt zu erleichtern. Dem Spieler im Tutorial wird, nach dem die
grundlegende Chat-Funktion erläutert wurde, eine Liste der erfahrenen Spieler angezeigt, welche sich
zurzeit ebenfalls im MUD befinden. Der neue Spieler hat daraufhin die Möglichkeit mit den erfahrenen
Spielern zu kommunizieren.

Es gibt in der Regel immer einen globalen Chat. Innerhalb des globalen Chats kann man jederzeit und
unabhängig von der derzeitigen Spielsituation mit anderen Spielern interagieren. Zusätzlich
begegnetet man auch häufig lokalen Chats. Meistens sind diese Art der Chats auf die Räume innerhalb
der MUDs beschränkt. Betritt ein Spieler also einen Raum hat er die Möglichkeit mit zwei Chats mit
seinen Mitspielern zu kommunizieren. im globalen Chat, kann er alle Spieler erreichen, welche sich zu
der Zeit in dem MUD befinden und mit den lokalen Chat besitzt er die Möglichkeit lediglich mit den
Spielern zu kommunizieren, welche sich ebenfalls zur gleichen Zeit in dem Raum befinden.

Eine weitere Möglichkeit in MUDs soziale Kontakte zu pflegen ist die Verwendung von Gilden. Eine
Gilde stellt in den MUDs eine Gruppe dar, innerhalb welcher ein Spieler erweiterte Fähigkeiten
erreichen bzw. erlangen kann. Die Zugehörigkeit zu einer Gilde muss nicht zwingend bei der
Charaktererstellung geschehen. Bei Start des Spiels wird der Spieler einer Startgilde zugeteilt. Er hat
aber jederzeit die Möglichkeit die Gilde zu verlassen und einer anderen Gilde beizutreten, sofern er
die Voraussetzungen für diese Gilde erfüllt. Oftmals gibt es in MUDs, welche Gilden zur Verfügung
stellen noch zusätzlich die Chat-Funktion nur mit Spielern aus der eigenen Gilde zu kommunizieren.
## Login
Es besteht bei vielen MUDs die Möglichkeit auch nach Verlassen des Spiels zum vorherigen Spielstand
wieder zurück zu kehren. Dazu erstellt jeder Spieler beim erstmaligen Spielen ein Benutzername und
ein dazugehöriges Password. Um bei Verlust des Passwords ein Neues zu bekommen, wird der Spieler
aufgefordert eine E-Mail-Adresse einzugeben. Über diese E-Mail-Adresse kann der Spieler zu
späterem Zeitpunkt ein neues Password bekommen.

![Login-Use-Case](resources/login-Use-Case.png)

## Umgebung und Landschaften
Die Spielwelt der MUD's wird wie die Geschichte in einem Buch, allein durch Texte beschrieben, so
dass der Spieler selbst mit seiner Fantasie die Spielwelt kreiert. Den MUD Mastern, welche die
Spielwelt beschreiben und damit erschaffen, sind dabei kaum Grenzen gesetzt. Beliebte Szenarien in
die sie die Spieler eintauchen lassen sind hierbei Postapokalyptische Welten nach einem Krieg oder
einer Pandemie. Sehr häufig gesehen sind auch Phantasiewelten wie “Der Herr der Ringe” von J. R. R.
Tolkiens.

Die gesamte Spielwelt wird dabei in sogenannte kleinere Räume unterteilt. Der Spieler bewegt sich
beim Spielen von Raum zu Raum, dabei wird beim Eintreten in einen solchen Raum, die Spielwelt
durch den genannten Text umschrieben. So entdecken die Spieler Stück für Stück die gesamte, zum
Teil fast endlos erscheinende Spielwelten.

Ein solcher Raum, hat speziell bei dem Spiel “Morgengrauen” bis zu sechs Ausgängen, Norden, Süden,
Osten, Westen, Oben und Unten. Dabei legt der MUD-Master beim Erstellen der Spielwelt mit den
Räumen fest, welche Ausgänge geschlossen sind, somit nicht vom Spieler passierbar und in welchen
Raum die offenen Ausgänge führen (Siehe Abbildung 1: Anordnung der Räume). So kann ein Großer
Raum wie eine Halle, durch zwei Räume realisiert werden, der vordere und der hintere Teil des
Raumes. Der Spieler bewegt sich durch die Spielwelt indem er durch die Räume navigiert und kann so
die Spielwelt entdecken.

Der MUD-Master legt beim Anlegen eines Raumes fest, welche Ressource in den Raum sind oder kann
eine Wahrscheinlichkeit festlegen, mit der eine Ressource erscheint, wenn ein Spieler den Raum
betritt. Eine Ressource kann hierbei ein NPC, Monster, Mob oder ein Gegenstand sein.

Mit mehreren Befehlen kann der Spieler mit den Ressourcen im Raum vordefinierte Aktionen
durchführen. So kann er mit anderen Spielern und mit den vom Computer gesteuerten Spieler, auch
NPC’s genannt reden und interagieren, kann gegen Monster, und Mobs kämpfen. Mobs sind vom
Computer gesteuerte Figuren, oft Tiere die friedlich in der Spielwelt leben und nicht gefährlich für den
Spieler sind. Monster sind im Gegensatz zu Mobs aggressiv. Sie greifen den Spieler an, wenn er den
Raum betritt. Das Kampfsystem wird in einer eigenen Rubrik erklärt.

## Gegenstände und Ausrüstungen
Gegenstände lassen sich im Grunde in mindestens 3 Klassen unterteilen:
* Ausrüstung
* Konsumierbares
* Geld/Wertgegenstände
Bei **Ausrüstungen **handelt es sich um Gegenstände, welche der Spieler ausrüsten kann. Dabei ist zu
beachten, dass jeweils nur ein Gegenstand einer Sorte ausgerüstet sein kann. Klassischerweise handelt
es sich hierbei um Rüstungen oder Waffen.

Im Falle von „Morgengrauen“ sind **Rüstungen** beispielsweise eine „Lederrüstung“, „stabile Jeans“
oder eine „gehärtete Lederkappe“ diese besitzen bestimmte Parameter, die der Dungeon Master
beim Erschaffen des Gegenstandes festlegt. Dazu gehört das Gewicht, der Wert, der Typ der Rüstung
(Umhang, Helm, Hose, etc.) und einen Rüstungswert (AC) darüber hinaus gibt es noch weitere
Parameter, welche aber hauptsächlich Sonderfunktionen beschreiben.

Ähnlich ist es bei **Waffen**, auch diese besitzen Parameter. Beispielsweise einen Waffenwert (WC), wie
viele Hände die Waffe zur Nutzung benötigt, und wie auch schon die Rüstung einen Wert und ein
Gewicht, sowie einen Schadenstyp.

Für alle Parameter sind im Regelwerk Grenzen definiert. Diese dürfen vom Dungeon Master beim
Erschaffen der Waffe nicht überschritten werden. Sollte eine Überschreitung des Wertes gewünscht
sein, ist eine Genehmigung notwendig.

**Konsumierbare Gegenstände** beziehen sich auf Nahrung und auf Zaubertränke. Nahrung dient dazu
Hunger (und Durst) zu stillen. Darüber hinaus füllt sie die Lebenspunkte des Spielers bei Konsum auf.
Bei Morgengrauen ist eine weitere Funktion implementiert, welche Lebensmittel nach einer
festgelegten Zeit verderben lässt. So wird das „horten“ dieser Gegenstände verhindert.

**Zaubertränke** helfen hingegen nicht gegen Hunger/Durst, sie geben dem Spieler meist eine temporäre
Verbesserung seiner Skills oder eine Erhöhung seiner Grundwerte wie Lebens- oder Aktionspunkte.

Alle bisher genannten Gegenstände können bei Händlern erworben oder in der Spielumgebung
gefunden werden. Ebenfalls kann der Dungeon Master diese Gegenstände als Belohnung für das
erfolgreiche Beenden einer Mission an die Spieler ausgeben.

**Geld** funktioniert analog zu Zahlungsmitteln in der realen Welt. Es wird in einer Geldbörse getragen
und kann als universelles Tauschmedium genutzt werden. Um Gegenstände von Händlern als auch
von anderen Spielern zu erwerben.

Einen speziellen Platz nehmen **Wertgegenstände** ein, diese lassen sich nicht bei jedem Händler gegen
Geld eintauschen, jedoch ist es möglich, sollte man einen geeigneten Abnehmer zu finden, diese
Gegenstände zu einem hohen Preis zu verkaufen.

Neben all diesen Gegenständen gibt es noch **Missionsrelevante Gegenstände**, die Nutzung dieser ist
während einer Mission zwingend notwendig. Ggf. verliert der Spieler nach dem Beenden der Mission
diesen Gegenstand wieder. Dieser Gegenstand kann dann entsprechend auch nicht verkauft werden.
Als Beispiel könnte es sich hier um ein besonderes Schwert oder einen speziellen Apfel handeln.

## Inventar
Das Inventar eines Spielers kann sich als Rucksack vorgestellt werden. Dieser hat nur eine festgelegte
Tragekapazität (Gewicht und/oder Volumen). Der Spieler kann hier alle Gegenstände verstauen,
sowie Ausrüstung, die er gerade nicht aktiv nutzt.

## Charakter
Jeder Spieler hat pro Spiel genau einen Charakter, den er zu Beginn wählen kann. Dieser Charakter
wird definiert durch die Klasse und die Rasse.

Es gibt hierbei vorgegebene **Rassen**, zwischen denen gewählt werden kann. Bei vielen MUDs sind
bereits einige Rassen implementiert und es können ausschließlich diese verwendet werden,
allerdings besteht auch bei manchen MUDs die Möglichkeit der Erstellung von eigenen Rassen durch
den Dungeon Master. Jede Rasse bringt gewisse Vorteile, sowie spezielle Skills und Kräfte mit sich.
Manche Rassen können auch Nachteile mit sich bringen und sind dementsprechend schwerer zu
spielen. Gewisse Rassen haben zum Beispiel eine Neigung zur Magie und sind deshalb besser für
etwaige Klassen wie Magier besser geeignet. Meistens besitzt jede Klasse einen unterschiedlichen
Schwierigkeitsgrad, sodass es durchaus Klassen gibt, die für Anfänger eher geeignet sind oder
umgekehrt. Um dem Spieler eine bessere Übersicht über die einzelnen Attribute zu geben, ist eine
Tabelle mit Auflistung derer am übersichtlichsten und erleichtert durchaus die Wahl.
Beispiele für Rassen sind:
* Zwerg
* Elf
* Dunkelelf
* Mensch
Ebenso wie die Rassen verhalten sich die **Klassen**, so bringt Jede verschiedene Eigenschaften und
Möglichkeiten mit sich. Dies müssen nicht nur Vorteile sein, sondern können auch durchaus einige
negative Eigenschaften sein. In jedem MUD Spiel sind die Klassen anders umgesetzt und besitzen
unterschiedliche Merkmale und Prioritäten. Die Klasse definiert unter anderem welche Laufbahn ein
Charakter einschlägt und mit welchen Waffen er primär und sekundär kämpft, sowie geeignete
Ausrüstung. Sie bestimmt also den spezifischen Stil, wie das Spiel gespielt wird.
Beispiele für Klassen sind:
* Magier
* Bogenschütze
* Krieger
Bei “Aardwolf” wird zuerst zwischen den sieben verschiedenen Klassen gewählt. Jede einzelne hat
verschiedene Fähigkeiten und Zaubersprüche, die im Spiel hilfreich sind. Hat man eine Klasse
gewählt, so kann zwischen drei Subklassen entschieden werden, um dem Charakter weiter zu
spezifizieren und Zugriff auf exklusive Fähigkeiten zu erhalten. Anschließend kann nun die Rasse
gewählt werden. Als Hilfe werden bestimmte Rassen mit kurzem Beschreibungstext empfohlen, die
zur gewählten Laufbahn des Charakters passen. Im Spiel Aardwolf gibt es vordefinierte
Eigenschaften, für die jede Rasse unterschiedliche hohe Werte erhält. Hiermit werden einige Rassen
für spezifische Klassen vorteilhafter.

![Charakterauswahl-Use-Case_1](resources/charakterauswahl_1_Use_Case.png)

Bei “Morgengrauen” hingegen wird nun zu Beginn ausschließlich die Rasse gewählt. Jede Rasse
befindet sich in der ihr zugeordneten Startgilde um eine entsprechende charakterspezifische
Grundausbildung zu ermöglichen. Im Laufe des Spiels begegnet man verschiedene Möglichkeiten
weiterführende Gilden, die die Klassen darstellen beizutreten. Sie dienen zur Erweiterung der
eigenen Fähigkeiten. Hier sind die unterschiedlichen Voraussetzungen zu erfüllen und
Beschränkungen einzuhalten. So ist nicht jede Gilde für jede Rasse geeignet. Des Weiteren muss bei
der Wahl der Gilde sowohl die Komplexität, als auch die Stärken und Schwächen.

![Charakterauswahl-Use-Case_2](resources/charakterauswahl_2_Use_Case.png)

## Kampfsystem
Wenn es in MUDS’s zu einer Auseinandersetzung kommt, ändert sich der allgemeine
Bewegungszyklus in den sogenannten Rundenmodus. Die beteiligten Charaktere und Monster sind
nacheinander am Zug. In klassischen MUD’s wird die Reihenfolge im Kampf durch den Initiative-Wert
bestimmt. Dazu würfelt man mit einem W20 und addiert seinen Initiative-Bonus hinzu. Der Spieler
(oder auch Spielleiter mit seinen Gegnern) der den höchsten Wert hat, darf in der Kamprunde
beginnen. Danach folgt der mit dem zweit-höchsten Wert, dann der mit dem dritt-höchsten Wert
usw. Bei gleicher Initiative wird ein Zufallswurf ausgeführt. Während einer Runde kann das Monster
oder der Held unterschiedliche Aktionen ausführen. Jede Handlung benötigt einen bestimmten
Zeitaufwand.
Es gibt verschiedene Arten von Aktionen.
* Bewegungsaktionen
* Standardaktionen
* Volle Aktionen
* freie Aktionen
Jedem Spieler stehen pro Kampfrunde eine Bewegungsaktion und eine Standardaktion zu. In
welcher Reihenfolge er sie einsetzt kann er frei entscheiden. Er kann auch auf die Standardaktion
verzichten und stattdessen zwei Bewegungsaktionen machen. Anstatt der Bewegungsaktion und der
Standardaktion kann der Spieler auch eine Volle Aktion machen. Freie Aktionen können immer
gemacht werden. Im Kampf selbst wird mit Hilfe von Würfeln ermittelt ob der Angreifer das Ziel trifft
oder nicht. Dabei muss der Angriffswurf höher als die Rüstungsklasse des Gegners ausfallen. Hierbei
spielen Waffen, Fähigkeiten und Rüstungen eine entscheidende Rolle. Die Rüstungsklasse
vermindert nicht den Schaden! Je besser ein Held gepanzert ist, desto schwerer wird es für einen
Feind sein, ihm Schaden zuzufügen. Dieser wird ebenfalls ausgewürfelt und hängt von der Waffe des
Angreifers ab. Ein normaler Dolch wird höchstwahrscheinlich weniger Schaden anrichten als ein
magischer Zweihänder, der von einem erfahrenen Krieger geschwungen wird. Während eines
Kampfes kann jederzeit Magie gewirkt werden, wenn ein magisch begabter Held an der Reihe ist, es
sei denn er wird durch irgendwelche besonderen Einflüsse daran gehindert (z.B. der Zauber „Stille“).
Es gibt spezielle Attacken, wie hinterhältige Angriffe (Schurke), Lähmungen (Gallertwürfel) oder
Giftwolken (Grüner Drache), die Abwechslung in das Kampfgeschehen bringen. Des Weiteren kann
man mit taktischen Maßnahmen die Gegner bezwingen. Hierbei ist vor allem das „in die Zange
nehmen“ zu erwähnen. Solche Spezialattacken verursachen oft zusätzlichen Schaden oder haben
andere gefährliche Auswirkungen. Der Kampf gilt als beendet, sobald eine Partei übrige bleibt. Dabei
ist es egal, ob die Gegner geflohen oder niedergeschlagen wurden.

![Beispiel-Textbasierter-Kampf](resources/beispiel_textbasierter_kampf.png)

Bei Online Versionen des Spiels werden Angriffe meistens automatisiert ausgeführt.
An einem Beispiel der Seite http://www.aardwolf.com/ wird diese Art des Kampfsystems eingesetzt.

Durch die Eingabe des Befehls „attack“ gefolgt von dem Namen des Ziels wird der Angriffsmodus
gestartet. Danach wird der Angriff ausgeführt. Die Anzahl der Runden ist dabei abhängig von der
Stärke der Monster. Die „Lebenspunkte“ werden abgezogen falls das Ziel mit einem Gegenangriff
zurückschlägt.

Nach dem erfolgreichen Abschluss eines Kampfes erhält der Spieler „Erfahrungspunkte“ (experience
points). Die Erfahrungspunkte werden für den Levelaufstieg benötigt.
Zu den Erfahrungspunkten erhält der Spieler eine gewisse Anzahl an Gold.
Die Anzahl der Erfahrungspunkte sowohl als auch die Menge an Gold ist abhängig von dem Level des
Monsters.

![Kampf_Ablauf](resources/kampf_ablauf.png)

## Levelsystem
Für jede erfolgreich abgeschlossene Aufgabe oder Kampf erhält der Spieler Erfahrungspunkte (EP).
Ist eine bestimmte Anzahl an Punkten erreicht, so erreicht der Spieler einen neuen Level. Wie viele
EPs genau für das Erreichen der jeweiligen Stufe nötig sind, wird vor dem Implementieren genau
festgelegt. Durch das Aufsteigen in höhere Levels kann der Spieler neue Inhalte freischalten, dazu
gehört zum Beispiel neue Fähigkeiten für den Charakter, Ausrüstungen oder Quests.

## Abenteuer
Im MUD Server MorgenGrauen ist ein zentraler Inhalt des Spiels, das Bestehen von Abenteurern
(englisch Quests). Für bestandene Abenteuer bekommt ein Spieler Abenteuerpunkte. Die
Abenteuerpunkte können, dann wieder genutzt werden, um z.B. die Klasse zu wechseln. Je
komplizierter ein Abenteuer zu lösen ist, desto mehr Abenteuerpunkte bekommt man beim
Bestehen.

Die Abenteuer besitzen verschieden Eigenschaften:

Klasse, eine subjektive Einstufung der Schwierigkeit der Quest bzgl. Arbeitsaufwand, Dauer oder
Gefahren.

Attribute, ein Abenteuer besitzt verschiedene Attribute die sie genauer Kategorisieren

Keine Keine besonderen Charakteristika
Fleißig Vornehmlich Sammeln, Auffinden von Items
oder von Informationen
Heroisch Heldentat, die Mut, Kampfbereitschaft und eine
gewisse Bereitschaft zum Forschen braucht.
Episch Große Anforderungen an Ausdauer und Mut,
großer Aufwand für das Erforschen der Lösung,
Kämpfe mittlerer Härte.
Legendär Barden preisen die Einsatzbereitschaft der
Helden, recht große Gefahr für Leib und Leben,
mitunter lange Questzeit.

Stufe, gibt die empfohlene Stufe für das Abenteuer an.
Autor, Magier (Entwickler) der das Abenteuer geschrieben hat.