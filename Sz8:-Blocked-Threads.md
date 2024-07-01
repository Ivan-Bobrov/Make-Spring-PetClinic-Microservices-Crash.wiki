# Blocked Threads
Eine Anwendung wie die Spring-Petclinic wäre wenig nützlich, wenn man sie nicht mit mehreren Personen gleichzeitig bedienen könnte. Dafür muss man sich allerdings Gedanken über die Daten machen, die in der Anwendung erzeugt, verändert und gelöscht werden und wie zu jeder Zeit eine konsistente Sicht für alle Nutzer*innen geliefert werden kann.

## Anleitung für Dozenten (Vorhanden)
Das Antipattern wurde eingebaut: Für jedes Tier gibt es eine Krankenakte im System. Damit jeder Mitarbeiter ein Tier nur mit den neuesten Informationen behandelt, soll sichergestellt sein, dass die Akte eines Tieres nur gelesen werden kann, wenn sie gerade von keinem anderen Mitarbeiter der Klinik bearbeitet wird. Dafür wird (ein recht naives) pessimistic locking für die Krankenakte implementiert:
```
private PetRecord tryLock(Integer petId, Integer vetId) {
        PetRecord record = petRecordRepository.findByPetId(petId).orElseThrow(() -> new ResourceNotFoundException("PetRecord " + petId + " not found"));
        if ((record.isLocked() && !record.getLockedBy().equals(vetId)) && record.getLastAccess().after(new Date(System.currentTimeMillis() - EXPIRATION_TIME))) {
            try {
                Thread.sleep(5000);
                tryLock(petId, vetId);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
        record.setLocked(true);
        record.setLockedBy(vetId);
        record.setLastAccess(new Date());
        petRecordRepository.save(record);

        return record;
    }
```
Wird die Krankenakte gerade bearbeitet, bzw. ist das Lock auf der Krankenakte noch nicht expired, so wird nach einer Wartezeit erneut versucht das Lock zu erhalten. Dadurch wird keine Response an das API-Gateway gesendet und Nutzer*innen werden im Frontend nicht darauf hingewiesen, dass die Krankenakte, auf die versucht wird zuzugreifen, gerade von jemand anderem bearbeitet wird. Die Methode im Backend versucht in einer Schleife das Lock zu erhalten und blockiert den Thread, der die Anfrage bearbeitet. 

## Anleitung für Dozenten (Behoben)
Als Fix lassen sich mehrere Ansätze verfolgen. Zunächst einmal sollte man davon absehen, den Locking-Mechanismus so wie hier selbst zu implementieren, sondern diese Funktionalität eher an die Repository-Klassen delegieren, die in Spring Annotationen zum Locken einer Ressource bieten:
```
@Lock(LockModeType.PESSIMISTIC_READ)
@QueryHints({@QueryHint(name = "jakarta.persistence.lock.timeout", value = "3000")})
public Optional<PetRecord> findByPetId(Long petId);
```
Diese Annotation sorgt dafür, dass eine Exception geworfen wird, wenn auf eine gelockte Entität zugegriffen wird. Diese kann in eine Response verpackt und ans API-Gateway gesendet werden, sodass man Nutzer*innen im Frontend darauf hinweisen kann, dass der Zugriff gerade nicht möglich ist.

Eine weitere Möglichkeit wäre die Implementierung eines optimistischen Lockings, wobei die Entität nicht direkt gelockt wird, sondern in ihrem momentanen Zustand mit einer Versionsnummer gespeichert wird. Versucht man nun, die Entität in einer weiteren Transaktion zu verändern, werden die Versionsnummern der zu speichernden und der gespeicherten Entität verglichen und wenn sie sich unterscheiden, dann kann die Transaktion nicht durchgeführt werden.
```
@Lock(LockModeType.OPTIMISTIC_FORCE_INCREMENT)
@QueryHints({@QueryHint(name = "jakarta.persistence.lock.timeout", value = "3000")})
public Optional<PetRecord> findByPetId(Long petId);
```

## Anleitung für Studierende
#### Ausführung lokal
- Startet die Applikation über Maven oder mit docker compose.
- Achtung für MAC User mit ARM-Chip: Die normalen Docker Images funktionieren nicht gut. Führt stattdessen folgendes aus: 
  ```
  ./mvnw clean install -P buildDocker -Dcontainer.platform="linux/arm64"
  docker compose up
  ```
- Öffne das Petclinic in zwei Tabs im Browser und geht in der Navigationsbar auf den Punkt "Pet Records".
- Wähle in einem Tab einen beliebigen Vet aus und klickt auf ein Tier eurer Wahl.
- Wähle in einem zweiten Tab einen anderen Vet aus und klicke auf dassselbe Tier.
- Was passiert im zweiten Tab?


#### Ausführung auf der VM
- Erstelle die Tunnels wie in [Vms](https://github.com/Ivan-Bobrov/Make-Spring-PetClinic-Microservices-Crash/wiki/VMs/) erklärt.
- Öffne das Petclinic Frontend in zwei Tabs über localhost:8080 im Browser und wähle in der Navigationsbar "Pet Records".
- Wähle in einem Tab einen beliebigen Vet aus und klickt auf ein Tier eurer Wahl.
- Wähle in einem zweiten Tab einen anderen Vet aus und klicke auf dassselbe Tier.
- Was passiert im zweiten Tab?

