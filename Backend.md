API Entwicklung mit FastAPI

!struktur überlegen!

***

# Data Service

### 3.1 Beschreibung des Datensatzes (okan)

Der im Projekt verwendete Datensatz stellt eine umfassende Sammlung gesundheitsbezogener, demografischer und verhaltensspezifischer Informationen von Patienten dar. Mithilfe dieses Datensatzes sollen potenzielle Risikofaktoren für Herzinfarkte identifiziert und als Grundlage für prädiktive Modelle im Rahmen unserer Anwendung verwendet werden.

Der Datensatz umfasst insgesamt 26 Merkmale. Jedes Datenobjekt beschreibt eine einzelne Person (identifizierbar mit der Patient ID) anhand individueller Parameter wie Alter, Geschlecht, medizinischer Vorgeschichte und Lebensstil. Die Zielvariable Heart Attack Risk ist binär codiert (0 = kein Risiko, 1 = Risiko) und gibt an, ob eine Person ein erhöhtes Risiko für einen Herzinfarkt aufweist.

Zu den medizinischen Merkmalen zählen unter anderem der Cholesterinwert (Cholesterol), der Blutdruck (Blood Pressure) – dargestellt im Format systolisch/diastolisch – sowie die Herzfrequenz (Heart Rate) und das Vorliegen von Diabetes (Diabetes). Zusätzlich werden familiäre Vorbelastungen (Family History), das Rauchverhalten (Smoking) sowie Übergewicht (Obesity) erfasst. Auch Werte wie der Triglyzeridspiegel (Triglycerides) und der Body-Mass-Index (BMI) liefern Hinweise auf mögliche gesundheitliche Risiken.

Verhaltensbezogene Variablen wie die Häufigkeit sportlicher Aktivität (Physical Activity Days Per Week), die Anzahl der täglichen Sitzstunden (Sedentary Hours Per Day), der durchschnittliche Alkoholkonsum pro Woche (Alcohol Consumption) und die tägliche Schlafdauer (Sleep Hours Per Day) geben Einblick in den Lebensstil der betroffenen Personen.

Darüber hinaus enthält der Datensatz sozioökonomische Merkmale wie das Einkommen (Income) sowie geographische Informationen in Form des Herkunftslandes (Country), des Kontinents (Continent) und der geographischen Hemisphäre (Hemisphere). Diese Informationen können dabei helfen, regionale oder kulturelle Unterschiede im Zusammenhang mit dem Herzinfarktrisiko zu analysieren.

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
