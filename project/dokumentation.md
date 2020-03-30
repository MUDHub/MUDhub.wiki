# Dokumentation Richtlinien

## Warum ein Dokumentationskonzept?

Das Thema „Dokumentation“ wird gerne vernachlässigt, während in vielen Bereichen des Projektmanagements in der Regele eine ausführliche Planung erfolgt. Oftmals wird die Erarbeitung eines Dokumentationskonzept in der Planungsphase gänzlich weggelassen.

Es ist von großer Bedeutung für die Durchführung von Projekten sich bereits in der Planungsphase um die benötigten Dokumentationsmechanismen Gedanken zu machen. Ziel des Dokumentationskonzeptes ist es den Informationsfluss innerhalb der Projektgruppe durch schnellen Zugriff auf relevante Dokumente bzw. Informationen zu ermöglichen. Durch das Bestimmen von Dokumentationsregeln wird das Ablegen und die Struktur der Dokumente vereinheitlicht, um so einen schnelleren Zugriff zu ermöglichen.

## Qualitätsstandards

Für die verschiedenen Programmiersprachen und Auszeichnungssprachen verwenden wir folgende Coding/Style Conventions:

C#: https://docs.microsoft.com/de-de/dotnet/csharp/programming-guide/inside-a-program/coding-conventions

JavaScript: https://www.w3schools.com/js/js_conventions.asp

CSS: https://docs.ckan.org/en/ckan-2.7.3/contributing/css.html

HTML: https://www.w3schools.com/html/html5_syntax.asp

## Vorgehensweise

Die Dokumentation wird sich aus zwei Komponenten zusammensetzen. Die interne, quelltextnahe Dokumentation und der externen Design-Dokumentation. Für neue Teammitglieder oder aktuellen Teammitgliedern, die sich einen Überblick über einen Codebereich (Fronend oder Backend) verschaffen wollen, ist eine gute und vollständige Dokumentation unabdingbar. Um einen groben Überblick über das verwendete Code-Design zu bekommen, muss man nun nur noch in die externe Design-Dokumentation schauen, welche auf dem GitHub-Wiki (https://github.com/MUDHub/MUDhub/wiki) veröffentlicht wird. Möchte man nun Einblicke in die Ebene der Implementierung bekommen, hilft ein Blick in die automatisch erzeugte XML-Dokumentationsdatei, welche durch die interne, quelltextnahe Dokumentation erzeugt wurde.

Für die interne, quelltextnahe Dokumentation bei der Programmiersprache C# verwenden wir die XML-Dokumentationskommentare (https://docs.microsoft.com/de-de/dotnet/csharp/codedoc). Diese werden oberhalb der Definition von benutzerdefinierten Typen und Membern hinzugefügt. Der Vorteil bei diesem Vorgehen liegt darin, dass der Compiler die Kommentare verarbeiten kann und zur Laufzeit eine XML-Dokumentationsdatei generiert. Für das Hinzufügen dieser XML-Dokumentationskommentaren ist jeder Programmierer selbständig verantwortlich. Selbstverständlich wird auch beim Verändern von Typen und Membern ein Anpassen der XML-Dokumentationskommentaren vorausgesetzt.

Die externe Design-Dokumentation ist auf dem MUDhub-Wiki anzutreffen. Sollten bei der Implementierung Veränderungen an der allgemeinen Struktur einzelner Code-Bereiche vorgenommen worden seien, dann ist das Wiki dementsprechend zu aktualisieren. Es ist von großer Bedeutung diese Komponente der Dokumentation aktuell zu halten, weil nur dadurch die Möglichkeit besteht verschiedene Code-Bereiche bezüglich ihrer Funktionalität und Arbeitsweise nachvollziehen zu können.

## Verantwortlichkeiten

Für die Qualitätssicherung während des Projektes sind Moris Kotsch und Benita Dietrich als Stellvertreterin zuständig. Dabei geht es mehr um die Kontrolle der erstellten bzw. aktualisierten Dokumentationen. Auch zum Ende des Projektes darf die Qualität der Dokumentation nicht nachlassen. Sobald Änderungen an der Code-Basis vorgenommen worden sind und dementsprechend die vorliegende Dokumentation überarbeitet wurde, werden Herr Kotsch und Frau Dietrich informiert, um die Qualität der Dokumentation zu überprüfen und gegeben falls ein Überarbeiten anzufordern.