# Integration Points (Blocked Threads)
Jeder Integration Point, sei es Socket, Prozess oder REST-API-Aufruf, stellt ein Stabilitätsrisiko da, denn er kann und wird irgendwann hängen. Das System muss also immer auf das Scheitern von Integration Points angemessen reagieren, sonst kann es zu Blocked Threads, Cascading Failure oder ähnliches kommen.

## Anleitung für Dozenten (Vorhanden)
Antipattern wurde hinzugefügt: Die Klinik möchte Kurse anbieten, die die Kunden später buchen können, wie zum Beispiel Erste Hilfe beim Hund. Zu jedem Kurs gibt es einen Betreuer (Vet).
	
Der API Gateway erhält dafür eine neue Aggregat-Methode, die für einen Kurs zuerst die Kurs-Daten aus dem CustomersService läd, und anschließend den betreuenden Vet aus dem VetsService:

```
@GetMapping(value = "/courses/{courseId}")
    public Mono<CourseDetails> getCourseDetails(final @PathVariable int courseId) {
        return customersServiceClient.getCourse(courseId)
            .flatMap(course ->
                vetServiceClient.getInstructor(course.getInstructorId())
                    .map(addInstructorToCourse(course))
            );
}
```
Diese Methode hat aber ein Problem: Ist der VetsService noch bei Eureka als erreichbar registriert, wird für immer auf eine Antwort des VetsService gewartet. Steht dieser also unter starker Last, blockiert auch der Gateway und das Frontend erhält keine Antwort (Blocked Threads). 

Achtung: 
- Die Ergebnisse der Lasttests können, je nachdem wo sie ausgeführt werden, unterschiedliche Ergebnisse liefern und wegen anderer Faktoren ab und zu nicht das erwartete Verhalten zeigen (Netzwerk etc.)
- Die Userzahlen müssen manuell gewählt werden, abhängig von der Hardware.
- Wenn gleichzeitig mehrere Lasttest ausgeführt werden, kann es zu verzerrten Ergebnissen führen.

## Anleitung für Dozenten (Behoben)
Der Fix ist der Einbau eines CircuitBreakers, der das Warten auf den VetsService nach einer gewissen Zeit unterbricht. Dann werden zwar unvollständige Daten geladen, aber es blockiert nichts mehr. Außerdem werden Fehler gefangen und nicht ans Frontend weitergereicht: 
```
@GetMapping(value = "/courses/{courseId}")
  public Mono<CourseDetails> getCourseDetails(final @PathVariable int courseId) {
      return customersServiceClient.getCourse(courseId)
          .flatMap(course ->
              vetServiceClient.getInstructor(course.getInstructorId())
                  .transform(it -> {
                      ReactiveCircuitBreaker cb = cbFactory.create("getCourseDetails");
                      return cb.run(it, throwable -> emptyInstructor(throwable));
                  })
                  .map(addInstructorToCourse(course))
          );
  }

private Mono<InstructorDetails> emptyInstructor(Throwable throwable) {
    return Mono.just(new InstructorDetails());
}
```

## Anleitung für Studierende
#### Ausführung lokal
- Startet die Applikation über Maven oder mit docker compose.
- Achtung für MAC User mit ARM-Chip: Die normalen Docker Images funktionieren nicht gut. Führt stattdessen folgendes aus: 
  ```
  ./mvnw clean install -P buildDocker -Dcontainer.platform="linux/arm64"
  docker compose up
  ```
- Öffne das Petclinic Frontend im Browser und wählt in der Navigationsbar "Courses".
- Wähle einen beliebigen Kurs aus und betrachte die Anzeige.
- Wähle nun eine der folgenden Varianten:
  1. Stellt den VetsService durch Gatling unter Last, sodass er nur noch langsam bis gar nicht anwortet (Die Userzahlen sind abhängig von der Hardware). Geht dafür in den Ordner `Make-Spring-PetClinic-Microservices-Crash/WebApp/make-it-crash-be/src/test/java/lastTesting` und führt den Lasttest `VetsLoadTest` aus. 
  2. Wenn [Sz2](https://github.com/Ivan-Bobrov/Make-Spring-PetClinic-Microservices-Crash/wiki/Sz2:-Unbalanced-Capacities) und [Sz6](https://github.com/Ivan-Bobrov/Make-Spring-PetClinic-Microservices-Crash/wiki/Sz6:-Users-%E2%80%90-Infinite-Loop) noch nicht gefixt sind, führe einmal das [Sz6](https://github.com/Ivan-Bobrov/Make-Spring-PetClinic-Microservices-Crash/wiki/Sz6:-Users-%E2%80%90-Infinite-Loop) durch.
  3. Simuliert langsame Antwortzeiten des VetsService mit Hilfe von Chaos Monkey, indem ihr folgendes Skript im Terminal (im Projektordner) ausführt: ```./scripts/chaos/call_chaos.sh vets attacks_enable_latency watcher_enable_restcontroller```. (Zum Beenden der Chaos-Monkey Scripts könnt ihr ```./scripts/chaos/call_chaos.sh vets attacks_disable watcher_disable``` ausführen.)

- Gehe nun zur Kursübersicht zurück und wählt erneut einen beliebigen Kurs. Gibt es einen Unterschied?

Hinweis: 
- Die Lasttests startet ihr, indem ihr in der Konsole in den Ordner `/Make-Spring-PetClinic-Microservices-Crash/WebApp/make-it-crash-be` wechselt, und folgenden Befehl ausführt: `mvn gatling:test '-Dgatling.simulationClass=lastTesting.VetsLoadTest`
- Die Userzahlen sind in der lokalen Ausführung der Lasttests abhängig von der Hardware. 


#### Ausführung auf der VM
- Erstelle die Tunnels wie in [Vms](https://github.com/Ivan-Bobrov/Make-Spring-PetClinic-Microservices-Crash/wiki/VMs/) erklärt.
- Öffne das Testing Frontend über localhost:8082 im Browser
- Öffne das Petclinic Frontend über localhost:8080 im Browser und wähle in der Navigationsbar "Courses".
- Wähle einen beliebigen Kurs aus und betrachtet die Anzeige.
- Wähle nun eine der folgenden Varianten:
  1. Stelle den VetsService im Testing Frontend unter Last, sodass er langsam bis gar nicht mehr antwortet. Öffne dafür das Testing Frontend unter localhost:8082 und wähle das Szenario mit flexiblen Parametern aus: user: 20 und duration: 30
  2. Wenn [Sz2](https://github.com/Ivan-Bobrov/Make-Spring-PetClinic-Microservices-Crash/wiki/Sz2:-Unbalanced-Capacities) und [Sz6](https://github.com/Ivan-Bobrov/Make-Spring-PetClinic-Microservices-Crash/wiki/Sz6:-Users-%E2%80%90-Infinite-Loop) noch nicht gefixt sind, führe einmal das [Sz6](https://github.com/Ivan-Bobrov/Make-Spring-PetClinic-Microservices-Crash/wiki/Sz6:-Users-%E2%80%90-Infinite-Loop) durch.
  3. //TODO 
- Gehe nun zur Kursübersicht zurück und wählt erneut einen beliebigen Kurs. Gibt es einen Unterschied?