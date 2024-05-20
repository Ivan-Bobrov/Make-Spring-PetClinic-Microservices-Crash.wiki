## Unbounded Result Sets

### Kurze Beschreibung des Antipatterns
Das Antipattern "Unbounded Result Sets" tritt auf, wenn eine Datenbankabfrage ohne Begrenzung der Ergebnismenge durchgeführt wird. Dies kann zu erheblichen Leistungsproblemen führen, insbesondere wenn die Datenmenge groß ist.

---

### Anleitung für Dozenten (Vorhanden)

*Beschreibung dessen, was im Spring PetClinic Microservices-Projekt gemacht wurde und wie das Antipattern vorhanden war:*

Im ursprünglichen Spring PetClinic Microservices-Projekt wurden Abfragen ohne Paging durchgeführt. Dies führte dazu, dass alle Ergebnisse auf einmal zurückgegeben wurden, was die Leistung beeinträchtigen konnte.

Beispiel im OwnerResource-Controller:
```java
@GetMapping
public List<Owner> findAll() {
    return ownerRepository.findAll();
}
```

Diese Methode ruft alle Besitzer aus der Datenbank ab, ohne die Anzahl der zurückgegebenen Ergebnisse zu begrenzen.

---

### Anleitung für Dozenten (Behoben)

*Beschreibung dessen, wie das Antipattern behoben wurde und die Musterlösung implementiert wurde:*

Um das Problem zu beheben, wurde Paging implementiert, sodass nur eine begrenzte Anzahl von Ergebnissen pro Abfrage zurückgegeben wird.

Fix im OwnerResource-Controller:
```java
@GetMapping
public Page<Owner> findAll(
    @RequestParam(defaultValue = "0") int page,
    @RequestParam(defaultValue = "10") int size,
    @RequestParam(defaultValue = "lastName") String sortBy) {
    Pageable pageable = PageRequest.of(page, size, Sort.by(sortBy));
    Page<Owner> result = ownerRepository.findAll(pageable);
    log.info("Page number: {}, Page size: {}, Total elements: {}", page, size, result.getTotalElements());
    return result;
}
```

Durch diese Änderungen werden die Ergebnisse paginiert zurückgegeben, was die Leistung der Anwendung verbessert.

---

### Anleitung für Studierende

(empfohlene IDE: Intellij)

1. *Clone das Projekt:*
   - Clone das Projekt-Repository von GitHub.

2. *Starte das Programm indem du die einzelnen Services nacheinander startest:*
   - ConfigServerApplication starten.
   - DiscoveryServerApplication starten.
   - Alle anderen Services starten.

3. *Im Browser localhost:8080 eingeben:*
   - Öffne den Browser und gehe zu localhost:8080.

4. *Click oben auf Owners -> All:*
   - Es sollte eine Liste an Tierbesitzern angezeigt werden.

5. *Beobachte die Ladezeit:*
   - Beobachte, wie lange es dauert, bis die Seite vollständig geladen ist.

6. *Simuliere eine große Datenmenge:*
   - Erhöhe die Anzahl der Besitzer in der Datenbank, um die Liste zu vergrößern.
   - Dies kann durch Hinzufügen von Dummy-Daten geschehen.

7. *Beobachte das Verhalten der Webseite und des Servers:*
   - Überwache die Ladezeiten und die Ressourcenauslastung der Webseite und des Servers.

