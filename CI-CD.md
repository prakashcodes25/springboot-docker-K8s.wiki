**Continuous Integration and Continuous Deployment:**
* Continuous Integration helps in detecting the problems early by running a suite of automation test cases on every commit.
* As the CI depends heavily on automated test cases, it's important to cover all the test scenarios in test cases.
* An automated build + tests + deploy will speedup the process of software release.
* Whenever a bug is encountered in either a production or other environments a test case should be written covering that particular scenario.
* Developers should integrate the code changes to master regularly. Instead of pushing one big commit at once, the commits should be small and logical.
* With CD, we can ship the changes faster to production. CI generates the artifacts and CD will deploy this same artifact to multiple environments.
* The deployment should be done with small changes regularly, instead of accumulating many changes.
* All the environments like dev, stage, QA should mirror the production environment as much as possible.
* Tools like Jenkins, Circle CI can be used to create CI CD pipelines.