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

Anmerkung: Da es bei dem Szenario dazu kommen kann, dass alle zugeordneten Threads mit dem durchlaufen der Endlosschleife beschäftigt sind, wird es erforderlich sein, die Services auf der VM neu zu starten. Möglicherweise werden sich die Studenten diesbezüglich an Sie wenden.

## Anleitung für Studierende

(empfohlene IDE: Intellij)

1. Clone das Projekt
2. Starte das Programm indem du die einzelnen Services nacheinander startest
    1. ConfigServerApplication starten
    2. DiscoveryServerApplication starten
    3. Alle anderen Services starten
4. Im Browser localhost:8080 eingeben
5. Gehe zu _Veterinarians_
6. Zyklus erstellen
    1. Drücke auf einen Vet
    2. Setzte _Available_ status auf nein
    3. Teile den Vet einen _Subsitute_ zu
    4. Wiederhole schritte 6.1-6-3, so dass ein Zyklus von Substitutes entsteht (z.B.: A->B, B->C, C->A)
7. Gehe auf Owners, click auf einen _Owner_, click auf "add visit"
8. Wähle einen Vet, der im Zyklus ist und click auf "add new visit"
9. Beobachte Verhalten
 
Anmerkung: Falls zwischendurch die Services nicht mehr reagieren, könnte es notwendig sein, die Anwendung auf der VM neu zu starten. Wende dich dafür an den Prof.