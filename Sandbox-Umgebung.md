Eine neue Sandboxumgebung kann wahlweise mit Demo- oder Echtdaten erstellt werden.
Sie dient zum Test von Entwicklungen und Evaluierung von Erweiterungen mit Echtdaten.
Die Umgebung steht erst zur Verfügung wenn der Status auf `aktiv` steht.


Für eine Sandbox mit Echtdaten bestehen folgende Einschränkungen:

* Die Aufgabenwarteschlange wird automatisch gestoppt
* Alle Integrationen der Basisapplikation werden gelöscht
* Ausgehende HTTP-Aufrufe von Erweiterungen sind standardmäßig gesperrt und müssen pro Erweiterung genehmigt werden.
* Jede DSGVO Aktion muss gesondert behandelt und für die Sandbox wiederholt werden. Keine Synchronisation mit der Produktionsumgebung