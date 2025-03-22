## Projektbeschreibung & Problemstellung

Herz-Kreislauf-Erkrankungen sind weltweit eine der häufigsten Todesursachen. Insbesondere Herzinfarkte treten oft plötzlich auf, obwohl viele Risikofaktoren bereits im Vorfeld identifizierbar sind. Eine frühzeitige Einschätzung des individuellen Risikos kann dazu beitragen, präventive Maßnahmen zu ergreifen und schwerwiegende gesundheitliche Folgen zu vermeiden.

Unsere Lösung bietet ein Machine-Learning-gestütztes System zur Risikoeinschätzung für Herzinfarkte an. Das System wird in einer Privatklinik als zusätzlicher Service angeboten. Patienten haben die Möglichkeit, sich freiwillig für diese Analyse zu entscheiden. Falls ein Patient zustimmt, werden seine relevanten medizinischen Daten erfasst und mithilfe unseres ML-Tools analysiert. Das Modell gibt eine Einschätzung zum Herzinfarktrisiko ab, wobei auch die Konfidenz der Vorhersage angegeben wird.

Die Ärzte erhalten eine transparente Einschätzung und können auf dieser Grundlage entscheiden, ob weiterführende Untersuchungen eingeleitet werden sollten. Die finale Diagnose und Therapieentscheidung bleiben jedoch immer in der Verantwortung der Ärzte.

Es ist wichtig zu betonen, dass das Modell keine eigenständige Diagnose stellt. Vielmehr dient es als zusätzliche Entscheidungsunterstützung, ähnlich einer zweiten Meinung.

## Stakeholder

* **Patienten:** Können freiwillig entscheiden, ob ihre Daten analysiert werden sollen

* **Ärzte:** Hauptnutzer des Tools, die das Risiko für Patienten einschätzen und weiterführende Untersuchungen anordnen

* **Entwickler:** Verantwortlich für das Training, die Evaluation, das Deployment der Modelle sowie die Wartung und Automatisierung der ML-Pipeline

## Datenkontext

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
