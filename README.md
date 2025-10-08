## CICD with Jenkins
# Demo
* Set app repo in 'jenkins' folder
* Use dev branch
* Jenkins is an automation tool
* Once we have our app repo, add a line under the line where the app is working to the date and time of changes made.
* Git add and git push the files.
* Once you go into Jenkins, the job will be at the build queue where it merges the changes from the dev branch to the main branch.
* Once the job gets to the execution, the app will be deployed to an EC2 instance using the CICD pipeline. 
* Then reload the instance on AWS and see the changes made. 
* Beneficial for end users as change is deployed really quickly.

## Intro to CI/CD and Jenkins
### What is CI? Benefits?
What is CI?
* Continuous Integration
* Triggered by: Developers that are frequently pushing their code changes to a shared repository.
* Tests are automatically run on the updated (pushed) code.
* If the tests pass, the updated code gets integrated/merged with the main code base.

What are its benefits?
* Help to quickly identify and resolve integration bugs early:
  * This reduces cost and complexity of project management
* Helps to maintain a stable and functional software build
  
### What is CD? Benefits?
What is CD?
* Continuous Deployment/Delivery
* Continuous Delivery
  * The software is always in a deployable state and CAN be pushed into production at any time.
  * Code will be usually bundled together in an "artifact". 
  * Often invloved producing a deployable artifact.
  * Used when we want human intervention:
    * A human to make the decision on when to deploy it live.
    * Always have stable/functional software ready to deploy. 
* Continuous Deployment
 * Automatically deployed without human intervention.
 * Could automatically get deployed too. 
 * Usually still produces a deployable artifact, but also automatically deploys it, often to production. 

What are its benefits?
* Removal of human approval, so deployment is automated.

### What is Jenkins?

* An open source, does not need a licence to use it.
* An automation server/tool.
* Primarily used for CICD, but can automate much more.

### Why use Jenkins?

* Automation of CICD helps to avoid human error and reduce manual interventions.
* Extensibility:
  * Over 1800+ plugins to support variety of tools and programming languages.
  * Scalability: Can add nodes/agents to handle jobs/projects that need to be run.
  * Community support
  * Customisation
  * Cross-platfor: 
    * Works in Windows, Linux, MacOS

Disadvantages:
* Can be complex for beginners due to number of plugins, configurations trying to be set up.
* Maintenance overhead
* GUI inteface - not so modern?

Stages of Jenkins for a CI/CD pipeline

1. Source Code Management(SCM)
2. Build e.g. compile the code
3. Test
4. Package into a deployable artifact
5. If continuous deployment, then deploy.
6. Monitor - setting up/integrating the application with monitoring/logging tools.

What alternatives are there for Jenkins?
* GitHub Actions
* GitLab ci
* Travis CI
* Bamboo
* TeamCity
* GoCD
* Axure Pipelines

## Why build a pipeline? Business Value?

* Faster time to market
* Improved quality of software by catching bugs earlier.
* Productivity of developers - they can concentrate on writing code and devloping features.
* Helps with cost savings.
  
## Create a general diagram of CICD

* Starts with a trigger (need a web hook):  developer doing a git push
* 1st thing we do when the pipeline starts running is test the code.
* 2nd thing we do is merge the changes to the main branch.
* The first 2 jobs is called the CI.
* The last job is to deploy the code to EC2 instance. This is called the CD.

## How CICD Pipeline on Jenkins works

* Trigger a git push from the dev branch. Files get sychronized and configured to our GitHub repo.
* Github repo then tell Jenkins that there has been a git push. This is called a web hook. Essentially notifying changes once changes has been made. 
* Jenkins needs to be able to listen to the web hook.
* Jenkins are made up of master node, which uses agent/worker nodes that responses to work coming in. 
* Master nodes organising the nodes. Worker nodes run the jobs.
* We normally have 3 jobs that each lead to the other. 
* Job 1: tests code on dev branch. If test fails, job 2 doesn't run and notification is sent.
* Job 2: If test is successful, the code is merged from dev branch to main branch. 
* Job 3: If job 2 is successful, then job 3 deploys code to EC2 instance. 
* Could also have just the master node executing the jobs rather than with the help of worker nodes. 
* For job 2 (merge code) to work, we need to give the master node our SSH key. 
* Worker nodes will only be accessed through Master node.
* Master code will also have the private key to access the worker nodes.
* The AWS EC2 instance will already be running and will use the master node which will have access to SSH to copy the code to the EC2 instance and deploy the code. 
* In order to SSH into the the EC2 instance, the private key (.pem file) will be used. 

* Will need to add public key to Github repo.