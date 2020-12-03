# Introduction
After our team worked on the AccessMyResearch project for a few months, we encountered a few issues. Below is each issue and solution. If you encounter any issues that you think others might encounter too, then please post the solution on this page.
# Solutions to Common Issues
## 1.`'vue-cli-service' is not recognized...`
This happens if the vue-cli-service dependency is not installed. It means you probably forgot to run `npm install`
> To fix this, you can type the command `npm install` into the terminal to install all dependencies
## 2. I pulled the latest from Git and now I have some errors
Most likely, this was caused by a dependency mismatch in Node.js. Maybe the newer version of the branch has some new dependencies, or maybe they are just different versions.
> To fix this, **delete** `package-lock.json` & the `node_modules/` folder, then run `npm install` to download all of the dependencies again.

> *Alternatively*, you can type the command `npm ci` into the terminal to do a **clean install** of all the dependencies, but this might not work if there are new dependencies

## 3. I cannot download Docker on Windows 10 Home
Docker Setup for Windows 10 Home
**Video Tutorial:** https://www.youtube.com/watch?v=YH3sutAsxEM 

**What you will need:**
1) Oracle Virtual Box
2) Make sure Virtualization is enabled in BIOS (Restart > ESC or F10 (click it until Start Menu shows up) > Security Configuration/Security Setup > Virtualization > Enabled)
3) Need Docker Toolbox Installer.exe for Windows (.exe file here: https://github.com/docker/toolbox/releases)
    3a) Need everything checked for installation except virtual box if already installed. 

**Procedure once everything is completed above:**
1) Run Docker Toolbox.exe
2) Run Docker Quickstart Terminal (installed by .exe file in 1)
3) If there's an error, open Powershell and run this line: docker-machine create default --virtualbox-no-vtx-check
4) It should start installing. A whale should show up if there is no error in 2. If you use Powershell, exit it and run Docker Toolbox Terminal. 
Test for success:
5) Test "docker pull hello.world"
6) Test "docker run hello.world"
7) Pull SQL with this line: docker pull mysql
8) Test "docker-compose" 
If 5,6, and 8 print out without errors, you are set!