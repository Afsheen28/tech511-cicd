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

### CICD Benefits
* Works into creating a better product because you are able to get user feedback.
* Companies can instantly deploy their changes due to the support of their end users and the supportive and instant feedback.
* Rather than having to manually deploy, could automate it when using the automating part of CICD.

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
  * Cross-platform: 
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
![alt text](image-3.png)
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
* Jenkins will need to enter into the EC2 instance because that is where the deployed code is deployed.
* Will need to add public key to Github repo.
* The danger with executing jobs in the worker node is that you could possibly get the job frozen or crashed.
* If job crashes, the master node will not be able to execute any more jobs, bringing down the CICD pipeline.
* Security issues too in regards to executing jobs from the master node.
* CPU power, memory, scalability issues if workload increases.
* When Jenkins SSh's into the EC2 instance, you need to make sure that the worker nodes' IP address is added to the SG so that it can allow the app to run. However, the problem would be that the worker nodes' won't have just one IP address since the worker node's spin up different IP addresses each time. Best thing to do is set a specific SG on AWS based on the worker node's SG. This SG can then be cutomed to the SSH SG.
* Best practice of Jenkins is executing the jobs on the worker nodes. 


## 9/10/25 - Code along (Logging into Jenkins for the first time)

* After logging in, make a new project.Select "New item" and type "afsheen-first-project". 
* Choose "Freestyle project" and press "done".
* You get to the "configure" screen. In the description box, type "testing jenkins".
* Tick "discard old builds" and select maximum of 5 "builds to keep".
* Go down to "build steps" and select "execute shell". You can run shell/bash commands here.
*  In this box, put in "uname -a" to check the version of Linux" and click "save".
* To run this, click "build now" and you can also see the "console output" by clicking on the job from the dashboard and using the drop down menu. 
* Once you press "build now", you can see the job in the queue and getting ready to execute. Once it's ready, the "build executer status" will have the status of the job (success/fail).
* Once you go on the dashboard, you can find out if its been a success or not from the green tick. 

## To link 2 projects together
* Configure project 1 and go to "post build actions" and select "build other projects".
* Then add project 2 in the description box. 
* You might get a red line error and remember to take out the comma if there is only one project you would like it to execute after and then press outside the box.
* Trigger only if build is stable.
* Check by going to the build history queue and selecting the top job that has just been completed and then click the console output to check if it was successful.
* When creating a new job, make sure to add the previous job in the "copy from" section if the job is to be executed after a previous job.   

## Job 1 Code Along
* Add new item same as previous steps. I named this "afsheen-job1-ci-test.
* Tick Github project.
* For the project URL, get the HTTPS link of the github repo "tech511-sparta-test-app-cicd".
* Remember to take ".git" out and replace it with a "/".
* Scroll down on "source code management" and select "git".
* For the repository URL, get the SSH key of the repo starting with "git@github".
* Remember to add the "jenkins-to-github-key" by adding credentials.
* Once you're on the Jenkins Credentials Provider screen, the "Kind" is "SSH Username with private key".
* Leave scope as is and name the ID the same name as the key.Remeber private key (not pub).
* In the description add "to read/write to repo".
* Then select private key and enter directly and select add by copy + pasting from the github.
* In github, go to the .ssh folder and then `cat afsheen-jenkins-to-github-key` and copy and paste the beginning from the end of the key in the box given.
* Select the key you've just added from the drop down menu.
* I've got a `main` branch set as default so i changed the branch specifier to that.
* Go to "build environment" and select "provide Node & npm bin/ folder to PATH". This ensures the path to the app folder to enable it to run. 
* Select NodeJS version 20 and go down to "build steps" and "execute shell".
* Remember once the worker node runs, we are already into the repo by default. So to enable the app, we just need to cd into the app folder.
* Write these commands in the shell: `cd app`, `npm install`, `npm test`
* `npm test` runs the unit tests in the app folder.
* Save and then run by pressing "build now".

## Setting up webhook on Github:
* We need a webhook because we need to be able to see what happens to Jenkins when things happen in the github repository. Also notifies Jenkins when there's been updates in the repo.
* On github, go to settings for the repo you want to set the webhook in.
* Click "webhook" on the left side and "add webhook".
* Enter passkey.
* For the Payload URL, you need to add Jenkins' port with its IP address. Port is 8080. Once you enter it in the Payload URL, remember to add "/github-webhook/" after the port.
* Which events would you like to trigger this webhook? -> just the push event.
* Leave it as active and press add webhook.
## Setting up webhook on Jenkins:
* Go to job1-ci-test → configure → GitHub section.

* Build Triggers → select “GitHub hook trigger for GITScm polling.”

* Scroll up and change branch to dev — we want notifications about the dev branch.

## Create dev branch on Github

`git branch dev`
`git checkout dev`
`git checkout -b dev`
`git push --set-upstream` `origin dev`

* Remember to make some changes in the README.md file to change the branch to dev.
* The server should be in build queue after committing.
* It will build immediately after changes are pushed because of the webhook.
* After committing and pushing the changes, job 1 has been added in the "build queue".


# Tasks:
## Task 1: Get Job 2 Running
1. Get Job 2 working after creating a 'dev' branch on the git repo.
2. I wrote a comment on the README to trigger the pipeline from the webhook.
3. On Jenkins, I first created Job 2 by duplicating it with Job 1. (Made sure that Job 1 works).
4. In the Configuration Settings, make sure to enable the "SSH agent" and then add the following commands in the "Build Steps" section:
`git fetch --all`
`git checkout -B dev origin/dev`
`git checkout main`
`git merge dev`
`git push origin main`
5. Make sure you make edits within the repo first including committing before running the Jenkins server.
6. Then I ran it by clicking "Build".
7. It then worked by working in the queue and then finished in about 6 seconds.

## Task 2: Get Job 3 Running
1. Create an App VM first with the normal default settings but add a few rules in the security groups.
2. Add Custom TCP to port 3000 and 80. Allow them from anywhere.
3. Allow SSH from anywhere but remember this is not best practice. Remember to assign Jenkins' IP next time to SSH to only allow Jenkins to SSH in. 
4. After you create the instance, go to the Jenkins dashboard to add the SSH key into the credentials. 
5. In Jenkins -> Manage Jenkins -> Credentials -> System -> Global credentials (unrestricted) -> Add Credentials.
6. In GitBash, get into your .ssh folder and print out the aws private key: `cat tech511-afsheen-aws.pem`
7. Once printed, copy and paste from the beginning to the end without any extra characters and add it into the Jenkins credential.
8. Keep the ID and username the same and save it. 
9. Next, on Job 2, configure the job and add "post build action" to Job 3. This makes sure that as soon as Job2 is done, Job 3 starts.
10. In Job 3, in the "Build Steps" section, add the scp line of code to allows Jenkins to copy the app folder to the EC2 instance from the Github repo: `scp -i "aws_keypair.pem" -r FOLDER1/* ec2-user@ec2-<I.P>.eu-west-1.compute.amazonaws.com:/var/lib/jenkins/jobs/`. Edit this line accordingly.
11. Now try and connect to the app while writing the path. 

## Errors/blockers (for Job 3):
* Instance was not launching because I was using a wrong image/AMI. Remember to use the "Free Tier" of the 22.04 image.
* I had created an instance with no dependencies which didn't run the app once the code had started working. * I had to create another instance using my AMI and existing security groups which already had the required independencies. 
* I had written the path to the jenkins-to-github key which was one of the errors I first had in Jenkins.
* I had to select the aws private key under "SSH agent" to allow it to connect to the EC2 instance.
* My public IP was also wrong and raising an error saying that it can't find the instance or has been terminated which was wrong. Everything was perfect. I fixed this by just copying and pasting the DNS IP address once again and it was all good. 
* Tried adding the file path for the app folder and I had written the file path incorrectly:

`EC2_USER=ubuntu`
`EC2_HOST=ec2-34-240-246-227.eu-west-1.compute.amazonaws.com`
`APP_DIR=app`

`echo "Copying latest code to EC2..."`
`scp -o StrictHostKeyChecking=no -r $APP_DIR ubuntu@$EC2_HOST:~/`

`echo "Restarting app on EC2..."`
`ssh -o StrictHostKeyChecking=no $EC2_USER@$EC2_HOST << EOF`
`cd app`
`npm install`
`pm2 stop all`
`pm2 start app.js`
`EOF`

`echo "Deployment complete!"`

* After writing this code, I went on to github, cd'd into the file path where the app folder is and edited the README.md file along with `index.ejs` by cd'ing to the app folder -> view folder and then the `index.ejs` file. 
* After this, I did a `git add.`, `git commit -m "edited file"` and `git push`. This updated the repo with the new changes and told Jenkins through the webhook about the push. This then initiated all the jobs in the "build queue" in Jenkins that all worked successfully. 

![alt text](image.png)
![First change of the sparta app](image-1.png)
![Second change of the sparta app](image-2.png)