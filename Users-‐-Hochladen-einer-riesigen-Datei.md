## Beschreibung des Antipatterns

Die Größe einer Datei ist für das Hochladen unbegrenzt. Das Hochladen einer zu großen Datei führt dazu, dass die Service zu sehr belastet wird und nicht mehr reagieren kann.

## Anleitung für Dozenten (Vorhanden)

### PetFile

* Erstellen der Backend-Entität `PetFile`, als auch der Frontend-Componente `PetFiles`
* Ergänzungen in den Dateien, die damit verbunden sind
* Das ist ein neues Feature, welches dem Nutzer erlaubt, eine Datei mit Informationen für ein Haustier hochzuladen

### Breaking Point

* `petFiles.controller.js` (api-gateway service):
  * `uploadFile()` überprüft nicht die Datei und sendet diese bedingungslos an den Server
  * Zeilen 62-71: Ein nach 5 Sekunden erfolgsloses Hochladen einer Datei führt zu einem wiederholtem Versuch des Hochladens. Dadurch wird der Server endlos belastet
* `PetResource.java` (customers service):
  * `HandleFileUpload()` überprüft nicht die Datei und versucht diese bedingungslos zu verarbeiten
* customers service wird wegen der Belastung zu langsam und funktionsunfähig

## Anleitung für Dozenten (Behoben)

`petFiles.controller.js` (api-gateway service): die `uploadFile()` Funktion erlaubt nur noch PDF-Dateien, die bis zu 5MB groß sind.

## Anleitung für Studierende

(empfohlene IDE: Intellij)

1. Clone das Projekt
2. Starte das Programm indem du die einzelnen Services nacheinander startest
    1. ConfigServerApplication starten
    2. DiscoveryServerApplication starten
    3. Alle anderen Services starten
4. Im Browser localhost:8080 eingeben
5. Click oben auf Owners -> All (Es soll eine Liste an Tierbesitzern angezeigt werden. Falls nicht, warte ein wenig und refreshe die Seite)
6. Click auf einen beliebigen Besitzer (Owner)
7. Suche oder erstelle eine Datei, die größer als 1 GB groß ist (Hierfür empfehlen sich .exe Dateien und Videos)
8. Click unten rechts auf Add File und wähle die große Datei aus
9. Beobachte das Verhalten der Webseite in DevTools und das Verhalten des Servers in Intellij Tipp: Manchmal tritt ein richtiger Effekt erst auf, wenn man mehrfach auf den "Add File"-Button geklickt hat. 