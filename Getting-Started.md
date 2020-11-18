# Setting up a Development Environment
[VS Code](https://code.visualstudio.com/) is definitely the best IDE to use when developing a Vue.js/JavaScript application. I highly recommend installing it as a first step. Once you've done that, there are a variety of extensions for VS Code you can explore. For this project, I highly recommend downloading the following extensions:
* [npm by egamma](https://marketplace.visualstudio.com/items?itemName=eg2.vscode-npm-script) - For integration with **Node.js**
* [Vetur by Pine Wu](https://marketplace.visualstudio.com/items?itemName=octref.vetur) - For integration with **Vue.js**
* [Prettier - Code formatter by Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) - For code formatting **(optional)**
> Just set up VS Code now? [Learn how to use Git with VS Code here](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Using-Git#using-git-in-vs-code)
# Getting Started in the CLI 
1. Clone the code from the github repo (https://github.com/AccessMyResearch/AccessMyResearch.git) Find out [how to clone the repo here](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Using-Git).
1. From the AccessMyResearch (root) directory, run "`npm install`"
1. Run "`npm install @vue/cli -g`" to install the Vue CLI
1. Next, run "`npm run dev`" to build and test the code
# Useful Commands
1. `npm install` - Installs all dependencies
1. `npm ci` - Removes all dependencies and installs them all cleanly
1. `npm run build` - Builds the code
1. `npm run dev` - Automatically builds all changes & runs the code locally/on network
1. `npm test` - Runs the code test suites (with Jest)
1. `npm run serve` - Serves the code (not going to be useful for a while)
1. `npm run lint` - Starts the Vue linter
# Getting Started with Docker
1. You'll need [to install docker](https://docs.docker.com/get-docker/)
2. Run ``docker build .`` from the base directory containing the docker file

   > If the build is successful, you will see an image name as the final console output
3. Run ``docker run -it -d -p 8080:8080 --rm --name AMR <the first 3 characters of the image name>``
4. Check ``docker ps`` and see it running! You should be able to access at 127.0.0.1:8080
# What's Next?
1. **[How to Contribute](https://github.com/AccessMyResearch/AccessMyResearch/wiki/How-to-Contribute)**
1. **[About Project Files](https://github.com/AccessMyResearch/AccessMyResearch/wiki/About-Project-Files)**
1. **[Core Technologies & Dependencies](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Core-Technologies-&-Dependencies)**
1. **[Containerized Virtualization with Docker](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Containerized-virtualization-with-Docker)**
1. **[Server Hosting by AWS](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Server-Hosting-by-AWS)**
1. **[Testing with Jest](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest)**
1. **[Solving Common Issues](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues)**
# Original Template Information
BootstrapVue Argon Dashboard is built with over 100 individual components, giving you the freedom of choosing and combining. All components can take variations in color, that you can easily modify using SASS files.
You will save a lot of time going from prototyping to full-functional code, because all elements are implemented. This Dashboard is coming with pre-built examples, so the development process is seamless, switching from our pages to the real website is very easy to be done.
Every element has multiple states for colors, styles, hover, focus, that you can easily access and use.
- Copyright 2020 Creative Tim (https://www.creative-tim.com/?ref=bvad-github-readme)
- Licensed under MIT (https://github.com/creativetimofficial/vue-argon-dashboard/blob/master/LICENSE.md)