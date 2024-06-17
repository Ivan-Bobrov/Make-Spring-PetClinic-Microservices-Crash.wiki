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

Ein Gatling-Skript wurde hinzugefügt, um die Lasttests durchzuführen und die langsamen Antwortzeiten der Anwendung unter hoher Last zu verdeutlichen:

```java
public class FrontendUsageSimulation extends Simulation {
    HttpProtocolBuilder httpProtocol = http.baseUrl("http://localhost:8080")
        .acceptHeader("application/json")
        .contentTypeHeader("application/json");

    ScenarioBuilder frontendUsageScenario = scenario("Frontend Usage")
        .exec(http("Request 1").get("/"))
        .pause(1, 3); // Pause von 1 bis 3 Sekunden nach jeder Anfrage

    {
        setUp(
            frontendUsageScenario.injectOpen(constantUsersPerSec(200).during(30))
        ).protocols(httpProtocol);
    }
}
```

---

## Anleitung für Dozenten (Behoben)

*Beschreibung dessen, wie das Antipattern behoben wurde und die Musterlösung implementiert wurde:*

Um das Problem der langsamen Antworten zu beheben, wurden mehrere Maßnahmen ergriffen:

1. **Optimierung der Datenbankabfragen**: Die Datenbankabfragen wurden optimiert, um die Abfragezeiten zu verkürzen.
2. **Caching**: Ein Caching-Mechanismus wurde implementiert, um häufige Anfragen schneller zu beantworten.
3. **Lasttests**: Die Anwendung wurde mittels Gatling auf ihre Leistung unter Last überprüft und die entsprechenden Optimierungen vorgenommen.

Fix im `VetResource`-Controller:

```java
@GetMapping
@Cacheable("vets")
public List<Vet> showResourcesVetList() {
    System.out.println("!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!");
    return vetRepository.findAll(); // Verbesserung durch optimierte Abfragen und Caching
}
```

### Gatling Lasttest Skript

Das aktualisierte Gatling-Skript zur Überprüfung der verbesserten Leistung:

```java
public class FrontendUsageSimulation extends Simulation {
    HttpProtocolBuilder httpProtocol = http.baseUrl("http://localhost:8080")
        .acceptHeader("application/json")
        .contentTypeHeader("application/json");

    ScenarioBuilder frontendUsageScenario = scenario("Frontend Usage")
        .exec(http("Request 1").get("/"))
        .pause(1, 3); // Pause von 1 bis 3 Sekunden nach jeder Anfrage

    {
        setUp(
            frontendUsageScenario.injectOpen(constantUsersPerSec(200).during(30))
        ).protocols(httpProtocol);
    }
}
```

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

5. **Click auf einen beliebigen Tierarzt:**
   - Wähle einen Tierarzt aus der Liste.

6. **Erfasse die Ladezeit und die Ressourcennutzung:**
   - Beobachte, wie lange es dauert, bis die Seite vollständig geladen ist.
   - Öffne die DevTools im Browser (F12 oder Rechtsklick -> Untersuchen) und überwache die Netzwerkaktivität.

7. **Simuliere eine große Datenmenge:**
   - Erhöhe die Anzahl der Tierärzte in der Datenbank, um die Liste zu vergrößern. Dies kann durch Hinzufügen von Dummy-Daten geschehen.

8. **Beobachte das Verhalten der Webseite und des Servers:**
   - Überwache die Ladezeiten und die Ressourcennutzung der Webseite und des Servers.
   - Überprüfe die Serverlogs in Intellij auf mögliche Warnungen oder Fehler.
