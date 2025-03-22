API Entwicklung mit FastAPI

!struktur überlegen!

# Systemsequenzen
Das folgende Sequenzdiagramm veranschaulicht die zentralen Abläufe und Interaktionen zwischen den beteiligten Systemkomponenten während des Systemstarts, der Inferenz, des Datenuploads und des Modelltrainings.

```mermaid
sequenceDiagram
    autonumber

    participant Client
    participant Orch as Orchestrator
    participant DS as Data Service
    participant MS as Model Service

    %% --- Application Startup ---
    Note over Client, MS: Application Startup
    Orch->>MS: POST /check
    MS-->>Orch: Response (model availability)
    alt No models available
        Orch->>DS: GET /data
        DS-->>Orch: Return training data
        Orch->>MS: POST /train
        MS-->>Orch: Training complete
    end

    %% --- Patient Risk Assessment Flow ---
    Note over Client, MS: Patient Risk Assessment Flow
    Client->>Orch: POST /start_inference
    Orch->>DS: POST /clean
    DS-->>Orch: Return cleaned features
    Orch->>MS: POST /inference
    MS-->>Orch: Return predictions
    Orch->>Orch: call function assess_heart_disease_risk
    Orch-->>Client: Return risk assessment

    %% --- Upload New Patient Data Flow ---
    Note over Client, MS: Upload New Patient Data Flow
    Client->>Orch: POST /upload
    Orch->>DS: POST /patients
    DS-->>Orch: Confirm data storage
    Orch->>DS: GET /data
    DS-->>Orch: Return updated dataset
    Orch->>MS: POST /train
    MS-->>Orch: Confirm training complete
    Orch-->>Client: Return success

    %% --- Manual Training Flow ---
    Note over Client, MS: Manual Training Flow
    Client->>Orch: POST /start_training
    Orch->>DS: GET /data
    DS-->>Orch: Return training data
    Orch->>MS: POST /train
    MS-->>Orch: Training complete
    Orch-->>Client: Return training success
``` 

***

# Data Service

## API-Endpoints

Der nachstehende beschriebende Code ist in [./backend/data_service/app.py](../backend/data_service/app.py) zu finden.

Die nachfolgende Tabelle gibt einen Überblick über die verfügbaren API-Endpunkte des Datenservices zur Verwaltung, Bereinigung und Speicherung von Patientendaten.

| **Methode** | **Pfad**     | **Beschreibung** | **Parameter** | **Antwort** |
|-------------|--------------|------------------|---------------|-------------|
| `GET`       | `/data`      | Ruft alle vorhandenen Patientendaten aus der Datenbank ab und bereitet sie auf. | – | JSON-Liste aller Patientendaten |
| `POST`      | `/clean`     | Bereinigt und transformiert einen einzelnen Patientendatensatz. | JSON-Objekt eines Patienten | Liste bereinigter Patientendaten |
| `POST`      | `/patients`  | Fügt einen neuen Patientendatensatz in die Datenbank ein. | JSON-Objekt eines Patienten | Gespeicherter Patienteneintrag (inkl. ID) |


## 3.1 Beschreibung des Datensatzes (okan)

Der im Projekt verwendete Datensatz stellt eine umfassende Sammlung gesundheitsbezogener, demografischer und verhaltensspezifischer Informationen von Patienten dar. Mithilfe dieses Datensatzes sollen potenzielle Risikofaktoren für Herzinfarkte identifiziert und als Grundlage für prädiktive Modelle im Rahmen unserer Anwendung verwendet werden.

Der Datensatz umfasst insgesamt 26 Merkmale. Jedes Datenobjekt beschreibt eine einzelne Person (identifizierbar mit der Patient ID) anhand individueller Parameter wie Alter, Geschlecht, medizinischer Vorgeschichte und Lebensstil. Die Zielvariable Heart Attack Risk ist binär codiert (0 = kein Risiko, 1 = Risiko) und gibt an, ob eine Person ein erhöhtes Risiko für einen Herzinfarkt aufweist.

Zu den medizinischen Merkmalen zählen unter anderem der Cholesterinwert (Cholesterol), der Blutdruck (Blood Pressure) – dargestellt im Format systolisch/diastolisch – sowie die Herzfrequenz (Heart Rate) und das Vorliegen von Diabetes (Diabetes). Zusätzlich werden familiäre Vorbelastungen (Family History), das Rauchverhalten (Smoking) sowie Übergewicht (Obesity) erfasst. Auch Werte wie der Triglyzeridspiegel (Triglycerides) und der Body-Mass-Index (BMI) liefern Hinweise auf mögliche gesundheitliche Risiken.

Verhaltensbezogene Variablen wie die Häufigkeit sportlicher Aktivität (Physical Activity Days Per Week), die Anzahl der täglichen Sitzstunden (Sedentary Hours Per Day), der durchschnittliche Alkoholkonsum pro Woche (Alcohol Consumption) und die tägliche Schlafdauer (Sleep Hours Per Day) geben Einblick in den Lebensstil der betroffenen Personen.

Darüber hinaus enthält der Datensatz sozioökonomische Merkmale wie das Einkommen (Income) sowie geographische Informationen in Form des Herkunftslandes (Country), des Kontinents (Continent) und der geographischen Hemisphäre (Hemisphere). Diese Informationen können dabei helfen, regionale oder kulturelle Unterschiede im Zusammenhang mit dem Herzinfarktrisiko zu analysieren.

## 3.2 Datenvorverarbeitung und -bereinigung (okan)

! datenvorverarbeitungsschritte siehe backend/data_service/data_preparation.py
- erwähnen dass das in der file zu finden ist
- nullwerte entfernen
- duplikate entfernen
- spalten namen standardisieren lower case und _
- patient id entfernen
- ergebnis spalte entfernen (wichtig: optional -> für training da lassen, für inference später entfernen!)

>First Draft, bitte ergänzen mit Gedankenvorgängen während des programmierens:

Die Datenvorverarbeitung und -bereinigungn umfasst Funktionen, die schrittweise eine strukturierte Bereinigung und Standardisierung von Patientendaten durchführen. Ziel ist es, die Eingangsdaten in eine Form zu bringen, die für das anschließende Modelltraining oder eine Inferenz zuverlässig weiterverarbeitet werden kann. Der gesamte Bereinigungsprozess ist in der zentralen Funktion `data_preparation` zusammengefasst, die die Teilfunktionen in einer definierten Reihenfolge ausführt.

Zunächst werden mit der Funktion `remove_null_values` alle Zeilen entfernt, die einen oder mehrere fehlende Werte enthalten. Dies gewährleistet, dass nur vollständige Datensätze in den weiteren Verarbeitungsschritten berücksichtigt werden. Anschließend prüft `remove_duplicates`, ob doppelte Einträge vorhanden sind, und entfernt diese aus dem DataFrame, um eine verzerrte Modellbildung durch redundante Daten zu vermeiden.

Die Funktion `standardize_column_names` sorgt dafür, dass alle Spaltennamen vereinheitlicht werden. Hierzu werden sie in Kleinbuchstaben konvertiert und Leerzeichen durch Unterstriche ersetzt. Diese Standardisierung erhöht die Robustheit im späteren Zugriff auf Spalten und erleichtert die Weiterverarbeitung.
Die Funktion `remove_patient_id` entfernt die Spalte mit Patienten-IDs, sofern sie vorhanden ist. Da es sich hierbei um einen eindeutigen Identifikator handelt, der für die Modellbildung keine inhaltliche Relevanz besitzt, wird er konsequent ausgeschlossen. Die Funktion arbeitet fehlertolerant und ignoriert die Operation, wenn die Spalte nicht existiert.

Wenn die Spalte `blood_pressure` vorhanden ist und als Zeichenkette (`String`) vorliegt, wird sie von `split_blood_pressure` in zwei separate numerische Werte aufgeteilt. Die Trennung erfolgt anhand des in medizinischen Kontexten üblichen „/“-Trennzeichens. Die beide neuen Spalten `systolic_blood_pressure` und `diastolic_blood_pressure` werden anschließend als numerische Werte gespeichert. Die ursprüngliche `blood_pressure`-Spalte wird aus Konsistenzgründen entfernt.

Die Funktion `data_preparation` ruft all diese Schritte in festgelegter Reihenfolge auf und gibt einen bereinigten, standardisierten `pandas.DataFrame` zurück. Durch diese modulare Struktur wird sichergestellt, dass die Datenqualität vor dem Training oder der Inferenz den erforderlichen Standards entspricht.


### 3.4 Feature Engineering (michelle / sayyam) Susanne sagt: das ist obsolet, da Susanne das in der oben stehenden Modulbeschreibung genannt hat. Ansonsten kann dieser Part von oben nach unten geschoben haben, wenn das lieber aufgetrennt werden soll.

! siehe backend/data_service/data_preparation.py
- blood_pressure aufgeteilt in systolic_blood_pressure und diastolic_blood_pressure

### 3.5 Versionierung der Daten (sayyam)

- Datenbank

***

# Model Service

## API-Endpoints

Der nachstehende beschriebende Code ist in [./backend/model_service/app.py](../backend/model_service/app.py) zu finden.

Die nachfolgende Tabelle beschreibt die REST-Endpunkte des Modellservices. Dieser ist für das Training, die Inferenz und die Verwaltung der lokal gespeicherten Machine-Learning-Modelle zuständig.


| **Methode** | **Pfad**     | **Beschreibung** | **Parameter** | **Antwort** |
|-------------|--------------|------------------|---------------|-------------|
| `POST`      | `/train`     | Startet den Trainingsprozess und registriert die besten Modelle. | `training_data`: Liste von Patientendatensätzen (JSON) | `{ "message": "Training started successfully." }` |
| `POST`      | `/inference` | Führt Inferenz über lokal gespeicherte Modelle aus. | `features`: Liste von Merkmalen als JSON-Objekte | `{ "final_results": [...], "mean_proba": float }` |
| `GET`       | `/check`     | Prüft, ob lokal serialisierte Modelle vorhanden sind. | – | `{ "message": "Models available." }` oder `{ "message": "No models available." }` |

## Modelltraining

Der nachstehende beschriebende Code ist in [./backend/model_service/model_training.py](../backend/model_service/model_training.py) zu finden.

Das folgende Sequenzdiagramm veranschaulicht die zentralen Abläufe und Interaktionen zwischen den beteiligten Funktionen während eines Trainingsdurchgangs.

```mermaid
sequenceDiagram
    participant U as User
    participant M as main()
    participant SE as setup_experiment()
    participant DP as DataProcessing
    participant CM as configure_models()
    participant TE as train_and_evaluate()
    participant PT as process_task()
    participant ML as MLflow

    U->>M: Call main(json_data)
    M->>SE: setup_experiment()
    SE->>ML: mlflow.set_experiment(experiment_name)
    ML-->>SE: Confirm experiment set
    SE-->>M: Return experiment_name

    M->>DP: Process JSON data (Drop PatientID, split X & y, extract cat_cols)
    DP-->>M: Return X, y, cat_cols

    M->>CM: configure_models(cat_cols)
    CM-->>M: Return configuration options

    M->>TE: train_and_evaluate(X, y, options, experiment_name)
    TE->>PT: For each task (encoder, scaler, feature selector, model parameters) [Parallel execution]
    PT->>ML: Start run (mlflow.start_run)
    PT->>PT: Build pipeline (Encoder, Scaler, Feature Selection, Classifier)
    PT->>ML: Log parameters (mlflow.log_param)
    PT->>PT: Perform cross-validation (cross_validate)
    PT->>ML: Log metrics and model (mlflow.log_metrics, mlflow.sklearn.log_model)
    PT->>ML: End run (mlflow.end_run)
    PT-->>TE: Return task result
    TE-->>M: Aggregate results (DataFrame)
    M->>U: Return final experiment results (experiment_name, total_runs, results_df)
```

### 4.1 Auswahl und Training der Modelle (sayyam)
Der folgende Abschnitt behandelt die Auswahl und Konfiguration verschiedener Modellpipelines.

>First Draft, bitte ergänzen mit Gedankenvorgängen während des Programmierens:

Zur systematischen Auswahl und für das Training verschiedener Modellpipelines zur Vorhersage des Herzinfarktrisikos wurden verschiedene Funktionen definiert. Die Konfiguration möglicher Modellkombinationen erfolgt in der Funktion `configure_models`, die unterschiedliche Vorverarbeitungsstrategien, Klassifikatoren und Hyperparameter definiert. Unterstützt werden unter anderem One-Hot-, Ordinal- und Label-Encoding, verschiedene Skalierungsverfahren (StandardScaler, RobustScaler) sowie wahlweise Merkmalsselektion mittels `SelectKBest`.

Zur Klassifikation werden drei Modelltypen berücksichtigt: `LogisticRegression`, `RandomForestClassifier` und `XGBClassifier`, jeweils mit mehreren Hyperparameterkombinationen. Nicht zulässige Kombinationen (z. B. One-Hot-Encoding mit Skalierung) werden gezielt ausgeschlossen.

Die Trainingslogik ist in der Funktion `train_and_evaluate` implementiert. Dort werden alle gültigen Modellkonfigurationen als Pipelines definiert und mithilfe von `joblib.Parallel` parallel ausgeführt. Die einzelnen Trainingsaufgaben werden von der Funktion `process_task` übernommen, welche die jeweilige Pipeline instanziiert, ausführt und vollständig dokumentiert. Die vollständige Trainingspipeline  wird über die Funktion`main` gesteuert.

Dieser strukturierte Ansatz ermöglicht eine umfassende, reproduzierbare Bewertung verschiedener Modellkonfigurationen und unterstützt die datenbasierte Auswahl geeigneter Modelle für den Produktiveinsatz.

### 4.2 Modellbewertung und Evaluierung (sayyam) 

 Der folgende Abschnitt behandelt die Bewertung und Evaluierung verschiedener Modellpipelines. 

- precision, rec, roc
- fokus auf recall statt precision, besser fehlalarm als jmd nicht zu erkennen

>First Draft, bitte ergänzen mit Gedankenvorgängen während des programmierens:

Die Bewertung der Modellpipelines erfolgt standardisiert mittels 5-facher, stratifizierter Kreuzvalidierung und ist ebenfalls in der Funktion `process_task` integriert. Für jede Modellkonfiguration werden die Metriken Genauigkeit, Präzision, Recall, F1-Score und insbesondere der F-Beta-Score mit β = 1.5, für eine stärkere Gewichtung der Sensitivität, erfasst. Letzterer wird in der zuvor erwähnten Funktion `configure_models` explizit als `make_scorer` definiert und dient als bevorzugte Kennzahl zur Bewertung des Modells im medizinischen Kontext, da er Sensitivität gegenüber Spezifität gewichtet priorisiert.

Nach dem Training werden die durchschnittlichen Metriken über alle Folds berechnet und über MLflow automatisch protokolliert. Zusätzlich wird jeweils das Modellartefakt mit dem höchsten F-Beta Score Fold gespeichert. Die Auswertung aller Läufe wird in einem konsolidierten `results_df` gesammelt, der aus `train_and_evaluate` zurückgegeben und in `main` weiterverarbeitet wird. Dieses Ergebnis dient als Grundlage für die spätere Auswahl und Registrierung der leistungsstärksten Modelle.

## 4.3 Hypterparameteroptimierung (sayyam)

## 4.4 Modell-Tracking und Dokumentation (MLFlow) (sayyam)


### Verwaltung der Model Registry

Der nachstehende beschriebende Code ist in [./backend/model_training/model_registry.py](../backend/model_training/model_registry.py) zu finden.

Der folgende Abschnitt stellt die zentrale Schnittstelle für die Verwaltung, Aktualisierung und Bereinigung der Model Registry und den loken Modellspeicher im Rahmen des Trainingsprozesses vor.

Das Modul zur Verwaltung der Model Registry enthält drei asynchrone Funktionen, die zentrale Aufgaben rund um die Verwaltung von Machine-Learning-Modellen übernehmen. Dabei wird MLflow als Modell-Registry genutzt, während joblib zur lokalen Serialisierung von Modellen verwendet wird. Die Aufgaben umfassen das Registrieren der besten Modelle, das Serialisieren und Speichern der registrierten Modelle sowie das Bereinigen der Registry und optional eines lokalen Verzeichnisses.

Die Funktion `register_top_models` nimmt einen DataFrame entgegen, der Informationen über verschiedene Trainingsläufe enthält, sowie den Namen des zugehörigen Experiments. Basierend auf dem F-Beta-Score (mit β = 1.5) werden die besten N Modelle ausgewählt (Standardwert: 5). Jedes dieser Modelle wird unter einem eindeutigen Namen in der MLflow-Registry registriert, automatisch in die Stage „Staging“ überführt und mit einer Beschreibung versehen, die wichtige Parameter und Metadaten wie Encoder, Scaler, Feature-Selection-Verfahren und Modellkonfigurationen enthält. Die Registrierung erfolgt automatisiert und robust, Fehler bei einzelnen Modellen führen nicht zum Abbruch des gesamten Prozesses.

Mit der Funktion `serialize_and_compress_models` werden alle registrierten Modelle im aktuellen MLflow-Tracking-Server durchsucht. Von jedem Modell wird die jeweils neueste Version geladen und mit Hilfe von joblib als `.pkl`-Datei in einem angegebenen lokalen Verzeichnis gespeichert. Vor dem Speichern wird sichergestellt, dass das Zielverzeichnis existiert. Diese Funktion dient dazu, trainierte Modelle lokal verfügbar zu machen, beispielsweise für spätere Inferenzprozesse ohne erneute Modellregistrierung.

Die Funktion `clean_model_registry_and_folder` ermöglicht es, die komplette Model Registry inklusive aller Versionen und Modelle zu bereinigen. Vor dem Löschen werden Modelle in den Stages „Production“ oder „Staging“ zunächst archiviert, bevor sie endgültig entfernt werden. Zusätzlich kann ein lokales Verzeichnis übergeben werden, dessen Inhalt (Dateien und Ordner) rekursiv gelöscht wird. Damit wird sichergestellt, dass vor einem neuen Trainingslauf sowohl die Modellversionen in der Registry als auch eventuell vorhandene alte Modelldateien vollständig entfernt werden. Die Funktion gibt als Rückgabe die Anzahl der gelöschten Modelle sowie der entfernten Dateien zurück. Diese Funktion wird vor jedem Training aufgerufen, sodass in der Model Registry und in dem lokalen Verzeichnis nur aktuelle Modelle liegen, die mit den neuesten Daten trainiert wurden.

## 4.5 Inferenz

Der nachstehende beschriebende Code ist in [./backend/model_training/model_registry.py](../backend/model_training/inference.py) zu finden.

Diese Abschnitt beschreibt die modellübergreifende Inferenz auf Basis strukturierter Patientendaten und liefert aggregierte Risikovorhersagen zur weiteren Bewertung.

Die Funktion `prepare_and_predict` dient der Durchführung von Inferenzprozessen auf Grundlage zuvor trainierter und lokal gespeicherter Modelle. Als Eingabe erhält sie eine Liste von Patientendaten im Dictionary-Format sowie den Pfad zu einem Verzeichnis, in dem die serialisierten Modelle abgelegt sind. Die Patientendaten werden zunächst in einen `pandas.DataFrame` umgewandelt, um eine einheitliche Verarbeitung zu ermöglichen.

Da alle Modelle auf einer definierten Struktur trainiert wurden, wird die Spaltenreihenfolge des DataFrames explizit auf die erwarteten Trainingsmerkmale angepasst. Durch diese definierte Spaltenstruktur wird sichergestellt, dass alle Modelle mit den korrekten und kompatiblen Eingabewerten versorgt werden.

Im nächsten Schritt werden alle `.pkl`-Dateien im angegebenen Verzeichnis geladen. Diese Dateien repräsentieren die zuvor trainierten und serialisierten Klassifikatoren. Für jedes Modell wird eine Wahrscheinlichkeitsvorhersage durchgeführt, wobei angenommen wird, dass sich die positive Klasse (Boolean: `heart_risk_risk`) im zweiten Index der Ausgabe von `predict_proba` befindet. Zusätzlich wird aus dem Dateinamen der Modellname extrahiert, um die Ergebnisse später zuordnen zu können.

Die Vorhersageergebnisse jedes Modells werden in einem separaten DataFrame gespeichert, der die individuelle Risikowahrscheinlichkeit sowie den Namen des zugehörigen Klassifikators enthält. Abschließend werden alle Teilergebnisse zu einem einzigen DataFrame zusammengeführt und zurückgegeben. Das Resultat stellt somit eine Modell-übergreifende Übersicht über die berechneten Wahrscheinlichkeiten für das Herzinfarktrisiko dar und bildet die Grundlage für eine nachgelagerte Risikobewertung durch den Orchestrator Service.

***

# Orchestrator (susanne)

Diese Abschnitt beschreibt die Aufgaben und Schnittstellen des Orchestrators, der als zentrale Koordinationskomponente zwischen Daten-, Modell- und Benutzerinteraktionen fungiert.

Der nachstehende beschriebende Code ist in [./backend/orchestrator/app.py](../backend/orchestrator/app.py) zu finden.

## Endpunkte
Die folgende Übersicht beschreibt die verfügbaren REST-API-Endpunkte des Systems zur Verwaltung von Patientendaten sowie zum Training und zur Inferenz von Machine-Learning-Modellen.


### Datenverwaltung

| **Methode** | **Pfad**   | **Beschreibung** | **Parameter** | **Antwort** |
|------------|------------|------------------|---------------|-------------|
| `GET`      | `/data`    | Ruft alle verfügbaren Patientendaten vom Datendienst ab. | – | JSON-Liste aller Patientendaten |
| `POST`     | `/clean`   | Bereinigt Patientendaten für Training oder Inferenz. | `data`: Patientendaten im JSON-Format | Liste bereinigter Patientendaten |
| `POST`     | `/upload`  | Lädt neue Patientendaten hoch und triggert optional ein Training. | `data`: Patientendaten im JSON-Format | `{ "success": true, "upload_status": 200, "training_status": 200 }` |



### Modelltraining und Inferenz

| **Methode** | **Pfad**            | **Beschreibung** | **Parameter** | **Antwort** |
|-------------|---------------------|------------------|---------------|-------------|
| `POST`      | `/call_training`    | Sendet Trainingsdaten an den Modelldienst. | `train_data`: Liste von Patientendatensätzen (JSON) | `{ "success": true, "status_code": 200 }` |
| `POST`      | `/call_inference`   | Führt Inferenz durch und bereitet die Antwort textuell auf. | `features`: Liste von Patientenmerkmalen als Dictionary | `{ "result_text": "...", "final_results": [...], "mean_proba": 0.87 }` |
| `POST`      | `/start_training`   | Holt aktuelle Daten und startet das Training. | – | `{ "message": "Training was successful." }` |
| `POST`      | `/start_inference`  | Bereinigt Merkmale und ruft anschließend die Inferenz auf. | `features`: Liste von Patientenmerkmalen als Dictionary | Identisch mit `/call_inference` |

## Risikobewertungslogik

Dieser Abschnitt beschreibt die Bewertung der aggregierten Risikovorhersagen aus der Inferenz.

Die Funktion `assess_heart_disease_risk` interpretiert die Ergebnisse mehrerer Modelle und liefert eine klinisch relevante Bewertung des Herzerkrankungsrisikos basierend auf:

- Der Anzahl der Modelle, die ein Risiko vorhersagen
- Dem höchsten Konfidenzwert unter den Modellen
- Der durchschnittlichen Wahrscheinlichkeit über alle Modelle

Die Bewertung fällt in eine von vier Kategorien:
1. Kein Risiko (alle Modelle stimmen überein)
2. Hohes Risiko (alle Modelle stimmen überein)
3. Mehrheitsrisiko (mehr als die Hälfte der Modelle zeigt ein Risiko an)
4. Geteilte Meinung (weniger als die Hälfte der Modelle zeigt ein Risiko an)

## Prozessübersicht

Der folgende Abschnitt bildet die Prozesse ab, die durch den Orchestrator moderiert werden.

### Startup-Prozess
![image](https://github.com/user-attachments/assets/67d8a95a-d554-4893-8ba7-09e184edd522)

Der Prozess beginnt mit dem Orchestrator-Startup. Als erstes wird eine Überprüfung auf lokal gespeicherte Modelle durchgeführt. Wenn lokal gespeicherte Modelle gefunden werden, wird der Startup als abgeschlossen markiert und der Prozess endet.
Falls keine lokalen Modelle gefunden werden, überprüft das System das Modell-Registry. Wenn Modelle im Registry gefunden werden, werden diese lokal gespeichert und der Startup-Prozess wird abgeschlossen. Werden jedoch keine Modelle im Registry gefunden, wird ein Modelltraining ausgelöst.
Das Modelltraining umfasst mehrere Schritte: Trainingsdaten werden abgerufen, das Training wird gestartet, der Trainingslauf wird protokolliert, und die fünf besten Modelle werden registriert. Diese Modelle werden dann lokal gespeichert, und der Startup-Prozess wird als abgeschlossen markiert. Der gesamte Ablauf stellt sicher, dass der Orchestrator stets mit funktionsfähigen Modellen arbeiten kann.

### Inferenz-Prozess
![image](https://github.com/user-attachments/assets/8f4e32d5-f55f-41fd-90ac-f500e2575dd5)

Der Inferenz-Workflow beginnt, wenn ein Akteur die Inferenz auslöst. Zunächst werden Rohdaten übergeben, die dann bereinigt werden. Mit den bereinigten Daten wird die Inferenz gestartet.
Der Prozess lädt anschließend die Modelle und Feature-Namen, gleicht die Feature-Namen mit den Modellen ab und berechnet die Wahrscheinlichkeiten. Diese Wahrscheinlichkeiten werden zurückgegeben und dann erfolgt eine Risikobewertung.
Basierend auf der Risikobewertung gibt es 4 mögliche Ergebnisse, die zuvor beschrieben worden sind. Jeder dieser Pfade führt zum Ende des Inferenz-Prozesses. 

### Daten-Upload und Retraining
![image](https://github.com/user-attachments/assets/8896deee-51ab-4433-b6be-567498459b61)

Der Prozess beginnt, wenn ein Akteur Daten hochlädt. Die Daten werden gesendet, verarbeitet und in der Datenbank abgelegt. Anschließend wird die aktualisierte Datenbank abgerufen und danach wird das Modelltraining ausgelöst. Zunächst werden die veralteten Modelle aus der Model Registry und der lokal Speicherstruktur gelöscht. Dann werden Trainingsdaten abgerufen, das Training gestartet, der Trainingsdurchgang durch MLflow gelogged, und die fünf besten Modelle werden in der Model Registry registriert.
Diese Modelle werden lokal gespeichert, und der Daten-Upload wird als abgeschlossen markiert. Dieser gesamte Prozess ermöglicht die kontinuierliche Verbesserung der Modelle durch neue Daten und gewährleistet, dass veraltete Modelle ordnungsgemäß entfernt werden. Es wurde die Annahme getroffen, dass eine Erweiterung der Datenbank um weitere Einträge ein realistischeres Bild der Population ermöglicht. Deswegen werden alte Modelle gelöscht, da neuere Modelle die Realität besser abbilden, da sie mit mehr Daten trainieren. Gleichzeitig wird so ein Model Drift verhindert, da die Modelle stets den neuesten Stand abbilden.



## Fehlerbehandlung

Die Anwendung implementiert umfassende Fehlerprotokollierung und HTTP-Ausnahmebehandlung, um robuste Operationen zu gewährleisten. Fehler werden protokolliert und mit entsprechenden HTTP-Statuscodes an den Client zurückgegeben.


! siehe backend/Orchestrator/orchestrator.py
