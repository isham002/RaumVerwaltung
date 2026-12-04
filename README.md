# RaumVerwaltung – Stunden- und Vertretungsplanung für Schulen

Desktop-Anwendung zur Verwaltung von Lehrkräften, Klassen, Räumen und Fächern, zur Erstellung von Stundenplänen und zur Planung von Vertretungen (Jahrgangsstufen 5 bis 10).

Entstanden im Projektmodul des Informatikstudiums an der FH Südwestfalen (März bis Mai 2026) als Zweierteam.

Dieses Repository enthält den gemeinsamen Projektstand mit erhaltener Commit-Historie beider Entwickler. Das Original befindet sich unter [Carlo2903/RaumVerwaltung](https://github.com/Carlo2903/RaumVerwaltung).

<p align="center">
  <img width="500" alt="Anmeldung" src="https://github.com/user-attachments/assets/e9b2b240-a245-4a7d-add7-dafaa1d52ee3" />
  <br><em>Anmeldung (JavaFX mit AtlantaFX)</em>
  <br><br>
  <img width="500" alt="Schülerportal" src="https://github.com/user-attachments/assets/57e8bdf5-5406-4074-84c1-70050e3d6dfe" />
  <br><em>Schülerportal mit Wochenansicht und farblich markierten Vertretungen und Ausfällen</em>
  <br><br>
  <img width="500" alt="Stundenplan-Editor" src="https://github.com/user-attachments/assets/140c1701-ca65-4670-8ab9-139232325616" />
  <br><em>Stundenplan-Editor mit integrierter Konfliktprüfung</em>
</p>

## Funktionen

- **Anmeldung mit Rollen:** Administration mit vollem Zugriff; Lehrkräfte und Schüler sehen ihre Pläne nur lesend.
- **Stammdaten:** Verwaltung von Lehrkräften, Fächern, Klassen, Räumen, Schülern und Erziehungsberechtigten.
- **Stundenplan-Editor:** Wochenraster je Klasse mit Prüfung auf Doppelbelegungen, Sperrzeiten und Wochenstunden.
- **Vertretungsplanung:** Abwesenheiten erfassen, betroffene Stunden ermitteln, passende Vertretungslehrkräfte vorschlagen und Vertretungen oder Ausfälle zuweisen.
- **Schülerportal:** Wochenansicht des eigenen Stundenplans mit Hinweisen auf Vertretungen.
- **Automatische Aktualisierung:** Offene Ansichten laden Änderungen anderer Nutzer regelmäßig nach.

## Architektur

```mermaid
flowchart LR
    UI["Oberfläche<br/>JavaFX · MVVM"] --> S["Services<br/>Konflikt · Vertretung · Benutzer"]
    S --> D["Datenzugriff<br/>generisches DAO · JPA/Hibernate"]
    D --> DB[("PostgreSQL")]
```

- **Oberfläche (MVVM):** Views binden sich über JavaFX-Properties und `ObservableList` an ViewModels.
- **Services:** `KonfliktService` prüft neue oder geänderte Stunden. `VertretungsService` ermittelt betroffene Stunden und geeignete Vertretungslehrkräfte.
- **Datenzugriff:** Ein generisches DAO kapselt CRUD-Operationen; spezielle Abfragen liegen in den jeweiligen DAOs.

Während der Entwicklung nutzten wir eine gemeinsame PostgreSQL-Instanz im privaten ZeroTier-Netzwerk.

## Technologien

| Bereich | Technologien |
|---|---|
| Sprache und Oberfläche | Java 21, JavaFX 21, AtlantaFX |
| Persistenz | Jakarta Persistence 3.1, Hibernate 6.4, PostgreSQL |
| Architektur | MVVM, DAO |
| Build und Tests | Maven, JUnit 5, Mockito |
| Zusammenarbeit | Git, GitHub, ZeroTier |

## Team

- **[Carlo Iuliano (@Carlo2903)](https://github.com/Carlo2903):** Backend und Persistenz – Datenbankmodell, JPA/Hibernate, Generic DAO, Domänenlogik (`KonfliktService`, `VertretungsService`) und JUnit-Tests. Zusätzlich Unterstützung bei der Umsetzung des Frontends.
- **[Ismail Hamoud (@isham002)](https://github.com/isham002):** Frontend – Präsentationsschicht mit JavaFX und AtlantaFX, MVVM-Struktur der Oberfläche. Zusätzlich Mitarbeit am Datenzugriff, insbesondere beim transaktionalen Löschen von Stunden und zugehörigen Vertretungen mittels JPQL.

## Lokales Setup

**Voraussetzungen:** JDK 21 und eine lokale PostgreSQL-Installation.

```bash
git clone https://github.com/isham002/RaumVerwaltung.git
cd RaumVerwaltung
```

1. Eine leere PostgreSQL-Datenbank namens `schulverwaltung` anlegen.
2. `database/02_data.sql` einspielen. Die Datei enthält das Datenbankschema und die Demodaten.
3. In `src/main/resources/META-INF/persistence.xml` bei Bedarf die lokalen Datenbank-Verbindungsdaten anpassen.
4. Tests ausführen: `sh mvnw test` (Windows: `mvnw.cmd test`).
5. Anwendung starten: `sh mvnw clean javafx:run` (Windows: `mvnw.cmd clean javafx:run`).

### Testzugänge

| Rolle | Benutzer | Passwort |
|---|---|---|
| Administration | `admin` | `admin123` |
| Lehrkraft | `krz` | `lehrer123` |
| Schüler | `5b` | `schueler123` |

## Projektstatus

Abgeschlossenes Studienprojekt aus dem Sommersemester 2026 an der FH Südwestfalen.

## Lizenz

MIT, mit Zustimmung beider Autoren. Details in [LICENSE](LICENSE).
