**Vorhersage verspäteter Zahlungen** ist eine Erweiterung und verwendet ein Vorhersagemodell, das Microsoft in Azure Machine Learning Studio entwickelt und mit Daten von kleinen und mittleren Unternehmen geschult hat.

Die Vorhersage bezieht sich darauf, ob eine Zahlung pünktlich oder verspätet erwartet werden kann.
Aufgrund dieser Vorhersage kann nun zum Beispiel in Verkaufsbelegen eine Vorauszahlung vereinbart werden.

Die Erweiterung ist kostenlos und enthält ein Azure Abonnement mit 30 Minuten Rechenzeit pro Monat.

Die Erweiterung wird in den Dienstverbindungen mit **Einrichtung der Vorhersage verspäteter Zahlungen** aktiviert
![](https://github.com/BS-Concepts/Office-365-und-Business-Central/blob/master/Bilder/Vorhersage_1.PNG)
### Nutzung
Bevor die Vorhersage verwendet werden kann muss zunächst das Standardmodell mit **Ausgewähltes Modell bewerten** bewertet werden. Über die Benachrichtigung kann die Aufgabenwarteschlange aktiviert werden.
Sobald die Erweiterung aktiviert ist, wird im Geschäftsführer-Rollencenter die Kachel **Voraussichtlich verspätete Zahlungen** verfügbar.
Die Kachel (Aktivitäten) zeigt die Anzahl der Zahlungen, die voraussichtlich verspätet sind und zeigt das Fenster Debitorenposten mit den gebuchten Rechnunge.
![](https://github.com/BS-Concepts/Office-365-und-Business-Central/blob/master/Bilder/Vorhersage_2.PNG)

Es werden die folgenden drei Felder berechnet:
- **Vorhersage** gibt an, ob die Zahlung für die Rechnung voraussichtlich verspätet oder pünktlich sein wird.
- **Genauigkeit** zeigt an, wie zuverlässig die Aussage ist. Hoch bedeutet, dass die Aussage zu mindestens 90 % sicher ist. Mittel liegt zwischen 80 und 90 % und niedrig liegt unter 80%.
- **Genauigkeit %** zeigt den tatsächlichen Prozentsatz auf dem die Genauigkeitswertung basiert.

Die Vorhersage kann für Verkaufsangebote, Verkaufsaufträge und Verkaufsrechnugen manuell aufgerufen und ermittelt werden.

Die Vorhersage kann für Debitorenposten manuell oder periodisch aufgerufen und ermittelt werden