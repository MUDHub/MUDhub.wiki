# Richtlinien
1.  __Wer testet?__

    Jeder testet seinen eigenen Code. Hierfür bietet sich das Behavior-Driven-Development an. Hier werden vor der 
    Entwicklung für jede Klasse oder Methode in abstrakten Sätzen Verhaltensbeschreibungen anhand von Beispielen definiert. 
    Aus diesen können später dann Testfälle abgeleitet und implementiert werden.

2. __Wie wird getestet?__

    Aufgrund von Punkt 1 ist es sinnvoll die Unit-Testing Methode zu verwenden. Es soll für möglichst jede geschriebene 
    Methode oder Klasse ausreichend Tests geschrieben werden, die diese auf ihre Funktionen überprüfen. Hierbei sollen auch 
    verschiedene Fälle beachtet werden. Ist eine Methode beispielsweise dafür zuständig ein JSON Objekt auszulesen, soll 
    auch überprüft werden wie sich die Methode verhält, wenn ein Syntax Fehler oder ähnliches auftritt. So sollen in den 
    Tests nicht nur if/else Bedingungen, sondern auch Exception Handling überprüft werden.


