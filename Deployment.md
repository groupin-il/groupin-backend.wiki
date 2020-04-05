# Deployment notes
## Overview
This page gives a recipe for deploying a new version for the FE and BE. Deploying stuff to Azure requires installing software which might behave different under different OS's so don't be surprised of it doesn't works on your machine exactly as I describe it. Also, deploying requires secret keys and passwords that I did not place here on purpose. their location will be disclosed privately.

## Backend
### Structure
The Backend runs on what's called in Azure as an "App Service" which is something design for running web servers. The way it works is that you choose the programming language of your project (node.js, PHP, Python ...) and you give it a directory containing your project and they do the rest. it runs a docker with the required software and then runs the command it needs depending on the language. in node.js case it's "npm i" to deploy and "npm start" to run the server (I added "npm run migrate" to the deployment phase)

### Updating
There are two ways to deploy a new version to the container. my preferred one is talking to the server over git. The server's git URL is:
```url
https://groupin-deployer@groupin-web-server.scm.azurewebsites.net:443/groupin-web-server.git
```
This server behaves as a git remote that pushing to it's master branch causes the server to run a deployment process and then restart the server.
first you need to add this repo as a remote. you have to do this once
```bash
git remote add azure https://groupin-deployer@groupin-web-server.scm.azurewebsites.net/groupin-web-server.git
```
then each time you want to deploy a version you run:
```base
git push azure master
```
The server will ask for the password for the user "groupin-deployer". after giving the correct password the logs will look something like this:
```bash
Password for 'https://groupin-deployer@groupin-web-server.scm.azurewebsites.net': 
Counting objects: 3, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 322 bytes | 322.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0)
remote: Deploy Async
remote: Updating branch 'master'.
remote: Updating submodules.
remote: Preparing deployment for commit id '03591ea230'.
remote: Repository path is /home/site/repository
remote: Running oryx build...
remote: Build orchestrated by Microsoft Oryx, https://github.com/Microsoft/Oryx
remote: You can report issues at https://github.com/Microsoft/Oryx/issues
remote: 
remote: Oryx Version      : 0.2.20200114.13, Commit: 204922f30f8e8d41f5241b8c218425ef89106d1d, ReleaseTagName: 20200114.13
remote: Build Operation ID: |oNmECro54SA=.16f64adf_
remote: Repository Commit : 03591ea2309984d2761abd20271d87ec1e129ede
remote: 
remote: Using intermediate directory '/tmp/8d7d954f5f018a5'.
remote: 
remote: Copying files to the intermediate directory...
remote: Done in 0 sec(s).
remote: 
remote: Source directory     : /tmp/8d7d954f5f018a5
remote: Destination directory: /home/site/wwwroot
remote: 
remote: 
remote: Using Node version:
remote: v12.14.0
remote: 
remote: Using Npm version:
remote: 6.13.4
remote: 
remote: Running 'npm install --unsafe-perm'...
remote: 
remote: .............................
remote: added 314 packages from 361 contributors and audited 952 packages in 31.734s
remote: 
remote: 4 packages are looking for funding
remote:   run `npm fund` for details
remote: 
remote: found 4 vulnerabilities (3 low, 1 critical)
remote:   run `npm audit fix` to fix them, or `npm audit` for details
remote: 
remote: Zipping existing node_modules folder...
remote: ....
remote: Done in 8 sec(s).
remote: Executing post-build command...
remote: This is the post build script
remote: 
remote: > backend@0.0.0 migrate /tmp/8d7d954f5f018a5
remote: > sequelize db:migrate
remote: 
remote: 
remote: Sequelize CLI [Node: 12.14.0, CLI: 5.5.1, ORM: 5.21.5]
remote: 
remote: Loaded configuration file "config/config.js".
remote: Using environment "production".
remote: No migrations were executed, database schema was already up to date.
remote: Finished executing post-build command.
remote: 
remote: Copying files to destination directory '/home/site/wwwroot'...
remote: Done in 0 sec(s).
remote: 
remote: Removing existing manifest file
remote: Creating a manifest file...
remote: Manifest file created.
remote: 
remote: Done in 55 sec(s).
remote: Running post deployment command(s)...
remote: Triggering recycle (preview mode disabled).
remote: Deployment successful.
remote: Deployment Logs : 'https://groupin-web-server.scm.azurewebsites.net/newui/jsonviewer?view_url=/api/deployments/03591ea2309984d2761abd20271d87ec1e129ede/log'
To https://groupin-web-server.scm.azurewebsites.net/groupin-web-server.git
   dae60db..03591ea  master -> master
```
NOTE: the pushed branch must be master. the server will ignore anything an another branch

The second option for deploying is via FTP. The url for the ftp server is this:
```url
ftp://waws-prod-am2-301.ftp.azurewebsites.windows.net
```
The username is groupin-deployer like in the git option and with the same password.
NOTE: I did not try this method and I am not sure when the deployment process happens when you deploy like that. please avoid it and contact me if you have to use it.

### Enrironment variables
For now I (Noam) change all the environment variables manually. for you to be able to change it too you need to create an Azure account (but not a subscription) Contact me after you have done this step