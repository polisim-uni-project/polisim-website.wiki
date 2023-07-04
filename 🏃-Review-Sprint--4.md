## 👑 Scrum Master:
Nils

## ⏰ Time intervall:
26.06.2023 - 03.07.2023

## 🎟️ Stories:

### Story 1 - update website with UI prototypes:

#### 👤 Assigned:
Theodor

#### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=31678606).

#### 💡 Solution description:
We've created UI prototypes which now had to be displayed on our website. For that we added a "Demo" section to the website which contains two images: On previewing our Polisim Software and on the Polisim Simulation Dashboard prototype along with links to a Figma space. Here is how it looks:
![image](https://github.com/polisim-uni-project/polisim-website/assets/25230234/4c392068-fbf6-4a18-92c6-1a3030d81205)


#### :boom: Problems:
Making this part responsive was a bit more tricky than it looks like. Also the "Demo" section interferes a little bit with the "Process" section because the latter has a "book a demo" button which doesn't make sense if right afterwards comes the "Demo" section. This will be dealt with in a new story or parts as the [build website with React and Three-JS](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=28922300) story.

---

### Story 2 - integrate isometric room video into website:

#### 👤 Assigned:
Theodor

#### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2?pane=issue&itemId=30558724).

#### 💡 Solution description:
After the isometric rooms were created and combined into a looping video it was ready to be implemented on the website. We integrated it into the "process" section of our website:
![image](https://github.com/polisim-uni-project/polisim-website/assets/25230234/193bf920-7329-49c7-969f-73e2ca8eccc7)

#### :boom: Problems:
The integration into the website is far from flawless. This is mainly because the video is transparent which is handled differently in many browsers. More precisely, we used the .webm video format which turned out to have a black background on the Safari browser. Also, the video doesn't integrate seemlessly into the design, since it is visually quite different from the rest of the elements. Putting it where it is now was still the best looking solution.

---

### Story 3 - technology roadmap for trainingssystem:

### 👤 Assigned:
Nils

### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=31299381).

### 💡 Solution description:

![grafik](https://github.com/polisim-uni-project/polisim-website/assets/115548089/67d27d0a-56d3-47d2-8f8f-f251a8b13798)
![grafik](https://github.com/polisim-uni-project/polisim-website/assets/115548089/dc31260c-5e56-492d-833e-c8ac49f77a75)
![grafik](https://github.com/polisim-uni-project/polisim-website/assets/115548089/cb7091da-8f54-4c9c-8db9-a5957eb8351c)

*the technology roadmap was created in collaboration with chatgpt

### 💥 Problems:

- Complex data acquisition: Acquiring hypothetical training data could pose a challenge as there may be difficulties in finding high-quality and representative data for specific scenarios.

- Selection of suitable AI models: Choosing the right generative AI models could be challenging as there is a variety of models available, and theoretical investigations and comparisons would be necessary to identify those that best meet the hypothetical requirements.

- Interaction design and user experience: Developing a hypothetical user-friendly interface and intuitive interaction design requires careful planning to ensure that hypothetical users can effectively utilize the training system.

- Performance and scalability issues: In a hypothetical environment, performance bottlenecks and scalability problems could theoretically occur, which would need to be identified and addressed through simulation-based testing and optimization to ensure system performance.

---

### Story 4 - find better images for the UI:

### 👤 Assigned:
Nils

### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=31844639).

### 💡 Solution description:

Since our focus is to train police officers better and as peacefully as possible, existing images had to be replaced with more neutral images. Our software should not show any glorification of violence in the software as well as in the promoting phase, which is why only neutral images have to be used.

### 💥 Problems:

It is a challenge to find acceptable images, as the best images come with a subscription. Also, you have to make sure that the images have a high resolution, otherwise they will be displayed pixelated in the software. Since images from real operations are not available to the public and are usually not eligible as placeholder images, the process of finding images takes a lot of time.

---

### Story 5 - build website with React and Three-JS:

### 👤 Assigned:
Theodor

### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=28922300).

### 💡 Solution description:

A big part of our MVP is a website displaying what our product does, how it works and showcasing prototypes. The website was in development since the first sprint and has been steadily worked on. It now is ready for the MVP demo.
It consists of the following sections:
1. the hero section, displaying our slogan and a catchy interactive 3D head that follows the mouse cursor
2. a section, which displays the features, our vision and the process of our product along with an illustration and 3D animation to help understand it
3. the prototype demo section, which showcases the Polisim sotware prototype and dashboard desgin with links to a public Figma space

The technologies used to build the website are:
1. ReactJS as a frontend framework
2. Three-JS for the 3D head
3. Chakra UI as an UI framework

Additionally, ChatGPT was used to help understand Three-JS and Chakra concepts and troubleshooting the code.
Here is a picture of the landing/hero section:
![image](https://github.com/polisim-uni-project/polisim-website/assets/25230234/c2f7a3ef-ab36-4adc-83f4-fca18d55b3e1)

The website is available on https://polisim.vercel.app/ as long as necessary for demo purposes.

### 💥 Problems:
The 3D head is a big asset which can take a few seconds to load. This could be repelling for potential customers, but for demos it is fine. This is omething that has to be taken care of in the future. Also, even though the website is responsive, making the head looking good on mobile was quite a challenge so we decided to show it only on a bigger veiwport. Another problem is the video of the 3D animation which was discussed in Story 2 above.

---

### Story 6 - build isometric rooms for MVP with blender:

### 👤 Assigned:
Markus

### 🔗 Link:
You can find the story [here](https://github.com/orgs/polisim-uni-project/projects/2/views/1?pane=issue&itemId=30558665).

### 💡 Solution description:

To better demonstrate the user journey, we settled on making a 3D Animation. Since I had prior knowledge in Blender, this was the weapon of choice. I modeled the 4 rooms an imported free 3d assets to the scene. Afterwards, I added Lights, a camera and the characters that needed to be animated. With that, the only thing to do was to import animations for the characters and rendering the scenes. To save rendering time, I made sure, that the animations were loopable, so I could chain them together in post.

![image 74](https://github.com/polisim-uni-project/polisim-website/assets/68401216/ea184633-0d5d-4e73-8a4d-7d0867161cb4)

### 💥 Problems:
Rendering took pretty long so I had to have a good time strategy.

---