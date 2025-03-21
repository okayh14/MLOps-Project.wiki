API Entwicklung mit FastAPI

!struktur überlegen!

***

# Data Service

### 3.1 Beschreibung des Datensatzes (okan)

! initialer datensatz siehe backend/data_service/data.csv

### 3.2 Datenvorverarbeitung und -bereinigung (okan)

! datenvorverarbeitungsschritte siehe backend/data_service/data_preparation.py
- erwähnen dass das in der file zu finden ist
- nullwerte entfernen
- duplikate entfernen
- spalten namen standardisieren lower case und _
- patient id entfernen
- ergebnis spalte entfernen (wichtig: optional -> für training da lassen, für inference später entfernen!)

### 3.3 Exploration (michelle)

! data exploration skript siehe backend/data_service/data_exploration.ipynb

- erkenntnisse hier niederschreiben
- grafiken einfügen

### 3.4 Feature Engineering (michelle / sayyam)

! siehe backend/data_service/data_preparation.py
- blood_pressure aufgeteilt in systolic_blood_pressure und diastolic_blood_pressure

### 3.5 Versionierung der Daten (sayyam)

- Datenbank

***

# Model Service

### 4.1 Auswahl und Training der Modelle (sayyam)

### 4.2 Modellbewertung und Evaluierung (sayyam)

- precision, rec, roc
- fokus auf recall statt precision, besser fehlalarm als jmd nicht zu erkennen

### 4.3 Hypterparameteroptimierung (sayyam)

### 4.4 Modell-Tracking und Dokumentation (MLFlow) (sayyam)

- screens von der mlflow ui hinzufügen

***

# Orchestrator (susanne)

! siehe backend/Orchestrator/orchestrator.py
