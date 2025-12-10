# Project Reflection

## A. Inventory of Work and Contributions

This section summarizes my direct contributions to the Printverse project, including issues, responsibilities, development work, and team involvement.

### Issues I Worked On
Issue 43  
https://github.com/ssasaki1/PRODUCT-TEAM-7-CIS-486-printverse/issues/43

Issue 45  
https://github.com/ssasaki1/PRODUCT-TEAM-7-CIS-486-printverse/issues/45

Issue 47  
https://github.com/ssasaki1/PRODUCT-TEAM-7-CIS-486-printverse/issues/47

Issue 48  
https://github.com/ssasaki1/PRODUCT-TEAM-7-CIS-486-printverse/issues/48

Issue 54  
https://github.com/ssasaki1/PRODUCT-TEAM-7-CIS-486-printverse/issues/54

### Summary of Responsibilities

I was responsible for creating the basic structure of the project and determining the visual design direction. This included organizing the layout, building the foundation of the user interface, and establishing consistency in the overall look and feel. I also supported the team by helping finalize the visual details toward the end of the project.

Throughout the project I participated in all standup meetings, shared ideas, and contributed to planning discussions that helped move the project forward. I also reviewed most of the code and pull requests, which required testing new changes before merging them to ensure quality and functionality.

## B. What Worked for the Team

Regular in-person team meetings were the most effective part of our workflow. Communicating through messages and phones was difficult for us, so meeting face to face helped us understand tasks, plan next steps, and resolve issues more efficiently.

Example:  
Issue 46 shows one of the situations where we needed team discussion to address next steps.  
https://github.com/ssasaki1/PRODUCT-TEAM-7-CIS-486-printverse/issues/46

## C. Areas for Improvement

Our team needs improvement in communication. Establishing clearer expectations and responding promptly would help the workflow move forward more smoothly. Using structured communication strategies, such as scheduled check-ins or shared status updates, could significantly improve our future collaboration.

## D. Technical System Design Overview

Printverse uses a frontend built with HTML, CSS, and JavaScript located in the public folder. The frontend handles user input, printer setting displays, quick actions, preset management, UI updates, and communications with the backend through fetch calls in app.js.

The backend is built with Node.js and Express. The entry file index.js initializes the server, connects to MongoDB, serves the frontend, and registers all routing logic for instruction parsing and preset management.

The NLP service is implemented in nlpService.js. This service receives text from the frontend through printRoutes.js, sends the text to the OpenAI API, receives structured JSON responses, and returns them to the frontend.

printRoutes.js manages the parse instructions endpoint. It receives user input, sends it to the NLP service, processes the structured AI output, and returns organized printer settings to the frontend.

printSettingsRoutes.js handles preset operations such as creating, loading, updating, and deleting printer presets. It communicates with the PrintSetting Mongoose model to store and retrieve data from MongoDB.

MongoDB stores all saved printer settings. The database connection is configured in db.js, and PrintSetting.js defines the schema for stored presets.

The app.js file in the frontend manages all communication with the backend. It sends text to be parsed, receives JSON settings, updates the UI, saves presets, loads them, edits them, and syncs changes back to MongoDB.

The application is deployed on Google Cloud Run. The Node.js backend and the static frontend are packaged into a container and deployed as a single cloud service.

A custom domain, print-verse.com, was purchased from GoDaddy and linked to the Cloud Run service by verifying the domain in Google Cloud and configuring DNS records in GoDaddy.

Deployment is done manually using gcloud commands. There is no automated CI or CD pipeline in place.

The complete workflow is that the user submits text in the frontend, app.js sends it to the backend, printRoutes.js forwards it to nlpService.js, the AI returns structured settings, the frontend displays them, and printSettingsRoutes.js stores or retrieves presets from MongoDB.

## E. Advice for Future Students

I would tell my past self and future students to schedule weekly meetings from the beginning, set clear communication expectations, and always respond to teammates quickly. Strong communication early on prevents confusion later and makes the entire project smoother.
