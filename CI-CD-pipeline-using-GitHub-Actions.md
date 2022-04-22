# CI/CD pipeline using GitHub Actions
## Results summary:
![CI/CD pipeline summary](https://user-images.githubusercontent.com/89497585/163541988-2600b997-ff6e-407a-aeef-e5af55437464.png)

## Architecture
![CI/CD pipeline architecture](https://user-images.githubusercontent.com/89497585/163540696-82349bd1-44e4-43db-9df6-36f97440c1cc.jpg)

## Description
* CI/CD pipeline achieved using GitHub Actions. The pipeline gets triggered whenever someone makes a commit or a pull request to the main branch.
* Pipeline consists of three stages: build, test, and deploy.
  * **build:**
    * Builds angular and golang application.
    * Stores golang application build as an artifact.
  * **test:**
    * Performs API testing using Newman CLI tool.
    * Sensitive data such as AWS credentials and application secret key are stored as GitHub secrets. It creates a .env file using those secrets before running an application.
    * Stores API testing report as an artifact.
    * In case of a pull request, it proceeds irrespective of the result of video module creation API, because GitHub secrets (and hence AWS credentials) are not accessible by the pull requests.
  * **deploy:**
    * Uses AWS CodeDeploy to push code from Github repository to AWS EC2 instance.