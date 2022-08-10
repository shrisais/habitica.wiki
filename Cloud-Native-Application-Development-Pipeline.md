# Habitica Cloud Native Pipeline

## Introduction

   This project is intended to convert a classical database-connected web application to a cloud-native application that is continuously tested and deployed using a DevSecOps pipeline. For the purpose of this project, an open source application called **Habitica** - a habit building program which treats your life like a Role Playing Game is used.


## Steps for building the pipeline

* Prerequisite : 
  * Github Account
  * Docker for Desktop
  * Node 14 and NPM 6
  * Sonar Cloud account (GitHub account can be used)
  * Stack Hawk account (GitHub account can be used)
  * GCloud account
  * Terraform

* ###  Project set up
  
    The original project is available at [https://github.com/HabitRPG/habitica](https://github.com/HabitRPG/habitica) and does not have the code to the cloud native pipeline. 

    To install habitica with cloud native pipeline, fork [https://github.com/shrisais/habitica](https://github.com/shrisais/habitica) repository to automatically make a new repository in your account and set up the remotes when you clone it. Next, clone **your** copy of Habitica's repository with the command : `git clone https://github.com/YourUsername/habitica.git`
After you have cloned Habitica's repository, you will be in the develop branch by default. This is the correct branch to be in when installing Habitica locally. 

    Run `npm install` to install packages and its dependencies. If that command shows errors, try rerunning it two or three times in case the failures are from timeouts while retrieving packages from the internet. If that doesn't help, run npm ci, which will delete the node_modules folder and reinstall all packages with [some differences in the installation process](https://docs.npmjs.com/cli/ci.html).



* ###  Running habitica in docker

    Remain in the top level directory for the next few steps. Use the following command to bring the docker containers up.
    ```bash
    docker-compose -f docker-compose.dev.yml up -d
    ```
    This will build using _Dockerfile-Dev_ and deploy 5 containers under habitica - mongo-1, server-1, client-1, prometheus-1, grafana-1 each running on different ports as below: 

    <img width="300" alt="image" src="https://user-images.githubusercontent.com/40739455/183761026-471660c8-3f54-4565-9d41-441535de553a.png">
   
    The health of the server and the client can be seen by running 
    ```bash
    docker ps
    ```
    in the terminal and health status will be displayed under STATUS as below:

    <img width="1352" alt="image" src="https://user-images.githubusercontent.com/40739455/183764778-2ed995e7-5c05-4ec7-bd02-7ebbc06bec97.png">




    Now, mongo-db collections can be accessed by running the following commands in the docker container
    ```bash
    sudo docker exec -i -t habitica-mongo-1 bash # to access the container
    
    mongo # to start the mongo shell script
    
    show dbs # to show all databases
    
    use habitrpg # to use the habitrpg DB
    
    show collections # to show different collections in habitrpg
    ```
    After the execution of the above commands, the following output will be seen in the terminal

    <img width="400" alt="image" src="https://user-images.githubusercontent.com/40739455/183761855-a1af5599-07bd-4b27-8e3c-ab63c84685dd.png">

    
    As we can see that the client is running on 8080, hitting `http://localhost:8080` will show the habitica home page

    <img width="500" alt="image" src="https://user-images.githubusercontent.com/40739455/183762984-352d7bae-e9e5-4d1f-88ba-f729fef46f61.png">

    Similarly, hitting the ports 9090 and 9095 will show the prometheus and grafana respectively.
  
    <img width="480" alt="image" src="https://user-images.githubusercontent.com/40739455/183763804-7a1ece7a-24ea-4057-9f4c-662565fa400a.png">

    <img width="470" alt="image" src="https://user-images.githubusercontent.com/40739455/183763706-dc0ec48f-1cfe-4191-8a6c-d7811fb85b52.png">


* ###  Static code analysis 

    For the static code analysis, _**SonarCloud**_ scan can be configured directly from [https://sonarcloud.io/](https://sonarcloud.io/) by importing the github project. This will enable the automatic code analysis by triggering the scan for every pull request and showing the results in the PR.

    Also, SonarCloud code analysis can be set up via GitHub actions. _test.yml_ file under _.github/workflows_ is configured for triggering the analysis on push or pull request to the develop branch. This requires a SONAR_TOKEN to be added under Secrets for this project and the token can be obtained while creating a new project in SonarCloud. The automatic analysis has to be turned off for this analysis from CI to be triggered. Once set up, the project will show under your organization like below:

    <img width="1387" alt="image" src="https://user-images.githubusercontent.com/40739455/183797874-11e806bb-86c1-41cc-88e4-5569c811d0e4.png">



* ###  Dynamic Application Security testing

    Dynamic Application Security Testing (DAST) is a procedure that actively investigates running applications with penetration tests to detect possible security vulnerabilities. 

    For this project, _**StackHawk**_ is used as dynamic application and API security testing tool. The GitHub account can be used to create an account with StackHawk. Once signed in, clicking on _Add an app_ will automatically walk you through the next steps. The StackHawk CLI is a light weight tool to run scans, as well as provides commands to validate _stackhawk.yml_ files. 

    ``` bash
    # authenticate with your apikey
    hawk init
    # start hawkscan
    hawk scan

    ```

    The first scan on the project may take a while and report the results in [https://app.stackhawk.com/scans](https://app.stackhawk.com/scans) 
    
    <img width="500" alt="image" src="https://user-images.githubusercontent.com/40739455/183799434-68751eb6-ce2b-49a2-940b-725c7d43ec2f.png">

    Alternatively, this tool can also be set up via GitHub Actions. _hawkscan.yml_ file under _.github/workflows_ is configured for triggering the analysis on push or pull request to the develop branch. This is a minimal configuration file pointing to the dev env. 

    Since we have the app only running in our local, we will launch an Nginx container listening on port 8080. Then we will scan it at the localhost address where we have our app running. This also requires authentication, HAWK_API_KEY, to be added to the repository secrets which is obtained during setup in the StackHawk. 


* ###  Persistent data in shared DB cluster
  
      We are using Mongo DB for storing persistent data, A shared DB can be achieved by using replica sets in Mongo DB which is a group of mongod processes that maintain the same data set. Replica sets provide redundancy and high availability, and are the basis for all production deployments. The docker-compose file containing the configurations for 3 replica sets are added to _docker-compose.shared.yml_ in the top directory. Once the containers are started, we can see that the mongo-init container starts and executes the command to add the instances to the same replica set and immediately exits. 

   <img width="1024" alt="image" src="https://user-images.githubusercontent.com/40739455/184006928-d7004bf1-1a2f-4e19-bb7c-dcedd2d6f600.png">

    Now one of three mongo instances will become the primary and the others will be secondary. This can verified by executing the commands in the docker containers as below:

    <img width="400" alt="image" src="https://user-images.githubusercontent.com/40739455/184007968-35b26be6-4b0d-4600-abbb-88a5f76189e0.png">
    <img width="420" alt="image" src="https://user-images.githubusercontent.com/40739455/184008111-c5e241aa-1f02-411a-b291-bcd83bc2dbb3.png">




* ###  Blue-green pipeline

     The idea of blue-green pipeline is that instead of having just one production environment, there are two identical ones: blue and green. They take turns actively running the service. A new version is deployed to the environment that is not currently active. Only after the service successfully starts up there and passes all health checks is that environment marked as active. The old active environment is then stopped and prepared to receive the next deployment. We are using _**nginx**_ for this pipeline. 

     
     <img width="400" alt="image" src="https://user-images.githubusercontent.com/40739455/183808638-adfe1b50-a251-41c6-af11-157d2cf1e26a.png">


     In the top directory of the project, there are two docker-compose files. _docker-compose.blue.yml_ and _docker-compose.green.yml_. These files use different versions of the docker image to build the application. Since we have changed only the client side code, the client service is added to the _docker-compose.green.yml_ under the same _habitica_ network. 

     Next we have also added _docker-compose.nginx.yml_ that routes the requests from blue to green app version or vice versa. This is configured in _nginx-conf.d/habitica.conf_ where it listens to port 80 and routes the requests to client:8080 or client-green:8080. When the new app is ready we can send the Nginx container a SIGHUP signal. This will make it re-read the configuration and restart itself without dropping any requests.

    ``` bash
    docker kill -s HUP habitica-nginx-1 
    ```

    The difference between the two versions is the change in background color of the habitica homepage. First, we start the blue version containers, followed by the nginx container. Then we change the habitica.conf to route to `http://client-green:8080;` and run the above docker command. Now hit the same endpoint which is `http://localhost:3030`. We would be able to see the change in the background color as below:

   <img width="500" alt="image" src="https://user-images.githubusercontent.com/40739455/183803198-ea907650-30b5-4eb4-9eaf-f0067a3088cb.png">
   <img width="500" alt="image" src="https://user-images.githubusercontent.com/40739455/183804207-b1124d84-6682-438c-9b4c-70a5c75ece83.png">

  
    Then bring all the containers down one by one using:

    ``` bash
    docker-compose -f docker-compose.nginx.yml down
    docker-compose -f docker-compose.green.yml down
    docker-compose -f docker-compose.blue.yml down 
    ```

* ###  Deploy in cloud using Terraform script

    In this section, we will deploy the docker containers with Prometheus & Grafana in Google Cloud Platform. This will require a new project added and a service account set up in GCloud. A Service Account is a special kind of account used by an application (Terraform in this case) to make authorized API calls. Generate a key for the service account and store it under GOOGLE_CREDENTIALS in GitHub repository secrets. Also a storage bucket has to be created to store the terraform state files.

    The files _terraform-start.yml_ and _terraform-stop.yml_ can be used to trigger deployment and destruction of the infrastructure respectively. Once the infrastructure is all set up, the compute engine API panel will show the CPU utilization as below. 

    <img width="461" alt="image" src="https://user-images.githubusercontent.com/40739455/184041191-f7f20edc-6f65-489e-9576-992444899cf7.png">

    Then, the external ip address will be printed in the workflow and can be used to access the application, prometheus and grafana at their respective ports. 

   <img width="1436" alt="image" src="https://user-images.githubusercontent.com/40739455/184041383-6874ed7a-22e6-4e21-80c9-4c91c5cf1b3a.png">

