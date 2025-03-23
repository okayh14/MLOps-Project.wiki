## Projektbeschreibung & Problemstellung

Herz-Kreislauf-Erkrankungen zählen weltweit zu den häufigsten Todesursachen. Besonders Herzinfarkte treten häufig ohne Vorwarnung auf – obwohl viele Risikofaktoren bereits im Vorfeld bekannt oder messbar sind. Eine frühzeitige Einschätzung des individuellen Risikos kann helfen, rechtzeitig präventive Maßnahmen einzuleiten und so schwerwiegende gesundheitliche Folgen zu vermeiden.

Unsere Lösung ist ein Machine-Learning-gestütztes System zur Risikoeinschätzung von Herzinfarkten, das im Rahmen eines Pilotprojekts in Zusammenarbeit mit zehn Privatkliniken entwickelt wurde. Die Anwendung richtet sich primär an Ärztinnen und Ärzte und wird als freiwilliger Zusatzservice für Patient:innen angeboten. Sobald ein Patient zustimmt, können medizinisch relevante Daten erfasst und durch unser ML-Modell analysiert werden. Das Modell gibt eine Risikoeinschätzung inklusive Konfidenzangabe aus, um eine fundierte ärztliche Bewertung zu unterstützen. Die finale Entscheidung über Diagnose und Therapie liegt selbstverständlich weiterhin bei den behandelnden Ärzten.

Wichtig ist: Das System dient ausschließlich als **Entscheidungsunterstützung** – vergleichbar mit einer zweiten Meinung – und erhebt keinen Anspruch auf eine eigenständige medizinische Diagnose.

## Zielsetzung & Forschungscharakter

Das Projekt wird von einer Non-Profit-Organisation getragen und verfolgt keinen kommerziellen Zweck. Ziel ist es, gemeinsam mit einer definierten Gruppe von Privatärzten zu evaluieren, ob und wie ein solches Tool im medizinischen Alltag sinnvoll einsetzbar ist. Die Anwendung ist bewusst funktional und schlicht gehalten – entsprechend der Anforderungen und Wünsche der beteiligten Ärzt:innen, die in vorbereitenden Gesprächen ausdrücklich auf unnötige Komplexität und visuelle „Spielereien“ verzichten wollten.

Die derzeitige Implementierung versteht sich als **experimenteller Prototyp (v0.1)**, der in einer geschlossenen Nutzergruppe erprobt wird. Auf Basis des ärztlichen Feedbacks soll das System anschließend weiterentwickelt oder als Blueprint für eine zukünftige Version genutzt werden.

## Funktionsweise & Datenstrategie

Das Tool erlaubt derzeit die Eingabe von Patientendaten zur Risikoprognose. Zusätzlich haben Ärzt:innen die Möglichkeit, bekannte Fälle – also Patient:innen mit bereits gesicherter Herzdiagnose – in anonymisierter Form zur Nachschärfung des Modells beizutragen. Nach jeder neuen Dateneinspeisung wird ein vollständiges Retraining der ML-Pipeline ausgelöst. Dieser Prozess kann bis zu zehn Minuten in Anspruch nehmen und ist technisch notwendig, um Modellqualität und Konsistenz zu gewährleisten.

Eine gezielte Entscheidung war es, **pro Durchlauf nur einen Patientenfall aufnehmen zu können**. Diese Einschränkung ergibt sich aus mehreren Faktoren:

1. **Niedrige Frequenz neuer, eindeutig diagnostizierter Fälle**: In Privatkliniken ist der Zugang begrenzt, und neue Patienten mit bekannter Herzerkrankung sind selten (laut Rückmeldung der Ärzt:innen etwa ein Fall pro Monat). Eine Massenverarbeitung wäre für diesen Use Case unnötig.

2. **Vermeidung von Bias durch prognostizierte Fälle**: Patient:innen, für die eine Prognose durchgeführt wurde und die anschließend in Behandlung gehen, dürfen **nicht** nachträglich als „krank“ oder „nicht krank“ in die Trainingsdaten aufgenommen werden. Eine spätere Krankheit kann durch die Behandlung verhindert worden sein – oder der Patient hatte gar kein Risiko. Dieser Umstand führt zu einem nicht auflösbaren Bias, weshalb in Absprache mit den Ärzt:innen entschieden wurde, solche Fälle aus der Trainingsbasis auszuschließen.

3. **Fokus auf Verständlichkeit und ärztliche Akzeptanz**: Die Anwendung dient auch dazu, medizinisches Personal an den Umgang mit ML-Werkzeugen heranzuführen. Eine einfache, transparente Nutzerführung war oberstes Ziel. Der Fokus liegt auf der Prognose, nicht auf der Datenverwaltung.

In Summe wurde also bewusst ein minimalistischer Workflow implementiert, der die realen Anforderungen und Nutzungsszenarien der Zielgruppe widerspiegelt. Auch wenn eine Erweiterung um Funktionen wie Batch-Upload in zukünftigen Versionen denkbar ist, wurde die aktuell gewählte Architektur als praktikabel und ausreichend für den geplanten Pilotbetrieb bewertet.

## Stakeholder

* **Patient:innen:** Können freiwillig entscheiden, ob ihre Daten analysiert werden sollen.
* **Ärzt:innen:** Hauptnutzer der Anwendung, die Prognoseergebnisse zur Unterstützung ihrer Entscheidungen nutzen.
* **Entwicklungsteam:** Verantwortlich für das Modelltraining, die Evaluation, das Deployment sowie die Pflege der ML-Pipeline.


## Datenkontext

### Beschreibung des Datensatzes (okan)

Der im Projekt verwendete Datensatz stellt eine umfassende Sammlung gesundheitsbezogener, demografischer und verhaltensspezifischer Informationen von Patienten dar. Mithilfe dieses Datensatzes sollen potenzielle Risikofaktoren für Herzinfarkte identifiziert und als Grundlage für prädiktive Modelle im Rahmen unserer Anwendung verwendet werden.

Der Datensatz umfasst insgesamt 26 Merkmale. Jedes Datenobjekt beschreibt eine einzelne Person (identifizierbar mit der Patient ID) anhand individueller Parameter wie Alter, Geschlecht, medizinischer Vorgeschichte und Lebensstil. Die Zielvariable Heart Attack Risk ist binär codiert (0 = kein Risiko, 1 = Risiko) und gibt an, ob eine Person ein erhöhtes Risiko für einen Herzinfarkt aufweist.

Zu den medizinischen Merkmalen zählen unter anderem der Cholesterinwert (Cholesterol), der Blutdruck (Blood Pressure) – dargestellt im Format systolisch/diastolisch – sowie die Herzfrequenz (Heart Rate) und das Vorliegen von Diabetes (Diabetes). Zusätzlich werden familiäre Vorbelastungen (Family History), das Rauchverhalten (Smoking) sowie Übergewicht (Obesity) erfasst. Auch Werte wie der Triglyzeridspiegel (Triglycerides) und der Body-Mass-Index (BMI) liefern Hinweise auf mögliche gesundheitliche Risiken.

Verhaltensbezogene Variablen wie die Häufigkeit sportlicher Aktivität (Physical Activity Days Per Week), die Anzahl der täglichen Sitzstunden (Sedentary Hours Per Day), der durchschnittliche Alkoholkonsum pro Woche (Alcohol Consumption) und die tägliche Schlafdauer (Sleep Hours Per Day) geben Einblick in den Lebensstil der betroffenen Personen.

Darüber hinaus enthält der Datensatz sozioökonomische Merkmale wie das Einkommen (Income) sowie geographische Informationen in Form des Herkunftslandes (Country), des Kontinents (Continent) und der geographischen Hemisphäre (Hemisphere). Diese Informationen können dabei helfen, regionale oder kulturelle Unterschiede im Zusammenhang mit dem Herzinfarktrisiko zu analysieren.


### Exploration (michelle)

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
