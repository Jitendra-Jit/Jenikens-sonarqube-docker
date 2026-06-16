CI/CD Pipeline: GitHub → Jenkins → SonarQube → Docker
"I built a CI/CD pipeline across three EC2 instances. 
Whenever a developer pushes code to GitHub, a webhook triggers Jenkins, 
which pulls the latest code and runs it through SonarQube for static code analysis and a quality gate. 
If the code passes the quality checks, Jenkins copies the build artifacts to a separate Docker server over SSH, builds a Docker image, and runs it as a container. 
The app is then accessible on a browser through the exposed container port. 
The goal was to automate the path from code commit to a running, quality-checked deployment with zero manual steps."
Three separate EC2 instances, not one box: mirrors how real teams isolate concerns — a CI orchestrator (Jenkins), a code-quality service (SonarQube), and a deployment target (Docker host) shouldn't share resources or a blast radius. If the quality scanner or app server crashes, Jenkins itself stays up.
GitHub as source of truth: every change is versioned, and the webhook means the pipeline is event-driven, not something a human has to remember to trigger.
SonarQube as a gate, not just a report: the point isn't only to scan for bugs/vulnerabilities/code smells — it's that a failed quality gate should stop bad code from reaching production. That's the core CI/CD principle: fail fast, fail before deployment.
Docker as the deployment unit: packaging the app into an image means "it works on my machine" stops being a problem — the container runs identically wherever it's deployed.
