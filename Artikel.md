Änderungen an der Artikelkarte:
- Lagerbestand
- Seriennummer / Chargennummer
- neue Artikelart "Kein Bestand"
- Artikel sperren

***
### Lagerbestand
Das Feld Lagerbestand auf der Artikelkarte enthält jetzt einen **AssistEdit** zur Anpassung des Lagerbestandes **und** eine DrillDown-Funktion um die Artikelposten anzuzeigen.
![](https://github.com/BS-Concepts/Office-365-und-Business-Central/blob/master/Bilder/Lagerbestand.PNG)

### Seriennummer / Chargennummer
Die Felder Seriennummer und Chargennummer wurden vom Typ **Code20** auf **Code50** erweitert.


### Neue Artikelart "Kein Bestand"

**Kein Bestand** 
- Eine physikalische Einheit - keine Nachverfolgung von Lagermengen du Werten. Es werden nur ausgewählte Geschäftsarten und Funktionen unterstützt.

- Bei Auswahl von **Kein Bestand**und **Service** wird Lagerbestandsregister auf der Artikelkarte ausgeblendet.
- Die Lagerabgangsmethode kann nur FIFO sein
- Im Ein- und Verkauf darf kein Lagerort angegeben werden
- Der Einstandspreis wird immer reguliert
- Die Funktion **Lager regulieren** ist deaktiviert

### Artikel sperren

Artikel können für den Ein- und/oder Verkauf gesperrt werden.
Hierfür wurden neue Felder in den Artikelregistern **Preise und Verkauf** und **Beschaffung** angelegt.
Diese Artikel können dann im entsprechenden Vorgang weder erfasst noch gebucht werden.
![](https://github.com/BS-Concepts/Office-365-und-Business-Central/blob/master/Bilder/Artikelsperren_1.PNG)
![](https://github.com/BS-Concepts/Office-365-und-Business-Central/blob/master/Bilder/Artikelsperren_2.PNG)  
Gesperrte Artikel werden in den Artikelübersichten zu den jeweiligen Aktionen ausgeblendet.
