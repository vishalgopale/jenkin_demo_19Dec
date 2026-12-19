# CI/CD Pipeline with Jenkins, Maven, SonarQube, Docker and Kubernetes

A step-by-step, layman-friendly explanation with a real-time use case.

## The big idea

**CI/CD** means Continuous Integration and Continuous Delivery. Every time a developer changes the code, a robot automatically tests it, packages it and delivers it to the live servers, with no manual work.

**Real-time use case: a food delivery app (like Swiggy or Zomato).** Developers add a feature, say a "Pay with UPI" button. Without CI/CD, someone would manually copy files to servers, check quality by hand and hope nothing breaks, which takes hours or days. With this pipeline, the developer pushes code and within minutes the new button is live for customers.

## Layman analogy: a cloud kitchen

| Tool | Kitchen equivalent |
| --- | --- |
| **GitHub** | Recipe book where all chefs store the recipe |
| **Jenkins** | Kitchen manager who makes sure every step happens in order |
| **Maven** | Chef who gathers ingredients (dependencies) and cooks the dish (compile and build) |
| **SonarQube** | Food inspector who checks hygiene and quality before serving |
| **Docker** | Sealed, standard lunch box so the food reaches anywhere unchanged |
| **Docker Hub** | Warehouse where sealed lunch boxes are stored |
| **Kubernetes** | Delivery fleet manager who sends boxes to many outlets and replaces any that fail |

## The pipeline flow (the diagram)

1. **GitHub (checkout):** Jenkins pulls the latest code. *Use case: the "Pay with UPI" code is fetched.*
2. **Code compile (Maven):** Human-readable Java code is converted into machine-readable form. Syntax errors are caught here. *Use case: a missing bracket stops the pipeline immediately.*
3. **Static code analysis (SonarQube):** Scans the code without running it for bugs, security holes, duplicate code and bad practices. *Use case: it flags a hard-coded password that could leak customer data.*
4. **Code build (Maven):** Packages the code into a deployable file (a `.jar` or `.war`). *Use case: the whole app becomes one shippable file.*
5. **Docker build:** Wraps the app, Java and all its settings into a Docker image. *Use case: it runs the same on a laptop, a test server and production, so "it works on my machine" problems disappear.*
6. **Push to Docker Hub:** The image is uploaded to a central registry. *Use case: any server can now download this exact version.*
7. **Deploy to Kubernetes:** Kubernetes pulls the image and runs it as containers. *Use case: during Diwali sale traffic, Kubernetes runs 10 copies of the app, and if one crashes it starts a new one automatically.*

## The 16 steps explained

### Phase 1: Set up the base (Steps 1 to 4)

- **Step 1: Create a GitHub repository and upload the project files.** This is your central code storage, and it also keeps version history.
- **Step 2: Create an EC2 instance as the Jenkins server.** EC2 is a rented virtual computer on AWS, and this one becomes the "kitchen manager's office".
- **Step 3: Open port 8080 in the inbound rule (Security Group).** Jenkins listens on port 8080. Without opening it, the AWS firewall blocks your browser, like a shop with its door locked.
- **Step 4: Connect to the Jenkins server.** Log in to the EC2 machine over SSH (PuTTY, MobaXterm or terminal) to run commands.

### Phase 2: Install and open Jenkins (Steps 5 to 7)

- **Step 5: Install Java JDK 17.** Jenkins is written in Java and cannot run without it, like a car needing fuel.
- **Step 6: Install Jenkins.** Add the Jenkins repository, install it and start the service.
- **Step 7: Access the Jenkins GUI in a browser.** Open `http://<EC2-public-IP>:8080`, enter the initial admin password from the server, install suggested plugins and create your admin user.

### Phase 3: Create the pipeline (Steps 8 and 9)

- **Step 8: Create and configure the pipeline.** A pipeline is a script (a `Jenkinsfile`) that lists the stages: checkout, compile, analyse, build and so on. It is the recipe for the manager.
- **Step 9: Install the Pipeline Stage View plugin.** It shows each stage as a colored box, green for pass and red for fail, so you can see where a failure happened.

### Phase 4: Add the quality and build tools (Steps 10 to 12)

- **Step 10: Install and configure Maven with Jenkins.** Install the Maven plugin, then register Maven under *Manage Jenkins → Tools* so Jenkins knows where to find it.
- **Step 11: Install and configure SonarQube with Jenkins.** Run the SonarQube server (usually on port 9000), generate an access token, add the SonarQube plugin to Jenkins and store the token as a credential. Jenkins can now send code for inspection.
- **Step 12: Configure Maven for the code build.** Add a Maven build stage to the pipeline (`mvn clean package`) that produces the final `.jar` or `.war`.

### Phase 5: Containerise and ship (Steps 13 and 14)

- **Step 13: Install Docker and build the Docker image.** Install Docker on the Jenkins server, give the `jenkins` user permission to use it, and write a `Dockerfile` that tells Docker how to pack your app.
- **Step 14: Push the image to Docker Hub.** Create a Docker Hub account, store its credentials in Jenkins and add a stage that runs `docker push`. The image is now stored online.

### Phase 6: Deploy and automate (Steps 15 and 16)

- **Step 15: Deploy the image to Kubernetes.** Write deployment and service YAML files and apply them to the cluster (EKS, Minikube or a kubeadm cluster). Kubernetes pulls the image from Docker Hub, runs the containers and exposes the app to users.
- **Step 16: Automate the process.** Set up a GitHub webhook or Poll SCM so the pipeline triggers on every code push. From then on, `git push` leads to the live app with no human clicking.

## End-to-end story

1. Cloud-Messenger, a developer, pushes the "Pay with UPI" code to GitHub.
2. A webhook wakes Jenkins.
3. Jenkins fetches the code and Maven compiles it.
4. SonarQube checks quality, and if the quality gate fails, the pipeline stops and Cloud-Messenger is notified.
5. Maven builds the `.jar`, Docker wraps it in an image, and the image goes to Docker Hub.
6. Kubernetes pulls the new image and does a rolling update, replacing old copies with new ones one at a time.
7. Customers see the new feature with zero downtime.

## Why companies use this

- **Speed:** release in minutes instead of days.
- **Fewer bugs:** automatic quality checks catch problems early.
- **Consistency:** Docker removes "works on my machine" issues.
- **Scalability and self-healing:** Kubernetes handles traffic spikes and crashes.
- **Less manual work and human error:** everything is repeatable.

## Common issues to watch for

- Jenkins not opening in the browser usually means port 8080 is missing from the Security Group.
- Docker "permission denied" errors mean you need `sudo usermod -aG docker jenkins` and a Jenkins restart.
- Use a t2.medium or larger for EC2, because Jenkins plus SonarQube is heavy on a free-tier micro instance.
- Never hard-code Docker Hub or SonarQube credentials in the pipeline script. Use Jenkins Credentials.
