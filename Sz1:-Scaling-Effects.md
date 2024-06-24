# Scaling Effects

Architekturen und Skalierungen, die in kleinen Umgebungen gut funktionieren, könnten langsamer werden oder sogar vollständig scheitern, wenn sie auf Produktionsgrößen übertragen werden.

## Anleitung für Dozenten (Vorhanden)
Das Antipattern wurde hinzugefügt, indem die Threadanzahlen der Services manipuliert worden sind: 
- Der Config-Server zieht Configuration aus einem Git Repository: https://github.com/Lon3035/make-spring-petclinic-microservices-config-crash
- Zuvor erhielten Customer, Vets und Visits Services die gleiche (default) Threadanzahl von 200.
- Vets erhält nun einen maximalen Threadcount von 1 mit: 
```﻿
server: 
  tomcat:
    threads:
      max: 1
```
- Im Deployment auf der VM wird darüber hinaus dem VetService über das docker-compose.vm2.yml File weniger Hardware Ressourcen zugeteilt. Dies müsste für andere Hardware ggf. angepasst werden, um das gewünschte Verhalten zu erzeugen.
```﻿
 vets-service:
   ...
   deploy:
      resources:
        limits:
          cpus: '0.3'
          memory: 512M 
```

**Zu beobachtendes Verhalten:** 

Unter steigender Last sollte nun der Vets-Service schlechtere Performance zeigen als der Customer-Service, Beispiel:

| Users | Mean Response Times (ms) Customers | Mean Response Times (ms) Vets |
|-------|------------------------------------|-------------------------------|
| 200   | 19  18  18                         | 17   17   18                  |
| 400   | 24  22  22                         | 25   24   23                  |
| 600   | 28  31  27                         | 66   105  85                  |
| 800   | 300 415 326                        | 3783 3999 3448                |

Achtung: 
- Zeigen beide Services ähnlich schlechte Performance, dann ist die Userzahl so hoch, dass der Gateway oder die Hardware, nicht die Services, überlastet sind. 
- Die Ergebnisse der Lasttests können, je nachdem wo sie ausgeführt werden, unterschiedliche Ergebnisse liefern und wegen anderer Faktoren ab und zu nicht das erwartete Verhalten zeigen (Netzwerk etc.)
- Die Userzahlen müssen manuell gewählt werden, abhängig von der Hardware.
- Wenn gleichzeitig mehrere Lasttest ausgeführt werden, kann es zu verzerrten Ergebnissen führen.
- Dieser Test spricht dieselben Schnittstellen an wie Unbounded Resultset.


## Anleitung für Dozenten (Behoben)

Die ursprüngliche Threadanzahl wird wiederhergestellt und beide Services erhalten im Deployment gleiche Hardware Ressourcen. Unter steigender Last sollte nun der Vets-Service und der Customer-Service ähnliche Performance zeigen (ggf. ist der Vets-Service schneller, weil er i.d.R. weniger Daten laden muss).

## Anleitung für Studierende
#### Ausführung lokal
- Startet die Applikation über Maven oder mit docker compose.
- Achtung für MAC User mit ARM-Chip: Die normalen Docker Images funktionieren nicht gut. Führt stattdessen folgendes aus: 
  ```
  ./mvnw clean install -P buildDocker -Dcontainer.platform="linux/arm64"
  docker compose up
  ```
- Geht in den Ordner `Make-Spring-PetClinic-Microservices-Crash/WebApp/make-it-crash-be/src/test/java/lastTesting`
- Betrachtet die Lasttests `CustomersLoadTest` und `VetsLoadTest` und die Schnittstellen, die darin unter Last gestellt werden.
- Führt nun die Lasttests durch: 
   - Beginnt mit dem `CustomersLoadTest`:
     - Führt den Test mit einer geringen Useranzahl mehrmals aus (Aufwärmen)
     - Führt den Test anschließend mit unterschiedlichen Useranzahlen durch. Beginnt dabei mit einer geringen Userzahl und steigert diese. Führt einen Test mit der gleichen Userzahl am besten mehrfach aus, bis die mean response time sich eingependelt hat.
   - Führt nun den `VetsLoadTest` mit den gleichen Userzahlen aus. Vergesst auch hier nicht das Aufwärmen und mehrfache Ausführen.
   - Betrachtet die Ergebnisse für die steigenden Userzahlen. Sind Unterschiede in der Performance der unter Last gestellten Services zu erkennen? 

Hinweis: 
- Die Lasttests startet ihr, indem ihr in der Konsole in den Ordner `/Make-Spring-PetClinic-Microservices-Crash/WebApp/make-it-crash-be` wechselt, und folgenden Befehl ausführt:
   - für VetsLoadTest: `mvn gatling:test '-Dgatling.simulationClass=lastTesting.VetsLoadTest`
   - für CustomersLoadTest: `mvn gatling:test '-Dgatling.simulationClass=lastTesting.CustomersLoadTest`
- Die Userzahlen sind in der lokalen Ausführung der Lasttests abhängig von der Hardware. 

#### Ausführung auf der VM
- Erstelle die Tunnel wie in [Vms](https://github.com/Ivan-Bobrov/Make-Spring-PetClinic-Microservices-Crash/wiki/VMs/_edit) erklärt.
- Öffne das Testing Frontend über localhost:8082 im Browser
- Wähle Im Frontend das Szenario mit flexiblen Parametern aus und führt zwei verschiedene Tests durch:
  - 1: CustomersService
    - user: 20
    - duration: 30
    - Führt diesen Test einmal zum Aufwärmen aus. Dann wiederholt den Test mit den gleichen Parametern oder schraubt die Userzahl noch etwas hoch.
  - 2: VetsService
    - user: 20
    - duration: 30
    - Führt diesen Test einmal zum Aufwärmen aus. Dann wiederholt den Test mit den gleichen Parametern oder schraubt die Userzahl noch etwas hoch.
- Vergleicht die mean response time der beiden Services. Fällt etwas auf?
