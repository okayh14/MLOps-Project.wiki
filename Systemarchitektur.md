## 2.1 Architekturskizze (susanne)

Die folgende Grafik zeigt ein Komponentendiagramm, welches die Architektur dieses Systems abbildet.
![image](https://github.com/user-attachments/assets/b0a4652f-a47c-41d5-a965-9c4215619535)

## 2.2 Hauptbestandteile des Systems (susanne)
Dieses Projekt bildet ein System zur Herzerkrankungsrisikoanalyse, das in mehreren Docker-Containern implementiert ist. Jeder Container beherbergt eine spezialisierte Komponente des Gesamtsystems.
Im Zentrum des Systems befindet sich der Orchestrator, der als zentrale Koordinationseinheit fungiert. Der Orchestrator kommuniziert mit allen anderen Komponenten und steuert den Datenfluss zwischen ihnen. Er nimmt Anfragen von der Web-Anwendung entgegen und leitet diese entsprechend weiter. Der Data Service ist für die Datenverwaltung und -aufbereitung verantwortlich. E empfängt Rohdaten vom Orchestrator und sendet bereinigte Daten zurück und ist mit einer PostgreSQL-Datenbank verbunden. Diese Datenbank dient zur Speicherung aller Patientendaten und Trainingsmaterialien. 
Der Model Service bildet das Modelltraining ab und stellt Modelle für die Inferenz zur Verfügung. Der Model Service empfängt Daten vom Orchestrator, mit dem er die Modelle entweder trainiert oder diese auf die Daten anwendet um Vorhersagen zu generieren und zurückzuschicken. MLflow wurde in den Model Service integriert und dient zur Verwaltung des Modelllebenszyklus, einschließlich Training, Versionierung und Bereitstellung. 
Die Web-Anwendung dient als Benutzeroberfläche. Sie sendet Features an den Orchestrator und empfängt die fertigen Vorhersagen zur Anzeige für den Endbenutzer.

## 2.3 Tech-Stack

- alle tools und libraries beschreiben
- begründung warum wir sie genutzt haben
- fastapi
- streamlit
- docker
- pytest
- black (code formatter)
- flake8 (linter)
- ... ? 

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


## 2.4 Struktur der Codebase

- hier screenshot von der file struktur einfügen