# Kampfsystem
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
- Bewegungsaktionen
- Standardaktionen
- Volle Aktionen
- freie Aktionen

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

![Beispiel-Textbasierter-Kampf](marktanalyse/resources/beispiel_textbasierter_kampf.png)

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

![Kampf_Ablauf](marktanalyse/resources/kamp_ablauf.png)

## Levelsystem
Für jede erfolgreich abgeschlossene Aufgabe oder Kampf erhält der Spieler Erfahrungspunkte (EP).
Ist eine bestimmte Anzahl an Punkten erreicht, so erreicht der Spieler einen neuen Level. Wie viele
EPs genau für das Erreichen der jeweiligen Stufe nötig sind, wird vor dem Implementieren genau
festgelegt. Durch das Aufsteigen in höhere Levels kann der Spieler neue Inhalte freischalten, dazu
gehört zum Beispiel neue Fähigkeiten für den Charakter, Ausrüstungen oder Quests.

