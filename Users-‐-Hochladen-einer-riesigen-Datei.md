## Beschreibung des Antipatterns

Die Größe einer Datei für das Hochladen ist unbegrenzt und. Das Hochladen einer zu großen Datei führt zu [...]

## Anleitung für Dozenten (Vorhanden)

Beschreibung dessen, was im Spring PetClinic Microservices-Projekt gemacht wurde und wie das Antipattern vorhanden war.

## Anleitung für Dozenten (Behoben)

Beschreibung dessen, wie das Antipattern behoben wurde und die Musterlösung implementiert wurde.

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
7. Suche oder erstelle eine Datei, die größer als X mb groß ist
8. Click unten rechts auf Add File und wähle die große Datei aus
9. Beobachte das Verhalten der Webseite in DevTools und das Verhalten des Servers in Intellij


Anleitung für Studierende, wie sie das Antipattern im Projekt identifizieren und beobachten können, ohne Hinweise auf die Art des Antipatterns.