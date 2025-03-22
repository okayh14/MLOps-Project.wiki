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

> Die nachfolgende Tabelle gibt einen Überblick über die verfügbaren API-Endpunkte des Datenservices zur Verwaltung, Bereinigung und Speicherung von Patientendaten.

| **Methode** | **Pfad**     | **Beschreibung** |
|------------|--------------|------------------|
| `GET`      | `/data`      | Ruft alle vorhandenen Patientendaten aus der Datenbank ab, bereitet sie auf und gibt sie als JSON zurück. |
| `POST`     | `/clean`     | Bereinigt und transformiert einen einzelnen Patientendatensatz für Inferenz oder Training. <br>**Parameter:** Patientendaten im JSON-Format <br>**Antwort:** Liste mit bereinigten Patientendaten |
| `POST`     | `/patients`  | Fügt einen neuen Patientendatensatz in die Datenbank ein. <br>**Parameter:** Vollständige Patientendaten im JSON-Format <br>**Antwort:** Der gespeicherte Patienteneintrag (inkl. ID) |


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

## 3.3 Exploration (michelle)

! data exploration skript siehe backend/data_service/data_exploration.ipynb

- erkenntnisse hier niederschreiben
- grafiken einfügen

Hemisphere: Die Mehrheit der Daten stammt aus der nördlichen Hemisphäre (mit über 5000 Beobachtungen), während die südliche Hemisphäre nur einen Bruchteil der Daten umfasst. Dies könnte die regionale Verteilung der Stichprobe widerspiegeln.
Smoking: Der überwiegende Teil der Beobachtungen bezieht sich auf Nichtraucher (über 7000 Beobachtungen), während Raucher eine viel kleinere Gruppe darstellen. Dies könnte auf die Prävalenz des Nichtrauchens in der befragten Population hinweisen.
Alcohol Consumption: Auch hier zeigt sich eine starke Präferenz für Abstinenz oder geringen Alkoholkonsum, da mehr als 5000 Personen angeben, keinen Alkohol zu konsumieren, im Gegensatz zu etwa 3000 Personen, die Alkohol konsumieren.
Heart Attack Risk: Eine klare Mehrheit der Studienteilnehmer zeigt kein Risiko für einen Herzinfarkt, wobei nur eine kleine Anzahl eine erhöhte Gefahr aufweist. Dies könnte auf eine gesunde Mehrheit der untersuchten Population hindeuten.
Medication Use: Auch bei der Einnahme von Medikamenten überwiegen die Teilnehmer, die keine Medikamente einnehmen, jedoch gibt es eine nennenswerte Anzahl von Personen, die regelmäßig Medikamente einnehmen. Dies könnte auf chronische Erkrankungen oder Präventionsmaßnahmen hinweisen.
Obesity: Die Verteilung der Daten bezüglich Adipositas zeigt eine relativ ausgeglichene Zahl von Personen, die als fettleibig gelten, im Vergleich zu denen, die dies nicht tun. Es scheint, als ob das Thema Gewichtsmanagement ein relevantes Thema für die befragte Gruppe darstellt.
Previous Heart Problems: Eine weitere interessante Erkenntnis zeigt sich in den Daten zu früheren Herzproblemen. Hier gibt es eine fast gleiche Verteilung zwischen denjenigen, die keine Herzprobleme in der Vergangenheit hatten, und denen, die diese Erfahrung gemacht haben.
Zusammengefasst zeigen die Grafiken eine klare Tendenz zu gesunden Lebensgewohnheiten (weniger Rauchen, moderater Alkoholkonsum) und einen hohen Anteil an Menschen ohne akute gesundheitliche Risiken oder Vorerkrankungen. Das Verhältnis von geografischer Herkunft und Gesundheitsfaktoren könnte tiefere Einsichten in global spezifische Trends und Gesundheitsunterschiede ermöglichen.

![Hemisphere_countplot](https://github.com/user-attachments/assets/60b2984f-d672-44b3-9714-09899cc58247)
![Continent_countplot](https://github.com/user-attachments/assets/d76ef35c-45ae-4977-9eb0-d2244accc1d6)
![Country_countplot](https://github.com/user-attachments/assets/963bc1c0-3f2b-4b77-8a3e-09bf1ca63bf3)
8-5e01e20bb567)
![Age_plot](https://github.com/user-attachments/assets/0bed7d8b-0bf0-472f-81dd-cf1601384cd4)

![Physical Activity Days Per Week_plot](https://github.com/user-attachments/assets/2e279361-d58f-4dfa-bdda-5b39fca689b4)
![Sex_countplot](https://github.com/user-attachments/assets/1527a258-2aa1-4bc4-bf09-0b2ac26a8b5c)

![Smoking_countplot](https://github.com/user-attachments/assets/89ad4a52-a602-41e5-a698-d8b21f2c8cee)
![Alcohol Consumption_countplot](https://github.com/user-attachments/assets/fd0d8818-d8e1-4447-9703-f38c83b3f258)

![Diabetes_countplot](https://github.com/user-attachments/assets/dff36df7-d328-46fd-a261-03fedd2a47bd)
![Heart Attack Risk_countplot](https://github.com/user-attachments/assets/718ed00c-01c5-4005-9fdd-2c96fd1857bc)


### 3.4 Feature Engineering (michelle / sayyam)

! siehe backend/data_service/data_preparation.py
- blood_pressure aufgeteilt in systolic_blood_pressure und diastolic_blood_pressure

### 3.5 Versionierung der Daten (sayyam)

- Datenbank

***

# Model Service

## API-Endpoints

## 4.1 Auswahl und Training der Modelle (sayyam)

## 4.2 Modellbewertung und Evaluierung (sayyam)

- precision, rec, roc
- fokus auf recall statt precision, besser fehlalarm als jmd nicht zu erkennen

## 4.3 Hypterparameteroptimierung (sayyam)

## 4.4 Modell-Tracking und Dokumentation (MLFlow) (sayyam)

- screens von der mlflow ui hinzufügen

***

# Orchestrator (susanne)

>Diese abschnittbeschreibt die Aufgaben und Schnittstellen des Orchestrators, der als zentrale Koordinationskomponente zwischen Daten-, Modell- und Benutzerinteraktionen fungiert.

## Endpunkte
Die folgende Übersicht beschreibt die verfügbaren REST-API-Endpunkte des Systems zur Verwaltung von Patientendaten sowie zum Training und zur Inferenz von Machine-Learning-Modellen.

### Datenverwaltung
| **Methode** | **Pfad**   | **Beschreibung** |
|------------|------------|------------------|
| `GET` | `/data` | Ruft alle verfügbaren Patientendaten vom Datendienst ab. <br>**Antwort:** Patientendaten im JSON-Format |
| `POST` | `/clean` | Bereinigt rohe Patientendaten, um sie für das Modelltraining oder die Inferenz vorzubereiten. <br>**Parameter:** `data` – Rohes Patientendaten-Dictionary <br>**Antwort:** Bereinigte Patientendaten im JSON-Format |
| `POST` | `/upload` | Lädt neue Patientendaten hoch und initiiert optional ein erneutes Training der Modelle. <br>**Parameter:** `data` – Neue Patientendaten im JSON-Format <br>**Antwort:** <br>`{ "success": true, "upload_status": 200, "training_status": 200 }` |


### Modelltraining und Inferenz

| **Methode** | **Pfad** | **Beschreibung** |
|------------|----------|------------------|
| `POST` | `/call_training` | Sendet Trainingsdaten an den Modelldienst, um die Modelle zu trainieren. <br>**Parameter:** `train_data` – Trainingsdaten im JSON-Format <br>**Antwort:** <br>`{ "success": true, "status_code": 200 }` |
| `POST` | `/call_inference` | Sendet Patientenmerkmale an den Modelldienst für Vorhersagen und formatiert die Ergebnisse in einen lesbaren Text. <br>**Parameter:** `features` – Liste von Patientenmerkmalen als Dictionary <br>**Antwort:** <br>`{ "result_text": "String", "final_results": [], "mean_proba": float }` |
| `POST` | `/start_training` | Wrapper-Endpunkt, der aktuelle Daten abruft und das Training initiiert. <br>**Antwort:** <br>`{ "message": "Training was successful." }` |
| `POST` | `/start_inference` | Wrapper-Endpunkt, der die Patientenmerkmale bereinigt und die Inferenz durchführt. <br>**Parameter:** `features` – Liste von Patientenmerkmalen als Dictionary <br>**Antwort:** Identisch mit `/call_inference` |

## Risikobewertungslogik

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
