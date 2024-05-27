## Unbounded Result Sets

*Kurze Beschreibung des Antipatterns*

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

Zusätzlich wurden Änderungen im Frontend vorgenommen, um das Paging zu unterstützen.

#### Änderungen im `owner-list.controller.js`

```javascript
angular.module('ownerList')
    .controller('OwnerListController', ['$http', function ($http) {
        var self = this;

        self.currentPage = 0;
        self.pageSize = 50;

        self.loadOwners = function() {
            $http.get(`api/customer/owners?page=${self.currentPage}&size=${self.pageSize}`).then(function (resp) {
                self.owners = resp.data.content;
                self.totalPages = resp.data.totalPages;
            });
        };

        self.nextPage = function() {
            if (self.currentPage < self.totalPages - 1) {
                self.currentPage++;
                self.loadOwners();
            }
        };

        self.prevPage = function() {
            if (self.currentPage > 0) {
                self.currentPage--;
                self.loadOwners();
            }
        };

        self.loadOwners(); // initial load
    }]);
```

#### Änderungen im `owner-list.template.html`

```html
<div class="paging-buttons">
    <button ng-disabled="$ctrl.currentPage === 0" ng-click="$ctrl.prevPage()">Previous</button>
    <span>Page {{$ctrl.currentPage + 1}} of {{$ctrl.totalPages}}</span>
    <button ng-disabled="$ctrl.currentPage === $ctrl.totalPages - 1" ng-click="$ctrl.nextPage()">Next</button>
</div>
```

Weitere Änderungen im Backend zur Unterstützung des Paging:

#### Änderungen im `ApiGatewayController`

```java
@GetMapping(value = "owners/{ownerId}")
@Retry(name = "getOwnerDetails", fallbackMethod = "fallbackGetOwnerDetails")
public Mono<OwnerDetails> getOwnerDetails(final @PathVariable int ownerId) {
    Mono<OwnerDetails> ownerMono = customersServiceClient.getOwner(ownerId)
        .transform(it -> {
            ReactiveCircuitBreaker cb = cbFactory.create("getOwnerDetails");
            return cb.run(it, throwable -> Mono.empty());
        });

    Mono<Visits> visitsMono = ownerMono.flatMap(owner ->
        visitsServiceClient.getVisitsForPets(owner.getPetIds())
            .transform(it -> {
                ReactiveCircuitBreaker cb = cbFactory.create("getOwnerDetails");
                return cb.run(it, throwable -> emptyVisitsForPets());
            })
    );

    return ownerMono.zipWith(visitsMono, this::combineOwnerWithVisits);
}

private OwnerDetails combineOwnerWithVisits(OwnerDetails owner, Visits visits) {
    owner.getPets()
        .forEach(pet -> pet.getVisits()
            .addAll(visits.getItems().stream()
                .filter(v -> v.getPetId() == pet.getId())
                .collect(Collectors.toList()))
        );
    return owner;
}
```

#### Änderungen im `vet-list.controller.js`

```javascript
angular.module('vetList')
    .controller('VetListController', ['$http', function ($http) {
        var self = this;

        self.currentPage = 0;
        self.pageSize = 50;

        self.loadVets = function() {
            $http.get(`api/vet/vets?page=${self.currentPage}&size=${self.pageSize}`).then(function (resp) {
                self.vetList = resp.data.content;
                self.totalPages = resp.data.totalPages;
            });
        };

        self.nextPage = function() {
            if (self.currentPage < self.totalPages - 1) {
                self.currentPage++;
                self.loadVets();
            }
        };

        self.prevPage = function() {
            if (self.currentPage > 0) {
                self.currentPage--;
                self.loadVets();
            }
        };

        self.loadVets(); // initial load
    }]);
```

#### Änderungen im `vet-list.template.html`

```html
<div class="paging-buttons">
    <button ng-disabled="$ctrl.currentPage === 0" ng-click="$ctrl.prevPage()">Previous</button>
    <span>Page {{$ctrl.currentPage + 1}} of {{$ctrl.totalPages}}</span>
    <button ng-disabled="$ctrl.currentPage === $ctrl.totalPages - 1" ng-click="$ctrl.nextPage()">Next</button>
</div>
```

Durch diese Änderungen werden die Ergebnisse paginiert zurückgegeben, was die Leistung der Anwendung verbessert.

---

### Anleitung für Studierende

(empfohlene IDE: Intellij)

1. **Clone das Projekt:**
   - Clone das Projekt-Repository von GitHub.

2. **Starte das Programm, indem du die einzelnen Services nacheinander startest:**
   - ConfigServerApplication starten.
   - DiscoveryServerApplication starten.
   - Alle anderen Services starten.

3. **Im Browser localhost:8080 eingeben:**
   - Öffne den Browser und gehe zu localhost:8080.

4. **Click oben auf Owners -> All:**
   - Es sollte eine Liste an Tierbesitzern angezeigt werden. Falls nicht, warte ein wenig und erfrische die Seite.

5. **Click auf einen beliebigen Besitzer:**
   - Wähle einen Besitzer aus der Liste.

6. **Erfasse die Ladezeit und die Ressourcennutzung:**
   - Beobachte, wie lange es dauert, bis die Seite vollständig geladen ist.
   - Öffne die DevTools im Browser (F12 oder Rechtsklick -> Untersuchen) und überwache die Netzwerkaktivität.

7. **Simuliere eine große Datenmenge:**
   - Erhöhe die Anzahl der Besitzer in der Datenbank, um die Liste zu vergrößern.
   - Dies kann durch Hinzufügen von Dummy-Daten geschehen.

8. **Beobachte das Verhalten der Webseite und des Servers:**
   - Überwache die Ladezeiten und die Ressourcenauslastung der Webseite und des Servers.
   - Überprüfe die Serverlogs in Intellij auf mögliche Warnungen oder Fehler.

9. **Überprüfe die Paging-Funktionalität im Frontend:**
   - Stelle sicher, dass das Frontend Paging unterstützt.
   - Teste das Wechseln zwischen Seiten mit der Schaltfläche "Next" und "Previous", um sicherzustellen, dass nur eine begrenzte Anzahl von Einträgen pro Seite angezeigt wird.
   - Achte darauf, dass die Gesamtzahl der Seiten korrekt angezeigt wird und die Navigation zwischen den Seiten reibungslos verläuft.
```
