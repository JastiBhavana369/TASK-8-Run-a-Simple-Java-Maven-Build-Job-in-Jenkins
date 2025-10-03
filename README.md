# Task 8 - Run a Simple Java Maven Build Job in Jenkins

## Objective
Learn how to use Jenkins to build a simple Java application using Maven — first step into CI/CD.

## Files
- `src/main/java/HelloWorld.java`: Simple Java Hello World app.
- `pom.xml`: Maven configuration file.

## Steps
1. Start Jenkins (local or Docker):
   ```bash
   docker run -p 8080:8080 jenkins/jenkins:lts
   ```
2. In Jenkins: Manage Jenkins → Global Tool Configuration → Add Maven (e.g., Maven 3.8.6).
3. Create a Freestyle project in Jenkins.
4. In Build section, choose: Invoke top-level Maven targets → Goal: `clean package`.
5. Save and build the job.
6. Console Output → should show: **BUILD SUCCESS**.

## Outcome
- Learned Jenkins job setup.
- Triggered builds manually.
- Understood Maven build lifecycle (`compile` vs `package`).
- Read and verified Jenkins console output.

## Interview Prep
- What is Jenkins?
- How do you create a Jenkins job?
- What is Maven used for?
- How does Jenkins use build tools like Maven?
- What is the difference between compile and package in Maven?
- Where do you configure tools in Jenkins?
- How do you debug a failed Jenkins build?
