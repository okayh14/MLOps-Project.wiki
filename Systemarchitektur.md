## 2.1 Architekturskizze (susanne)

Die folgende Grafik zeigt ein Komponentendiagramm, welches die Architektur dieses Systems abbildet.
![image](https://github.com/user-attachments/assets/b0a4652f-a47c-41d5-a965-9c4215619535)

### Komponentenbeschreibung

Das System zur Einschätzung des Herzinfarktrisikos wurde modular aufgebaut und vollständig containerisiert. Die Architektur basiert auf mehreren lose gekoppelten Services, die jeweils eine klar umrissene Aufgabe übernehmen – von der Datenverarbeitung über das Modelltraining bis hin zur Interaktion mit den Nutzer:innen. Die gesamte Infrastruktur wird über Docker orchestriert, was eine saubere Trennung der Verantwortlichkeiten, einfache Wartbarkeit und flexible Weiterentwicklung ermöglicht.

Im Folgenden werden die zentralen Komponenten und ihre Aufgaben im Gesamtsystem beschrieben:


### Data Service – Datenverarbeitung & Speicherung

Der [Data Service](https://github.com/okayh14/MLOps-Project/wiki/Backend#data-service) übernimmt die Validierung, Vorverarbeitung und Speicherung sämtlicher Patientendaten. Die Daten gelangen entweder direkt über das Frontend ins System oder werden initial über eine strukturierte CSV-Datei bereitgestellt.

Zur Speicherung dient eine **PostgreSQL-Datenbank**, in der neben den Eingabedaten auch Ground-Truth-Labels hinterlegt sind. Die Daten werden vor dem Speichern automatisch bereinigt, normalisiert und in ein standardisiertes Format überführt, sodass alle nachgelagerten Komponenten konsistent auf sie zugreifen können.

Diese zentrale Datenhaltung ist nicht nur für die Modellqualität essenziell, sondern sorgt auch dafür, dass bei einem Modell-Retraining keine fehlerhaften oder unvollständigen Daten berücksichtigt werden. Durch die klare Trennung von Daten- und Modelllogik kann der Service unabhängig weiterentwickelt oder skaliert werden, ohne das Gesamtsystem zu beeinflussen.


### Model Service – Training & Inferenz

Der [Model Service](https://github.com/okayh14/MLOps-Project/wiki/Backend#model-service)
ist zuständig für das Training neuer Modelle sowie deren Anwendung auf aktuelle Patientendaten. Über eine REST-API können vom Orchestrator gezielt Inferenz- oder Trainingsprozesse ausgelöst werden.

Das Modellmanagement erfolgt über **MLflow**, wodurch alle trainierten Modelle versioniert und dokumentiert sind. So kann jederzeit auf ältere Modellversionen zurückgegriffen oder ein Modell reproduzierbar neu geladen werden. Diese Infrastruktur ist besonders im medizinischen Kontext entscheidend, um Änderungen an der Modellbasis nachvollziehbar und kontrollierbar zu gestalten.

Neue Patientendaten, die über das Frontend eingegeben werden, lassen sich so gezielt für das Nachtrainieren von Modellen nutzen – ohne dass die Modelllogik im Service selbst verändert werden muss. Die konsequente Kapselung der Trainingslogik macht den Service langfristig erweiterbar, unabhängig davon, ob neue Algorithmen, Datenquellen oder Bewertungskriterien eingebunden werden.

### Orchestrator – Zentrale Steuerungseinheit

Der [Orchestrator](https://github.com/okayh14/MLOps-Project/wiki/Backend#orchestrator-susanne)
übernimmt die komplette Koordination zwischen Frontend, Datenbank und Model Service. Er empfängt alle Benutzerinteraktionen – etwa Vorhersageanfragen oder neue Daten – und entscheidet, welcher nachgelagerte Service jeweils zuständig ist.

Diese Architekturentscheidung bringt mehrere Vorteile mit sich:

- **Skalierbarkeit:** Da die einzelnen Services entkoppelt sind, lassen sie sich unabhängig voneinander aktualisieren, austauschen oder skalieren.
- **Wartbarkeit:** Neue Features oder Logikänderungen müssen nur im Orchestrator angepasst werden, ohne tiefer in die Fachlogik der Services einzugreifen.
- **Klarheit im Datenfluss:** Der gesamte Prozess von der Dateneingabe bis zur Modellantwort bleibt nachvollziehbar, was besonders im medizinischen Umfeld wichtig ist.
- **Sicherheit und Kontrolle:** Nur der Orchestrator spricht direkt mit mehreren Komponenten, was die Angriffsfläche reduziert und zentrale Prüfmechanismen ermöglicht.

Gerade im Kontext einer Pilotstudie mit begrenztem Umfang ist diese Struktur besonders vorteilhaft: Sie erlaubt es, einzelne Teile des Systems gezielt weiterzuentwickeln, ohne das Risiko, bestehende Abläufe unbeabsichtigt zu verändern. Gleichzeitig schafft sie eine belastbare Grundlage für eine potenzielle Skalierung in zukünftigen Versionen.

## Frontend – Interaktive Oberfläche für medizinisches Personal

Das [Frontend](https://github.com/okayh14/MLOps-Project/wiki/Frontend#frontendentwicklung-mit-streamlit)
wurde mit **Streamlit** als mehrseitige Webanwendung realisiert. Es richtet sich explizit an medizinisches Fachpersonal und bietet eine übersichtliche, auf das Wesentliche reduzierte Benutzeroberfläche. Die App besteht aus zwei zentralen Bereichen:

- **Prediction Page:** Hier können neue Patientendaten eingegeben und eine ML-gestützte Risikoabschätzung durchgeführt werden. Die Ergebnisse werden visuell aufbereitet und durch verschiedene Modellvarianten unterstützt.
- **Retrain Page:** In Fällen, in denen das tatsächliche Risiko eines Patienten bekannt ist (z. B. nach bestätigter Diagnose), können diese anonymisierten Informationen eingespeist werden, um ein Retraining des Modells auszulösen.

Der Trainingsprozess wird dabei gezielt blockierend umgesetzt. **Während des Retrainings ist das System kurzzeitig nicht verfügbar.** Diese Einschränkung wurde bewusst akzeptiert, da:

- Retrainings selten durchgeführt werden (typischerweise weniger als einmal pro Monat),
- die Trainingszeit mit etwa 10 Minuten überschaubar ist,
- der primäre Anwendungsfall – die Prognose – nicht im Tagesbetrieb unterbrochen werden muss, sofern Retrainings außerhalb der Kernzeiten durchgeführt werden,
- **ein paralleles Training die Systemkomplexität erheblich erhöhen würde**, ohne im aktuellen Use Case einen messbaren Mehrwert zu liefern.

In Summe ist diese Lösung einfach, stabil und für den realistischen Praxisbetrieb ausreichend – insbesondere im Hinblick auf die Forschungsnutzung, die geringe Häufigkeit von Trainingsfällen und die notwendige Transparenz im medizinischen Kontext.


## 2.2 Tech-Stack

| **Komponente**              | **Technologie**             | **Begründung für die Auswahl** |
|-----------------------------|------------------------------|--------------------------------|
| **API Layer**               | `FastAPI`                   | FastAPI wurde gewählt da es Unterstützung für asynchrone Programmierung und automatische OpenAPI-Generierung liefert. |
| **Web-Oberfläche (Frontend)** | `Streamlit`                | Streamlit ermöglicht die Visualisierung von Modellergebnissen mit minimalem Entwicklungsaufwand. |
| **Service-Kapselung**       | `Docker`                    | Docker erlaubt die Containerisierung der einzelnen Komponenten, wodurch die Anwendung portabel, leichtgewichtig und reproduzierbar in verschiedenen Umgebungen betrieben werden kann. Dies fördert DevOps-Prozesse und vereinfacht die Bereitstellung. |
| **Testing**                 | `pytest`                    | `pytest` bietet eine klare, modulare Struktur für automatisierte Tests und unterstützt umfangreiche Fixtures und Plugins. Es eignet sich gut für sowohl Unit- als auch Integrationstests. |
| **Code-Formatierung**       | `black`                     | Black wurde eingeführt, um einen einheitlichen, automatisierten Formatierungsstandard im gesamten Projekt sicherzustellen. |
| **Code-Qualität & Linting** | `flake8`                    | `flake8` kombiniert mehrere Tools zur statischen Codeanalyse und hilft dabei, potenzielle Fehler und Stilabweichungen frühzeitig zu erkennen. So wird ein einheitlicher, wartbarer Code sichergestellt. |
| **Datenmodellierung & ORM** | `SQLAlchemy`                | SQLAlchemy ermöglicht eine objektorientierte Modellierung der Datenbankstrukturen und unterstützt zahlreiche SQL-Dialekte. Es sorgt für klare Trennung zwischen Anwendungslogik und Persistenzschicht. |
| **Validierung**             | `Pydantic`                  | Mit Pydantic werden eingehende Daten strikt typisiert und automatisch validiert. Das reduziert Fehlerquellen und erleichtert die Entwicklung zuverlässiger APIs. |
| **Datenverarbeitung**       | `pandas`                    | `pandas` ist ein etabliertes Tool für die tabellarische Datenverarbeitung und bietet eine Vielzahl an Funktionen für Filterung, Aggregation und Transformation. Es ist bestens geeignet für strukturierte medizinische Daten. |
| **Modelltraining**          | `Scikit-learn`, `MLflow`    | `scikit-learn` liefert robuste Klassifikationsalgorithmen, die gut mit strukturierten Daten funktionieren. MLflow wird als Experiment-Tracking-Tool und Modell-Registry eingesetzt, um Trainingsläufe reproduzierbar und versioniert zu gestalten. |
| **Modell-Serialisierung**   | `joblib`  | Mit `joblib` können Modelle flexibel gespeichert und später für die Inferenz erneut geladen werden. |
| **HTTP-Kommunikation**      | `httpx` (asynchron)         | Für die Interservice-Kommunikation wird `httpx` verwendet, da es moderne HTTP-Standards und asynchrone Aufrufe unterstützt. Dies ermöglicht eine skalierbare und performante Service-Orchestrierung. |
| **Logging**                 | `logging` (Standardbibliothek) | Die Logging-Funktionalität ermöglicht eine strukturierte Protokollierung von Anwendungsereignissen und Fehlermeldungen. |
| **Modellspeicherung**       | Lokale `.pkl`-Dateien       | Modelle werden lokal gespeichert, um schnelle Ladezeiten zu ermöglichen und eine einfache Wiederverwendung zu gewährleisten. |
| **Modell-Registry**         | `MLflow`                    | MLflow wird genutzt, um trainierte Modelle versioniert zu verwalten, zu vergleichen und wieder abzurufen. Dies ermöglicht konsistente Experimente und eine bessere Nachvollziehbarkeit im Lebenszyklus eines Modells. |


## 2.3 Projektstruktur – Heart Attack Risk Prediction (MLOps-Project)

```bash
MLOPS-PROJECT/
│
├── .github/                            # GitHub Actions – CI/CD Workflows (optional)
│   └── workflows/
│
├── backend/                            # Backend mit Services für Daten, Modelle, Orchestrierung
│   ├── data_service/                   # Datenbereitstellung & Preprocessing via FastAPI
│   │   ├── api.py                      # Endpoints zur Abfrage vorbereiteter Daten
│   │   ├── init.py                     # Lädt CSV-Daten in die Datenbank (falls leer)
│   │   ├── models.py                   # SQLAlchemy ORM-Datenmodell
│   │   ├── database.py                 # Session-Erzeugung & Engine
│   │   ├── data_preparation.py         # Preprocessing-Funktionen (Nulls, Encoding etc.)
│   │   └── data.csv                    # Beispieldaten für Initialisierung
│   │
│   ├── model_training/                 # Modelltraining, Inferenz & Modellmanagement
│   │   ├── app.py                      # FastAPI Entry Point
│   │   ├── model_training.py           # Trainings-Logik inkl. Preprocessing & Evaluation
│   │   ├── inference.py                # Vorhersage mit serialisierten Modellen
│   │   ├── model_registry.py           # Modellregistrierung via MLflow
│   │   └── Dockerfile                  # Container-Definition für Trainingsservice
│   │
│   ├── Orchestrator/                   # Vermittlungs-API zwischen Frontend & Backend
│   │   ├── orchestrator.py             # API-Endpunkte zur Steuerung (Prediction, Retrain)
│   │   └── Dockerfile                  # Containerisierung für Orchestrator
│
├── frontend/                           # Streamlit App (Multi-Page Setup)
│   ├── Home.py                         # Startseite: Einführung & Anleitung
│   ├── Dockerfile                      # Containerisierung des Frontends
│   └── pages/                          # Automatisch erkannte Streamlit Seiten
│       ├── 1_Prediction.py             # Seite 1: Eingabe von Patientendaten & Vorhersage
│       └── 2_Add Data & Retrain.py     # Seite 2: Neue Daten eintragen & Modelle neu trainieren
│
├── test/                               # Teststruktur (Unit + Integration + Mocks)
│   ├── integration/                    # Integrationstests: Services + APIs kombiniert testen
│   │   ├── conftest.py                 # Fixtures & Setup für Tests
│   │   ├── test_data_preparation.py    # Tests für Preprocessing im Verbund
│   │   ├── test_data_service_api.py    # Test der FastAPI-Endpunkte im data_service
│   │   ├── test_model_registry.py      # Testet Registry-Verhalten über MLflow
│   │   ├── test_model_training_api.py  # End-to-End Test der Trainings-API
│   │   └── test_model_training.py      # Integration von Training mit Daten
│   │
│   ├── unit/                           # Klassische Unittests auf Methodenebene
│   │   ├── test_data_preparation.py    # Testet Datenbereinigung & Feature-Handling
│   │   ├── test_model_registry.py      # Logik der Modellregistrierung einzeln testen
│   │   ├── test_model_training.py      # Trainingsfunktionen isoliert testen
│   │   ├── test_inference.py           # Vorhersagelogik (Prediction) ohne Server
│   │   └── __init__.py
│   │
│   ├── mocks/                          # Mock-Dateien (z.B. Dummy-Datenbanken)
│   │   └── database.py                 # Mocked DB für isolierte Tests
│   │
│   └── __init__.py
│
├── docker-compose.yml                  # Docker Multi-Container Setup
├── .gitignore                          # Ignorierte Dateien für Git (.pyc, __pycache__, etc.)
├── pyproject.toml                      # Projekt- & Build-Setup (z. B. für Black, Linting etc.)
├── requirements.txt                    # Projektabhängigkeiten (falls zentral benötigt)
└── .flake8                             # Linter-Konfiguration für sauberen Code-Stil
