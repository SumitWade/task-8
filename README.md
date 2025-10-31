## hello-java-maven

Simple Java Maven project that prints a message and can be built by Jenkins.

### Prerequisites
- Java JDK 8 (or newer)
- Maven 3.x
- (Optional) Docker, if you want to run Jenkins via Docker

### 1) Build with Maven

```bash
mvn clean package
```

Expected result includes:

```text
BUILD SUCCESS
```

The resulting JAR will be at `target/hello-1.0.jar`.

### 2) Run the app

```bash
java -cp target/hello-1.0.jar HelloWorld
```

You should see:

```text
Hello, Jenkins + Maven!
```

### 3) Configure Jenkins (Freestyle job) to build it

1. Start Jenkins (example via Docker below) and complete initial setup.
2. In Jenkins, go to: Manage Jenkins → Global Tool Configuration → Maven → Add Maven (e.g., name: `Maven_3_8_6`, install automatically or point to a local installation).
3. Create a new job: New Item → Freestyle project → name it (e.g., `hello-java-maven`).
4. Under Source Code Management, point to your repo (or skip if building from a local workspace with a Jenkins agent that has this folder checked out).
5. Under Build → Add build step → Invoke top-level Maven targets.
   - Goals: `clean package`
   - Maven Version: select the one you configured (e.g., `Maven_3_8_6`).
6. Save and Build Now.
7. Open the build → Console Output → confirm you see `BUILD SUCCESS`.

### 4) Run Jenkins in Docker and screenshot tips

Start Jenkins LTS quickly with Docker:

```bash
docker run --name jenkins -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```

Notes:
- Initial admin password lives in `/var/jenkins_home/secrets/initialAdminPassword` (shown in container logs on first run).
- Install suggested plugins during setup.
- Configure Maven under Global Tool Configuration as described above.

Screenshot instructions:
- After the Freestyle job builds successfully, open the build page → Console Output.
- Capture the section showing `BUILD SUCCESS` along with the executed goals (`clean package`).

Screenshot (place file at `docs/jenkins-build-success.png` and it will render here):

![Jenkins Build Success](docs/jenkins-build-success.png)

### Repository layout

```
hello-java-maven/
├─ src/
│  └─ main/
│     └─ java/
│        └─ HelloWorld.java
├─ pom.xml
└─ README.md
```


