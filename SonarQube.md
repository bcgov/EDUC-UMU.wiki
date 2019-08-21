SonarQube is a code analysis software, and is used in this project to measure code quality. SonarQube defines code quality using five different metrics:
* Bugs
* Vulnerabilities
* Code Smells
* Test Coverage
* Duplications

## Bugs
SonarQube has several programming languages builtin, allowing it to search for bugs that would cause errors. This project uses the default javascript method for bug searching, but it is possible to configure SonarQube to use different rules during it's analysis.

## Vulnerabilities
This project uses SonarQube with OWASP ZAP to search for vulnerabilities. The builtin SonarQube vulnerability scanner analyzes the static code for insecure methods and functions. OWASP ZAP scans a webpage for common web vulnerabilities (http headers, certificates, etc). Used in combination, OWASP ZAP and SonarQube ensure your project does not contain any obvious vulnerabilities. It should be noted that neither of these technologies scan dependencies used in a project, so using something like [Snyk](https://snyk.io/) or GitHub security is also recommended.

## Code Smells
This metric is more abstract than the other four, and attempts to measure the maintainability of your code. Factors such as readability, time to change a function, and re-usability are considered to generate this metric. While this metric doesn't have anything to do with the functionality of your code, it is important to keep this number as close to zero to reduce headaches in the future.

## Test Coverage
Test coverage requires an external testing suite (junit, jest, mocha, etc) to provide a test coverage file. Using this test coverage file, SonarQube provides visualizations and indications on how you can improve testing. Most popular test suites have SonarQube reporters; for this project I used jest which has a jest-sonarqube plugin.

## Duplications
The duplication metric is relatively straightforward as it provides the number of code blocks that are duplicated in your code. This metric attempts to reduce spaghetti code by notifying you what blocks do not need to be repeated.
