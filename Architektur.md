![Architektur](resources/architektur.png)

## Kommunikation
1. __Websockets/Signalr__

    Signalr wird für alle "echtzeit" Kommuniaktionen genutzt, wie z.B. der Chat oder auch die Steuerung des Charakters.

2. __API/GraphQL__
  
    Die API Stellt all mehr oder weniger presistenten Daten bereit, wie z.B das Inventar des Charakters oder die Weltkarte.