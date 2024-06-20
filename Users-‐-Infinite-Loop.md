## Beschreibung des Antipatterns

Tierärzte können nicht immer rund um die Uhr verfügbar sein, manchmal braucht es eine Vertretung. Auf der Website lässt sich die Verfügbarkeit eines Tierarztes und sein Vertreter einstellen. Wenn ein Termin mit einem nicht verfügbaren Tierarzt gebucht wird, wird stattdessen der Vertreter dem Termin zugewiesen. Es gibt aber keine Beschränkung, einen Zyklus von Vertretern zu erstellen. So können unendliche Schleifen im Backend entstehen.

## Anleitung für Dozenten (Vorhanden)

### Vet

Im Backend:
* Die `Vet` Entität wurde mit zwei Attributen ergänzt: `boolean: available` und 'Vet substitute`
Im Frontend:
* In der Service api-gateway wurde die Komponente Vet-Details erstellt, die es ermöglicht die Infos bzw. Attribute `available` und `substitute` zu ändern

### Breaking Point

* In `visits.controller.js` (api-gateway-service) wird die POST Anfrage an das Backend geschickt, um einen Visit zu buchen
* In `VetResource.java` (vets-service) enthält die `choseVet`-Methode die Logik, die einen Tierarzt dem Termin zuweist. Dort befindet sich die Schleife die bei einem Vertreterzyklus unendlich läuft.

## Anleitung für Dozenten (Behoben)

* In `VetResource.java` wurde die `choseVet`-Methode so, verändert, dass keine unendliche Schleife mehr entstehen kann
* Gibt es einen Zyklus, welcher entsteht, wenn alle Vets im Zyklus unavailable sind, dann wird früher abgebrochen und kein Vet returned
* Das Frontend verarbeitet die Fehlende Rückgabe, indem es eine Nachricht anzeigt, dass der Vet nicht verfügbar ist

## Anleitung für Studierende

(empfohlene IDE: Intellij)

1. Clone das Projekt
2. Starte das Programm indem du die einzelnen Services nacheinander startest
    1. ConfigServerApplication starten
    2. DiscoveryServerApplication starten
    3. Alle anderen Services starten
4. Im Browser localhost:8080 eingeben
5. Click oben auf Vets, eventuell dauert es ein wenig, bis die Tierärzte geladen werden
6. Klicke auf den Namen eines Tierarztes, nun landest du bei seinem Profil
7. Stelle einen beliebigen Tierarzt (z.B. James) als nicht verfügbar ein (Checkbox) und suche dir im Drop-Down-Menü einen beliebigen Vertreter (z.B. Helen) aus, merke dir den Vertreter
8. Gehe zurück zu der Liste von Tieärzten (unter dem Reiter Vets)
9. Wähle nun den Namen des Vertreters (im Beispiel Helen) auf der Liste aus. In seinem Profil stellst du ebenfalls nicht verfügbar ein und suchst im Drop-Down-Menü nach dem ersten Tierarzt (im Beispiel James)
10. Gehe zu Owners -> All, wähle einen beliebigen Owner aus und gehe auf add visit. 
11. Erstelle einen Termin mit einer Beschreibung und einem Titel und einem der beiden Tierärzte, die du eben verändert hast (z.B. Helen oder James)
12. Wenn du jetzt auf "add visit" klickst solltest du etwas feststellen... 