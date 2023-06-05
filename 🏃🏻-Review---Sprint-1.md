## 👑 Scrum Master:
Markus

## ⏰ Time intervall:
23.05.2023 - 05.06.2023

## 🎟️ Stories:
### Story 1 - "set up a GitHub organization and Kanban board":

#### 👤 Assigned:
Theo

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
Theo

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
