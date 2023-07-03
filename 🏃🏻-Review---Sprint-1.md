## 👑 Scrum Master:
Markus

## ⏰ Time intervall:
23.05.2023 - 05.06.2023

## 🎟️ Stories:
### Story 1 - "set up a GitHub organization and Kanban board":

#### 👤 Assigned:
Theodor

#### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2?pane=issue&itemId=28917407).

#### 💡 Solution description:
Our first approach for creating a Kanban board to track our Scrum progress was using a template in Figma, see below:
<img src="https://github.com/polisim-uni-project/polisim-website/assets/25230234/06dc3bab-6992-4b2e-9d6c-96c2fcb40361" width="750">

But this didn't feel very robust:
- didn't feel very robust (a small board floating around in a giant Figma canvas)
- couldn't resize the the board or cards
- customization is tedious
- simply didn't feel professional.

Therefore we switched to using Githubs *Project* feature.
We created a new organization, so that it isn't owned by a single member but shared. We can also store multiple repositories if necessary (until now just the [repository for the website](https://github.com/polisim-uni-project/polisim-website) and create a nice README to introduce the project.
Then we created the new Project ["Polisim Kanban"](https://github.com/orgs/polisim-uni-project/projects/2) inside the website repository.
Additionally we created tags such as "priority", "deadline", "assigned", "type" to sort all the stories.
Now everyone can quickly create new stories by following the instructions in the README and afterwards write reviews in the Wiki section.

### 💥 Problems:
Githubs *Project* feature seems perfect for our case. The only unsatisfaction is coming from the fact that you can't create a Wiki for an entire organization but only for a repository. Therefore we put our Wiki inside the website repository even though it's used for the entire project, not just the web development. Also setting up custom tags for the Kanban is a little bit tricky and unclear. First we weren't sure if it is possible but we figured it out in the end.

---

### Story 2 - "deploy website on Vercel":

#### 👤 Assigned:
Theodor

#### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2?pane=issue&itemId=28917407&pane=issue&itemId=28922313).

#### 💡 Solution description:
Even though the website is not finished yet we needed a way to access the current state from anywhere for demos. Therefore we decided to find a simple and free-of-cost way. We tried Vercel. To deploy a simple website there you just have to:
- log in with your Github account
- give read permission for the repository holding the website and select it
- simply click "deploy" - Vercel automatically installs all necessary packages and hosts the application at {github-repo-name}.vercel.app.

It was so simple that we won't look for another solution (at the moment).
You can access the website here: polisim-website.vercel.app

#### 💥 Problems:
We didn't encounter any deployment issues. The only thing we should consider is taking the website offline if we know that there aren't any important demos soon, since running the website for no reason wastes computational resources. Even though it is free for us, it's still wasted energy. We haven't done so since there isn't a "stop/pause deployment" button in Vercel. We would have to remove the deployment and set it up when we need it again.

---

### Story 3 - "Set up a new figma space for documenting results and progress":

#### 👤 Assigned:
Markus

#### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=29402114).

#### 💡 Solution description:
For having a collaboration space to share ideas, we chose to setup a new figma board. I chose to use the design from the first semester to deliver a coherent appearence. The remaining dates were defined to give an overview on what to do in the next weeks.

#### 💥 Problems:
Till now, not everything is planned out till the end, therefore I created another issue to fill the remaining weeks with goals and tasks. Additionally the scrum process migrated from figma to github so figma will probably be now our main working platform, which brings the question to what extend figma will be used. We shouldn't do the same work on two different platforms.

---

### Story 4 - "Create a rough timeplan for the projects 2. phase":

#### 👤 Assigned:
Markus

#### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=29401864).

#### 💡 Solution description:
To have a rough estimate on the tasks, we have to deliver in the given timeframe, I created a roadmap with the tasks on hand. This will be useful for our sprint planning and project overview.

We expect to have the following next sprints:

- Sprint 2 - Finalize Use-Cases
- Sprint 3 - Business-Mapping
- Sprint 4 - Technology Roadmap & Planning
- Sprint 5 - Presentation Prep

#### 💥 Problems:
Not all required deliverables are written out in detail or specified as a story. Additionally, new ones will constantly be added and even the rough structure may change

---

### Story 5 - "Create overview use-case diagrams":

#### 👤 Assigned:
Theodor

#### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=29968761).

#### 💡 Solution description:
In order to get an overview over the most important use-cases we created two use-case diagrams using PlantUML.
The first diagram maps the process from buying to setting up the Polisim product. You can find the PlantUML code [here](https://github.com/polisim-uni-project/polisim-business/blob/main/diagrams/setup-use-cases.puml).
<img src="https://github.com/polisim-uni-project/polisim-business/blob/main/diagrams/images/setup-use-cases.png?raw=true" width="750">

The second diagram maps the process of running a simulation. You can find the PlantUML code [here](https://github.com/polisim-uni-project/polisim-business/blob/main/diagrams/running-simulation-use-cases.puml).
<img src="https://github.com/polisim-uni-project/polisim-business/blob/main/diagrams/images/running-simulation-use-cases.png?raw=true" width="750">

As you can see we used this opportunity to create a new repository called [polisim-buissness](https://github.com/polisim-uni-project/polisim-business) to gather all our diagrams and buissness related artifacts.

#### 💥 Problems:
As for now, we couldn't find a way to directly render PlantUML inside Githubs Markdown. Therefore everytime we change something in the code we have to recreate and export the diagram images. It's also hard to find the sweetspot between useful and too complex diagrams. But we think that they provide a good foundation and overview for our buissness map and technology roadmap which is yet to come.

---

### Story 6 - Defining Stakeholder of Polisim:

#### 👤 Assigned:
Nils

#### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=32332594).

#### 💡 Solution description:

![grafik](https://github.com/polisim-uni-project/polisim-website/assets/115548089/1ab7f811-edca-4efb-82b8-175ac9ffa778)

To find out who Polisim's potential customers are, a stakeholder map was created. Attention must be paid to who the direct stakeholders are and who the indirect stakeholders are. 

#### 💥 Problems:
It's not so easy to say who our customers might really be later on. you never know how the future will develop...