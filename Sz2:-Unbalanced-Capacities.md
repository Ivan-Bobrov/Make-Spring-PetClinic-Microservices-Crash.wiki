# Unbalanced Capacities

Als Sonderform der Scaling Effects, handelt es sich hierbei um unpassende Verhältnisse zwischen zwei Systemkomponenten. Dadurch kann es dazu kommen, dass eine Komponente die andere mit Anfragen überflutet.

## Anleitung für Dozenten (Vorhanden)
Das Antipattern wurde hinzugefügt, indem die Threadanzahlen der Services manipuliert worden sind: 
- Der Config-Server zieht Configuration aus einem Git Repository: https://github.com/Lon3035/make-spring-petclinic-microservices-config-crash
- Zuvor erhielten Customer, Vets und Visits Services die gleiche (default) Threadanzahl von 200.
- Visits erhält nun einen maximalen Threadcount von 1 mit: 
```﻿
server: 
  tomcat:
    threads:
      max: 1
```
- Im Deployment auf der VM wird darüber hinaus dem VisitsService über das docker-compose.vm2.yml File weniger Hardware Ressourcen zugeteilt. Dies müsste für andere Hardware ggf. angepasst werden, um das gewünschte Verhalten zu erzeugen.
```﻿
 visits-service:
   ...
   deploy:
      resources:
        limits:
          cpus: '0.3'
          memory: 512M 
```


**Zu beobachtendes Verhalten:** 

Es wird die Aggregat-Methode `getOwnerDetails` des API Gateways getestet. Dabei werden zuerst der Customer-, dann der Visits-Service vom API Gateway angesprochen.
Da der Customers-Service durch mehr Threads schneller auf Anfragen reagieren kann, wird der Visits-Service überflutet und kommt nicht hinterher. 
Der API Gateway enthält einen Circuitbreaker, wodurch es bei Timeout dazu kommt, dass die Daten vom Visits-Service nicht geladen werden, die vom Customer-Service aber schon (Owner Daten und seine Haustiere werden geladen, die Visits der Haustiere aber nicht).

Achtung: 
- Zeigen beide Services ähnlich schlechte Performance, dann ist die Userzahl so hoch, dass der Gateway oder die Hardware, nicht die Services, überlastet sind. 
- Die Ergebnisse der Lasttests können, je nachdem wo sie ausgeführt werden, unterschiedliche Ergebnisse liefern und wegen anderer Faktoren ab und zu nicht das erwartete Verhalten zeigen (Netzwerk etc.)
- Die Userzahlen müssen manuell gewählt werden, abhängig von der Hardware.


## Anleitung für Dozenten (Behoben)

Die ursprüngliche Threadanzahl wird wiederhergestellt und die Services erhalten gleiche Hardware Ressourcen im Deployment. Unter steigender Last sollten alle Daten des Besitzers inkl. Visits seiner Haustiere geladen werden (auch wenn das unter Last ggf. einen Moment dauert).

## Anleitung für Studierende
#### Ausführung lokal
- Startet die Applikation über Maven oder mit docker compose.
- Achtung für MAC User mit ARM-Chip: Die normalen Docker Images funktionieren nicht gut. Führt stattdessen folgendes aus: 
  ```
  ./mvnw clean install -P buildDocker -Dcontainer.platform="linux/arm64"
  docker compose up
  ```
- Geht in den Ordner `Make-Spring-PetClinic-Microservices-Crash/WebApp/make-it-crash-be/src/test/java/lastTesting`
- Betrachtet den Lasttest `OwnerInformationLoadTest` und die Schnittstellen, die darin unter Last gestellt werden.
- Führt nun das Lasttesten durch: 
   - Führt den Lastest mit unterschiedlichen Userzahlen durch. Beginnt dabei mit einer geringen Userzahl und steigert diese.
   - Während der Lasttest läuft, versucht auf der Website die Owner Informationen von "Jean Coleman" zu laden.
   - Jean Coleman sollte 2 Haustiere haben, die jeweils 2 Visits haben. Steigert die Userzahlen solange, bis ihr seltsames Verhalten beobachten könnt.

Hinweis: 
- Die Lasttests startet ihr, indem ihr in der Konsole in den Ordner `/Make-Spring-PetClinic-Microservices-Crash/WebApp/make-it-crash-be` wechselt, und folgenden Befehl ausführt: `mvn gatling:test '-Dgatling.simulationClass=lastTesting.OwnerInformationLoadTest`
- Die Userzahlen sind in der lokalen Ausführung der Lasttests abhängig von der Hardware. 

#### Ausführung auf der VM
- Erstelle die Tunnel wie in [Vms](https://github.com/Ivan-Bobrov/Make-Spring-PetClinic-Microservices-Crash/wiki/VMs/_edit) erklärt.
- Öffne das Testing Frontend über localhost:8082 im Browser
- Wähle Im Frontend das Szenario mit flexiblen Parametern aus und führt einen Test durch:
  - Service: Owners-Information
  - user: 20
  - duration: 30
- Gehe, während der Test läuft, auf das Petclinic Frontend. Versucht auf der Website die Owner Informationen von "Jean Coleman" zu laden. Jean Coleman sollte 2 Haustiere haben, die jeweils 2 Visits haben. 
