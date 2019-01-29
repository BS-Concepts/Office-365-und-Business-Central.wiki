Für Debitoren-, Kreditoren- und Mitarbeiterposten wurde eine neue Aktivität (Zahlung erstellen / Zahlung buchen) hinzugefügt, die die ausgewählten Einträge in die Erfassung überträgt.

Dies vereinfacht die folgenden Vorgänge:

-Debitorenzahlung erhalten/registrieren  
-Kreditor/Mitarbeiter bezahlen


***
## Besonderheiten:

### Debitorenzahlung erhalten/registrieren
![](https://github.com/BS-Concepts/Office-365-und-Business-Central/blob/master/Bilder/Bezahlvorgang.PNG)
- Markieren der Posten im Feld **Zahlung erfolgt**
- Es ist keine Suche möglich
- Unter **Einrichtung der Zahlungsregistrierung** werden die Buchungsinformationen eingerichtet, die beim Buchen automatisch verwendet werden
- **Zahlung buchen** bucht für jeden markierten Posten eine Zahlung und gleicht den Posten aus
- **Als Zahlung mit Mehrfachausgleich buchen** gleicht alle markierten Posten mit einer Zahlung aus (Hierfür müssen die markierten Posten alle zum selben Debitor gehören)

### Kreditor bezahlen
![](https://github.com/BS-Concepts/Office-365-und-Business-Central/blob/master/Bilder/Bezahlvorgang2.PNG)
- In der Ansicht **Kreditorenposten** werden alle Posten angezeigt
- Im Rollencenter "Geschäftsführer" Aktion Zahlungen/Kreditorenzahlungen erstellen werden nur offene Posten angezeigt
- Im Rollencenter "Geschäftsführer" lassen sich über die Kachel **Ausstehende Kreditorenrechnungen** die offenen Kreditorenrechnungen anzeigen
- **Zahlung erstellen** öffnet zunächst den Dialog zur Auswahl der Buchungsinformationen
- automatisches Füllen des Zahlungsausgangs-Buchungsblatts mit einer Zeile pro Kreditor
