# Habitica Cloud Native Pipeline

## Introduction

   This project is intended to convert a classical database-connected web application to a cloud-native application that is continuously tested and deployed using a DevSecOps pipeline. For the purpose of this project, an open source application called **Habitica** - a habit building program which treats your life like a Role Playing Game is used.


## Steps for building the pipeline

* Prerequisite : 
  * Github Account
  * Docker for Desktop
  * Node 14 and NPM 6

* ###  Project set up
  
    The original project is available at [https://github.com/HabitRPG/habitica](https://github.com/HabitRPG/habitica) and does not have the code to the cloud native pipeline. 

    To install habitica with cloud native pipeline, fork [https://github.com/shrisais/habitica](https://github.com/shrisais/habitica) repository to automatically make a new repository in your account and set up the remotes when you clone it. Next, clone **your** copy of Habitica's repository with the command : `git clone https://github.com/YourUsername/habitica.git`
After you have cloned Habitica's repository, you will be in the develop branch by default. This is the correct branch to be in when installing Habitica locally. 

    Run `npm install` to install packages and its dependencies. If that command shows errors, try rerunning it two or three times in case the failures are from timeouts while retrieving packages from the internet. If that doesn't help, run npm ci, which will delete the node_modules folder and reinstall all packages with [some differences in the installation process](https://docs.npmjs.com/cli/ci.html).



* ###  Running habitica in docker

    Remain in the top level directory for the next few steps. Use the following command to bring the docker containers up. 
`docker-compose -f docker-compose.dev.yml up -d` This will build and deploy 5 containers under habitica - mongo-1, server-1, client-1, prometheus-1, grafana-1 each running on different ports




