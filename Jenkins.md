This project uses Jenkins to build and deploy the main application and supporting applications (SonarQube,OWASP ZAP, etc) in OpenShift. While this application can be built and served independently of Jenkins, the automation provided by Jenkins makes the journey from development to production much easier.

For this project, we are using additional Jenkins plugins to allow us to automate things like testing and reporting. In addition to the plugins included with the BC Gov Pathfinder Jenkins image provided in OpenShift, this project uses the following plugins:

## NodeJS
Using the NodeJS plugin allows the pipeline to run commands like "npm" directly in the Jenkins node. This allows us to perform testing without setting up an entire Docker container, which would take several extra minutes. Additionally, this allows us to run any scripts defined in our package.json directly in the node.

## Gradle
Gradle is used by the SonarQube and OWASP ZAP applications. These utilities are built using the gradlew shell command, and therefore need the tools that allow this command to be executed.