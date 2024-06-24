# Slow Responses

Kurze Beschreibung des Antipatterns:

Das Antipattern "Slow Responses" tritt auf, wenn ein Service Anfragen nicht innerhalb einer akzeptablen Zeit beantworten kann. Dies führt zu einer schlechten Benutzererfahrung und kann andere Teile des Systems negativ beeinflussen, insbesondere in einer Microservices-Architektur.

---

## Anleitung für Dozenten (Vorhanden)

*Beschreibung dessen, was im Spring PetClinic Microservices-Projekt gemacht wurde und wie das Antipattern vorhanden war:*

Im Spring PetClinic Microservices-Projekt wurde absichtlich eine große Anzahl von Tierärzten (10.000) in die Datenbank eingefügt, um langsame Antwortzeiten zu simulieren. Dies wurde durch eine Konfigurationsdatei realisiert, die die Datenbank mit den zusätzlichen Einträgen füllte:

```java
package org.springframework.samples.petclinic.vets.config;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Component;

import javax.sql.DataSource;
import java.util.Random;

@Component
public class DatabaseDataInitilizer {

    private final JdbcTemplate jdbcTemplate;
    private final Random random = new Random();

    public DatabaseDataInitilizer(DataSource dataSource) {
        this.jdbcTemplate = new JdbcTemplate(dataSource);
        init();
    }

    private void init() {
        int numberOfInserts = 10000;
        String[] firstNames = {"Alice", "Bob", "Emma", "David", "Olivia", "Ethan", "Sophia", "Michael", "Ava", "Daniel", "Isabella", "Matthew", "Mia", "James", "Charlotte", "Alexander", "Amelia", "Benjamin", "Harper", "William"};
        String[] lastNames = {"Smith", "Johnson", "Williams", "Brown", "Jones", "Garcia", "Miller", "Davis", "Rodriguez", "Martinez", "Hernandez", "Lopez", "Gonzalez", "Wilson", "Anderson", "Thomas", "Taylor", "Moore", "Jackson", "Martin"};

        for (int i = 0; i < numberOfInserts; i++) {
            String firstName = firstNames[random.nextInt(firstNames.length)];
            String lastNameBase = lastNames[random.nextInt(lastNames.length)];

            // Check if the last name already exists
            String countSql = "SELECT COUNT(*) FROM vets WHERE last_name LIKE ?";
            int count = jdbcTemplate.queryForObject(countSql, new Object[]{lastNameBase + "%"}, Integer.class);

            // If count is greater than 0, append the count to the last name
            String lastName = count > 0 ? lastNameBase + (count + 1) : lastNameBase;

            String sql = String.format("INSERT INTO vets (first_name, last_name) VALUES ('%s', '%s');",
                firstName, lastName);
            jdbcTemplate.execute(sql);
        }
    }
}
```

Zusätzlich wurde Chaos Monkey aktiviert, um die Stabilität des Systems weiter zu beeinträchtigen:

```sh
case $1 in
    vets)
        PORT=49174
        ;;
    attacks*)
        (cd "${ROOT_DIR}" && curl "http://localhost:${PORT}/actuator/chaosmonkey/assaults" -H "Content-Type: application/json" --data @"${1}".json --fail)
```

Ein Beispiel für eine Methode, die von langsamen Antworten betroffen ist, findet sich im `VetResource`-Controller:

```java
@GetMapping
@Cacheable("vets")
public List<Vet> showResourcesVetList() {
    System.out.println("!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!");
    return vetRepository.findAll();
}
```






## Anleitung für Dozenten (Behoben)

### Beschreibung dessen, wie das Antipattern behoben wurde und die Musterlösung implementiert wurde:

Um das Problem der langsamen Antworten zu beheben, wurden mehrere Maßnahmen ergriffen:

1. **Hinzufügen von @EnableCaching:** Die Annotation `@EnableCaching` wurde in der `VetsServiceApplication`-Klasse hinzugefügt, um das Caching zu aktivieren.

    ```java
    @EnableDiscoveryClient
    @SpringBootApplication
    @EnableConfigurationProperties(VetsProperties.class)
    @EnableCaching
    public class VetsServiceApplication {
    
        public static void main(String[] args) {
            SpringApplication.run(VetsServiceApplication.class, args);
        }
    }
    ```

2. **Konfigurieren des Cache-Managers:** Die Methode `cacheManager` in der `CacheConfig`-Klasse wurde angepasst, um einen Cache-Manager mit spezifischen Einstellungen zu erstellen.

    ```java
    @Bean
    public CacheManager cacheManager() {
        CaffeineCacheManager cacheManager = new CaffeineCacheManager();
        cacheManager.setCaffeine(Caffeine.newBuilder()
            .expireAfterWrite(30, TimeUnit.MINUTES)
            .maximumSize(1000));
        return cacheManager;
    }
    ```

3. **Hinzufügen der @Cacheable-Annotation:** Die Annotation `@Cacheable("vets")` wurde in der `VetResource`-Klasse hinzugefügt, um das Caching für die Liste der Tierärzte zu aktivieren.

4. **Fix im VetResource-Controller:**

    ```java
    @GetMapping
    @Cacheable("vets")
    public List<Vet> showResourcesVetList() {
        System.out.println("!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!");
        return vetRepository.findAll(); // Verbesserung durch optimierte Abfragen und Caching
    }
    ```

Durch diese Maßnahmen wurden die Antwortzeiten signifikant verbessert, indem häufig angefragte Daten im Cache gespeichert und wiederverwendet werden, anstatt sie jedes Mal erneut aus der Datenbank abzurufen.

---


## Anleitung für Studierende

(empfohlene IDE: Intellij)

Anleitung für Studierende, wie sie das Antipattern im Projekt identifizieren und beobachten können, ohne Hinweise auf die Art des Antipatterns:

1. **Clone das Projekt:**
   - Clone das Projekt-Repository von GitHub.

2. **Starte das Programm, indem du die einzelnen Services nacheinander startest:**
   - ConfigServerApplication starten.
   - DiscoveryServerApplication starten.
   - Alle anderen Services starten.

3. **Im Browser localhost:8080 eingeben:**
   - Öffne den Browser und gehe zu localhost:8080.

4. **Click oben auf Vets -> All:**
   - Es sollte eine Liste von Tierärzten angezeigt werden.


5. **Erfasse die Ladezeit und die Ressourcennutzung:**
   - Beobachte, wie lange es dauert, bis die Seite vollständig geladen ist.
   - Öffne die DevTools im Browser (F12 oder Rechtsklick -> Untersuchen) und überwache die Netzwerkaktivität.

6. **Simuliere eine große Datenmenge:**
   - Erhöhe die Anzahl der Tierärzte in der Datenbank, um die Liste zu vergrößern. Dies kann durch Hinzufügen von Dummy-Daten geschehen.

7. **Beobachte das Verhalten der Webseite und des Servers:**
   - Überwache die Ladezeiten und die Ressourcennutzung der Webseite und des Servers.
   - Überprüfe die Serverlogs in Intellij auf mögliche Warnungen oder Fehler.

8. **Caching überprüfen:**
   - Lade die Seite mit der Liste der Tierärzte mehrmals neu und beobachte, ob sich die Ladezeit verbessert.
   - Überprüfe die Konsole und die Logs auf Hinweise darauf, dass Daten aus dem Cache geladen werden.
   - Achte auf den HTTP-Statuscode und die Größe der geladenen Daten in den DevTools, um sicherzustellen, dass der Cache verwendet wird.
   - Überprüfe die Konsolenausgabe, um zu sehen, ob der Text "Fetching vets from the database..." bei jedem Laden der Seite ausgegeben wird. Wenn der 
     Text nicht immer angezeigt wird, bedeutet dies, dass der Cache erfolgreich verwendet wird.