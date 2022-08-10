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
  
    <img width="500" alt="image" src="https://user-images.githubusercontent.com/40739455/183763804-7a1ece7a-24ea-4057-9f4c-662565fa400a.png">

    <img width="490" alt="image" src="https://user-images.githubusercontent.com/40739455/183763706-dc0ec48f-1cfe-4191-8a6c-d7811fb85b52.png">


* ###  Static code analysis 

    For the static code analysis, _**SonarCloud**_ scan can be configured directly from [https://sonarcloud.io/](https://sonarcloud.io/) by importing the github project. This will enable the automatic code analysis by triggering the scan for every pull request and showing the results in the PR.

    Also, SonarCloud code analysis can be set up via GitHub actions. _test.yml_ file under _.github/workflows_ is configured for triggering the analysis on push or pull request to the develop branch. This requires a SONAR_TOKEN to be added under Secrets for this project and the token can be obtained while creating a new project in SonarCloud. The automatic analysis has to be turned off for this analysis from CI to be triggered. Once set up, the project will show under your organization like below:

    <img width="1387" alt="image" src="https://user-images.githubusercontent.com/40739455/183797874-11e806bb-86c1-41cc-88e4-5569c811d0e4.png">



* ###  Dynamic Application Security testing

    Dynamic Application Security Testing (DAST) is a procedure that actively investigates running applications with penetration tests to detect possible security vulnerabilities. 




     


