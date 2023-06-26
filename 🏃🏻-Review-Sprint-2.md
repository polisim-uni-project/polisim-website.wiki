## 👑 Scrum Master:
Theodor

## ⏰ Time intervall:
06.06.2023 - 13.06.2023

## 🎟️ Stories:
### Story 1 - "Arrange a meeting with the professors to specify the usecases, that have to be modeled":

#### 👤 Assigned:
Markus, Theodor, Linus

#### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=29402482).

#### 💡 Solution description:
In order to find out what use cases we should specify on for our final MVP, we talked to our professors. Key findings:
- the website alone is not enough for a MVP
- possible use cases: aquiring the Polisim product, setting up and installation of the Polisim product, running a simulation, supervising a simulation
- possible MVP: displaying an abstract overview of an use case using 3D isometric rooms on the website

This resulted in two MVP ideas:
1. Displaying the process of a Polisim simulation, from registration to finishing the simulation, using dynamic 3D isometric rooms on our website.
2. Designing a UI Figma prototype for the frontend that is being used to handle and supervise simulations.

### 💥 Problems:
We didn't really understand what the end goal was and what we had to do. 
Also, we favor the first MVP idea but it's also the hardest and most difficult to implement.

---

### Story 2 - "design isometric rooms for MVP":

#### 👤 Assigned:
Theodor

#### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=30558529).

#### 💡 Solution description:
For our MVP we decided to create animated 3D isometric rooms our website which display the simulation process. We will probably go with four rooms, each for one of the following steps: registration, preparation, simulation, wrap-up. Here is a sketch:
<img src="https://github.com/polisim-uni-project/polisim-website/assets/25230234/46a1f9de-6ee6-4f05-859d-a931fb0511e0" width="750">

The persons and the rooms should be low-poly for a nice and minimalistic look. The only colors should be white (shaded) with blue and red glows.

### 💥 Problems:
The "registration" and "wrap-up" room could be redundant because there is not much happening there.

---

### Story 3 - create activity diagram for simulation use case":

#### 👤 Assigned:
Markus

#### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=30567309).

#### 💡 Solution description:
To further flesh out how the simulation process looks like (from registration to wrap-up) we created a activity diagram from the use-case diagram of the last sprint.
<details>
    <summary>toggle to see diagram</summary>
    <img src="https://github.com/polisim-uni-project/polisim-website/assets/25230234/76e6cc55-2bd9-41d1-b6fa-333e9c4972f3" width="750">
</details>

### 💥 Problems:
It's difficult to decide how detailed the diagram should be.

---

### Story 4 - describe functional and non-functional requirements:

#### 👤 Assigned:
Linus

#### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=30055434).

#### 💡 Solution description:

Unser fiktives Start-up hat sich zum Ziel gesetzt, ein simulationsbasiertes Polizeitraining durch KI-generierte Szenarien anzubieten, um die Einsatzsituationen zu verbessern. In der Anforderungsanalyse haben wir die funktionalen und nicht-funktionalen Anforderungen detailliert betrachtet, um eine umfassende Lösung zu entwickeln.

Bei den funktionalen Anforderungen haben wir darauf geachtet, dass das System die gesamte Prozesskette abdeckt, angefangen von der Kontaktaufnahme mit dem Vertriebsteam (UC1 - "contact sales") bis hin zur Registrierung der Polizeibeamten für Simulationen (UC12 - "register for simulation") und dem Abschluss der Simulation (UC29 - "register attendance ending"). Zudem haben wir Funktionen wie die Auswahl von Angeboten (UC2 - "choose offer"), den Kauf des Produkts (UC3 - "buy product") und das Festlegen von Simulationsterminen (UC14 - "set simulation date") integriert.

Für die nicht-funktionalen Anforderungen haben wir die "should-requirements" und "may-requirements" berücksichtigt. Unsere Lösung legt großen Wert auf Benutzerfreundlichkeit und bietet eine intuitive Benutzeroberfläche. Die POLISIM-Software wurde sorgfältig entwickelt, um Stabilität und Zuverlässigkeit sicherzustellen. Um reibungslose Simulationen zu gewährleisten, bietet das System eine hohe Leistungsfähigkeit für Echtzeit-Interaktionen. Die Sicherheit der gespeicherten Daten und der Zugriff auf die Simulationen sind ebenfalls gewährleistet. Unsere Lösung bietet Flexibilität bei der Erstellung und Anpassung verschiedener Szenarien und stellt umfassende Dokumentation und Schulungsmaterialien zur Verfügung, um die Benutzer effektiv zu unterstützen. Darüber hinaus ist das System leicht zu warten und aufrüstbar, um Ausfallzeiten zu minimieren.

<details>
    <summary>toggle to see requirements</summary>
    <img src="https://github.com/polisim-uni-project/polisim-website/assets/115954837/845c2661-71bc-4a6a-93b4-4e518c65ceb6" width="750">
</details>

### 💥 Problems:

Eine Herausforderung könnte die Erstellung und Generierung realistischer Simulationen sein, die auf Beschreibungen, Körperkamera-Aufnahmen und Einsatzberichten basieren. Hier ist eine fortgeschrittene KI-Technologie erforderlich, um realistische Szenarien zu entwickeln. Ein weiteres Problem könnte in der Integration verschiedener Virtual-Reality-Ausrüstungen und -Technologien bestehen, um die Simulationen zugänglich und ansprechend zu gestalten. Auch die Datensicherheit und der Schutz der Privatsphäre sind kritische Aspekte, die bei der Implementierung der Lösung berücksichtigt werden müssen.

---

### Story 5 - create personas for possible users:

#### 👤 Assigned:
Nils

#### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2?pane=issue&itemId=30572257).

#### 💡 Solution description:
![grafik](https://github.com/polisim-uni-project/polisim-website/assets/115548089/7c73bda7-6428-4a1f-8cd3-1e0d808cdb80)

### 💥 Problems:
Polisim is just a fictional project and because of this fact it is very difficult to create realistic personas. Luckily we can trick ChatGPT of thinking it is an user of the Polisim software.

---

### Story 6 - Sketch the User Interface of the Polisim software:

#### 👤 Assigned:
Nils

#### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=29403997).

#### 💡 Solution description:
![be-1](https://github.com/polisim-uni-project/polisim-website/assets/115548089/3de2f08b-9f6a-41e7-a7dd-afe0c5a5b2b1)
![be-2](https://github.com/polisim-uni-project/polisim-website/assets/115548089/002cde75-43a5-4af8-a35d-544f8250de0e)
![be-3](https://github.com/polisim-uni-project/polisim-website/assets/115548089/cfd6e2e6-db91-46c2-8636-6bea8be1edfe)
![be-5](https://github.com/polisim-uni-project/polisim-website/assets/115548089/a34f98ea-19e0-4b9b-854b-9cada429cd79)
![be-6](https://github.com/polisim-uni-project/polisim-website/assets/115548089/9c4b36c7-12f4-4fb4-b003-31ae90bd14a9)
![be-7](https://github.com/polisim-uni-project/polisim-website/assets/115548089/8434ea58-ae86-4249-bdb1-227dc4fe98c4)
![be-8](https://github.com/polisim-uni-project/polisim-website/assets/115548089/887b8747-27f1-48c1-9666-4fbaa574ab70)
![be-9](https://github.com/polisim-uni-project/polisim-website/assets/115548089/e452a2ca-8619-4812-b6cc-1cd86306ce45)
![be-10](https://github.com/polisim-uni-project/polisim-website/assets/115548089/bed6bde8-3a16-4430-a321-139590f0d7a0)
![be-11](https://github.com/polisim-uni-project/polisim-website/assets/115548089/8f4bc239-49ec-490a-ba3c-e9d3322b9542)


### 💥 Problems:
The thinking process is time consuming.