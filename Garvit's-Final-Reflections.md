# Garvit's Project Reflection

> A reflection on my role, contributions, team processes, and technical understanding of the Printverse system.

---

## 1. Summary of My Role

I primarily acted as an informal architect for the project. My focus was on keeping the system cohesive, making sure components aligned with the goals, and helping team members understand how their tasks connected. I also delegated work, guided development decisions, and supervised progress throughout the timeline.

### Repositories and Work I Participated In

Relevant Issues  
• https://github.com/ssasaki1/PRODUCT-TEAM-7-CIS-486-printverse/issues/54  
• https://github.com/ssasaki1/PRODUCT-TEAM-7-CIS-486-printverse/issues/47  

Pull Requests  
• https://github.com/ssasaki1/PRODUCT-TEAM-7-CIS-486-printverse/pull/7  
• https://github.com/ssasaki1/PRODUCT-TEAM-7-CIS-486-printverse/pull/51  

### My Contribution Areas

I kept track of team progress, clarified task assignments, and helped everyone stay aligned with our overall direction. Much of my involvement was supervisory and architectural, ensuring the technical pieces fit together and supporting teammates as challenges came up.

---

## 2. Team Processes: What Worked

**The most effective part of our workflow was our scheduled in-person meetings.**  
Whenever we met as a group, we were able to resolve confusion, define the next set of tasks, and make stronger decisions. These sessions helped us navigate parts of the project that were difficult to coordinate remotely and provided clarity at important stages.

---

## 3. What We Could Improve Moving Forward

There are several areas where our team could enhance its collaboration:

• More consistent and reliable communication  
• Sharing research and findings more regularly  
• Better documentation of decisions, changes, and reasoning  

Improving these aspects would reduce confusion and help future teams maintain a stronger, more efficient development flow.

---

## 4. Technical Description of the System

### Frontend Layer  
The frontend runs on HTML, CSS, and JavaScript and is located in the public directory. It is responsible for gathering user input, displaying printer settings, handling preset actions, and communicating with the backend using fetch calls from app.js.

### Backend Layer  
The backend uses Node.js with Express.  
index.js initializes the server, connects to MongoDB, serves the static frontend, and registers all available routes.

### NLP Processing  
nlpService.js receives user-entered instructions, sends them to the OpenAI API, and returns structured printer settings.

printRoutes.js handles submitting text to the NLP service, formatting the structured result, and sending it back to the frontend.

### Preset Management  
printSettingsRoutes.js manages creating, reading, updating, and deleting presets.  
PrintSetting.js defines the MongoDB schema and db.js manages the database connection.

### Data Layer  
MongoDB stores all saved printing presets and provides persistent storage for the system.

### Frontend Control Logic  
app.js coordinates all communication between the user interface and backend, updating the UI and managing preset interactions.

### Deployment  
The system is deployed on Google Cloud Run.  
The backend and static frontend are packaged into one container and hosted as a single service.  
The domain print-verse.com is connected through GoDaddy DNS and verified in Google Cloud.

Deployment is manual and performed using gcloud commands.

---

## 5. Advice for Future Groups or My Past Self

Do not delay planning or early development.  
Create a roadmap at the beginning and follow it closely.  
Establish communication expectations early and address issues quickly when someone falls behind.  
A strong structure from week one makes the entire project significantly easier to manage.

---

