## Beschreibung des Antipatterns

Tierärzte können andere vertreten. Wenn ein Termin mit einem unverfügbaren Tierarzt gebucht wird, wird stattdessen der Vertreter dem Termin zugewiesen. Es gibt aber keine Beschränkung, einen Zyklus von Vertretern zu erstellen. So können unendliche Schleifen im Backend entstehen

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
5. Click oben auf Owners -> All (Es soll eine Liste an Tierbesitzern angezeigt werden. Falls nicht, warte ein wenig und erfrische die Seite)
6. Click auf einen beliebigen Besitzer
7. Suche oder erstelle eine Datei, die größer als X MB groß ist
8. Click unten rechts auf Add File und wähle die große Datei aus
9. Beobachte das Verhalten der Webseite in DevTools und das Verhalten des Servers in Intellij