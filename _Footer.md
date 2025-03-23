## 4. Frontend: Multi-Page Streamlit-Anwendung

Das Frontend wurde als mehrseitige Webanwendung mit Streamlit entwickelt. Ziel ist es, medizinischem Fachpersonal ein intuitives Interface zur Verfügung zu stellen, um entweder:

- das Herzinfarktrisiko eines Patienten abzuschätzen (Prediction) oder
- neue, bestätigte Patientendaten zur Modellverbesserung einzuspeisen (Retraining)

Die Benutzeroberfläche ist dabei gezielt reduziert gehalten und basiert auf klaren Layout-Prinzipien, die in enger Abstimmung mit den beteiligten Ärzt:innen definiert wurden.

### 4.1 Kommunikation mit dem Orchestrator

Die Streamlit-App kommuniziert ausschließlich über HTTP mit dem zentralen Orchestrator-Service, der alle Backendprozesse (Modelltraining, Inferenz, Datenweiterleitung) kapselt. Dabei kommen genau zwei Endpunkte** zum Einsatz:

| Zweck               | HTTP-Endpunkt                      | Methode |
|---------------------|-------------------------------------|---------|
| **Vorhersage**      | `/start_inference`                 | `POST`  |
| **Daten-Upload + Training** | `/trigger_upload`                  | `POST`  |

#### Beispiel:

```python
# Für Prediction
requests.post(f"{ORCHESTRATOR_URL}/start_inference", json=payload)

# Für Upload + Retraining
requests.post(f"{ORCHESTRATOR_URL}/trigger_upload", json=form_data)
```

Alle Daten werden im JSON-Format übertragen. Die Response enthält entweder:

- Vorhersage-Ergebnisse inkl. Wahrscheinlichkeiten und Modellbewertungen, oder

- Statusmeldungen und Trainingsergebnisse, falls neue Daten eingespielt wurden.

Die Streamlit-App bleibt dabei stateless gegenüber dem Modellstatus – die gesamte Logik zur Auswahl, Bewertung und Persistenz liegt im Backend.


## 4.2 Aufbau & Logik

### 4.2.1 Übersicht & Seitenstruktur des Frontends

Die Anwendung ist als Multi-Page-Streamlit-Dashboard aufgebaut und gliedert sich in drei Hauptseiten:

1. **Home** – Einführung und Übersicht
2. **Prediction Page** – Risikoeinschätzung auf Basis individueller Patientendaten
3. **Retrain Page** – Einpflegen neuer Daten mit bekannter Ground-Truth zur Modellaktualisierung

Der Seitenwechsel erfolgt über das linke Navigationsmenü, das sich über das **≡-Symbol oben links** aufklappen lässt. Jede Seite ist in ihrer Oberfläche konsistent gestaltet, sodass sich Nutzer:innen schnell zurechtfinden – unabhängig davon, welche Funktion sie gerade verwenden.

---

### 4.2.2 Page 1: Home

Die Startseite (Home) dient als Einstiegspunkt für alle Nutzer:innen. Sie erklärt kurz den Zweck der Anwendung, die zentrale Zielgruppe (medizinisches Fachpersonal) und beschreibt die beiden Hauptfunktionen: Risikoprognose und Datenbereitstellung.

Die Navigation zu den eigentlichen Funktionen erfolgt über das linke Seitenmenü.
![page1](https://github.com/user-attachments/assets/406e3c20-9256-4a01-9464-981c15621265)

---

### 4.2.3 Page 2: Prediction 

Die Prediction Page ist für den zentralen Anwendungsfall der Anwendung zuständig: Die Einschätzung des individuellen Herzinfarktrisikos auf Basis patientenspezifischer Eingaben.

#### Formularstruktur & Eingabetypen

Das Formular umfasst ausschließlich **Pflichtfelder**, die vollständig ausgefüllt werden müssen. Um eine robuste und fehlerfreie Benutzererfahrung sicherzustellen, wurden vier Haupttypen von Eingabefeldern implementiert:

<img width="1358" alt="Heart_attack page" src="https://github.com/user-attachments/assets/1fd08245-fb06-48bd-acf7-a990795d05b2" />

##### 1. Boolean-Felder (`True` / `False`)
Diese Felder (z. B. „Diabetes“, „Obesity“) werden über Dropdown-Menüs gelöst. 
<img width="436" alt="drop" src="https://github.com/user-attachments/assets/0e01d40d-d13e-4fd8-8ceb-bba03a2798c1" />

##### 2. Mehrfachauswahlfelder
Auch Felder mit mehreren diskreten Auswahlmöglichkeiten (z. B. „Diet“, „Country“, „Continent“) werden über Dropdown-Menüs bereitgestellt. Bei langen Listen (z. B. Ländernamen) wird der Einstieg durch **eingebautes Autocompletion** erheblich erleichtert.
<img width="434" alt="completion" src="https://github.com/user-attachments/assets/7bb123c0-6e11-4c37-8d68-5a7ea8a6a0c3" />

##### 3. Numerische Eingaben
Numerische Felder wie „Alter“, „Cholesterin“, „BMI“ oder „Herzfrequenz“ sind mit realistischen Wertebereichen versehen, um Fehleingaben zu vermeiden. Alle Felder:

- akzeptieren nur sinnvolle Werte (z. B. kein negatives Alter)
- sind initial mit `0` befüllt, um leere Felder zu verhindern
- zeigen bei ungültigen Werten sofort optisches Feedback (roter Rahmen + Fehlermeldung)
<img width="416" alt="negative Numbers" src="https://github.com/user-attachments/assets/00d2a01a-1bc5-4e2e-8068-1212d567c924" />

**Beispiel:**

```python
if data.get("sleep_hours_per_day") is not None and data["sleep_hours_per_day"] <= 0:
    errors["sleep_hours_per_day"] = "Sleep hours must be greater than 0."
```
Felder wie „Schlafstunden pro Tag“ oder „Sitzzeit pro Tag“ sind zusätzlich durch logische Obergrenzen begrenzt (z. B. max. 24 Stunden).

##### 4. Freitexteingabe mit Formatvorgabe
Das einzige Feld mit freier Texteingabe ist der Blutdruck. Es erwartet das Format systolisch/diastolisch (z. B. 120/80). Hier wird der Nutzer durch ein Hinting im Eingabefeld sowie automatische Validierung beim Absenden unterstützt. Bei falscher Eingabe wird das Feld rot markiert und eine verständliche Fehlermeldung eingeblendet.

<img width="1321" alt="higlights" src="https://github.com/user-attachments/assets/fd4d93ac-b31c-4200-ba96-22f93c16acdc" />


##### 5. Nutzerführung & Barrierefreiheit

Zur weiteren Unterstützung enthält das Formular:

- Hilfesymbole (❓) bei ausgewählten Feldern mit erklärenden Tooltips
- klare Strukturierung in mehrere Abschnitte und Spalten, um visuelle Überlastung zu vermeiden
- sofortige Validierung beim Absenden – keine fehlerhaften Requests möglich

##### 6. Ergebnisdarstellung
Nach erfolgreichem Absenden der Formulardaten erfolgt eine Kommunikation mit dem Orchestrator-Endpunkt /start_inference. Die Seite zeigt dann:

- eine Risikoabschätzung in Prozent (gemittelt über die fünf besten Modelle)

- einen farblich codierten Risikobalken (grün, gelb, rot je nach Höhe)

- eine Modellvergleichsgrafik mit individuellen Vorhersagen der Top-Modelle

Diese Visualisierung erlaubt es Ärzt:innen, nicht nur das Gesamtrisiko, sondern auch die Einigkeit oder Streuung zwischen den Modellen zu erkennen – ein wichtiges Element zur Vertrauensbildung in die KI-gestützte Einschätzung.
<img width="1337" alt="pred_submit" src="https://github.com/user-attachments/assets/0933471b-8421-489b-9339-7cfd2f54ae7a" />


### 4.2.4 Page 3: Add Data & Retrain

Die Retrain-Seite ist funktional nahezu identisch zur Prediction-Seite – mit einer entscheidenden Erweiterung:
Am Ende des Formulars findet sich ein zusätzliches Pflichtfeld:

```python
form_data["heart_attack_risk"] = st.selectbox(
    "Heart Attack Risk (Actual Outcome)", ["True", "False"], key="har"
)
```
<img width="1006" alt="heart" src="https://github.com/user-attachments/assets/52e40f9a-6c2c-4a32-a3ef-80e3bac594e8" />

Nur wenn diese Ground-Truth-Information bekannt ist, kann das System die neuen Daten zum Nachtrainieren der Modelle nutzen. Das Formular wird anschließend an den Endpunkt `/trigger_upload` gesendet.

Ablauf nach Absenden
Nach dem Absenden der Daten:

- erscheint eine optische Warnung, dass ein Training läuft und die Seite nicht verlassen werden soll

<img width="1035" alt="retrain" src="https://github.com/user-attachments/assets/dfebb1ed-ed29-480b-b38c-ce9c01a2fb40" />

- wird der Fortschritt über einen Ladespinner visualisiert

- erscheint nach Abschluss eine Bestätigung, dass die Modelle erfolgreich aktualisiert wurden

Die Anwendung setzt beim Seitenwechsel automatisch alle Resultate zurück – d. h. Vorhersagen aus Page 2 oder Trainingsfeedback aus Page 3 sind nicht mehr sichtbar, sobald die Seite gewechselt wird. Dies verhindert inkonsistente Zustände oder veraltete Ausgaben.


