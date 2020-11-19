# Setting up a Development Environment
[VS Code](https://code.visualstudio.com/) is definitely the best IDE to use when developing a Vue.js/JavaScript application. I highly recommend installing it as a first step. Once you've done that, there are a variety of extensions for VS Code you can explore. For this project, I highly recommend downloading the following extensions:
* [npm by egamma](https://marketplace.visualstudio.com/items?itemName=eg2.vscode-npm-script) - For integration with **Node.js**
* [Vetur by Pine Wu](https://marketplace.visualstudio.com/items?itemName=octref.vetur) - For integration with **Vue.js**
* [Prettier - Code formatter by Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) - For code formatting **(optional)**
> Just set up VS Code now? [Learn how to use Git with VS Code here](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Using-Git#using-git-in-vs-code)
# Getting Started in the CLI 
1. Clone the code from the github repo: `https://github.com/AccessMyResearch/AccessMyResearch.git`

   > Find out [how to clone the repo here](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Using-Git).
1. From the AccessMyResearch (root) directory, run `npm install`
1. Run `npm install @vue/cli -g` to install the Vue CLI
1. Finally, run `npm run dev` to build and test the code
> Once The dependencies are installed, you just need to run `npm run dev` when you want to build and test the code
# Useful Commands
1. `npm install` - Installs all dependencies
1. `npm ci` - Removes all dependencies and installs them all cleanly
1. `npm run build` - Builds the code
1. `npm run dev` - Automatically builds all changes & runs the code locally/on network
1. `npm test` - Runs the code test suites (with Jest)
1. `npm run serve` - Serves the code (not going to be useful for a while)
1. `npm run lint` - Starts the Vue linter
# Getting Started with Docker
1. You'll need [to install docker](https://docs.docker.com/get-docker/) ([Windows](https://docs.docker.com/docker-for-windows/install), [macOS](https://docs.docker.com/docker-for-mac/install), [Linux](https://docs.docker.com/engine/install))
1. Run `docker-compose up -d --build` from the base directory containing the dockerfile file

   > Now, you should be able to access the web app at `127.0.0.1:8080`.

   > Check `docker ps` to see it running! 
# What's Next?
1. **[How to Contribute](https://github.com/AccessMyResearch/AccessMyResearch/wiki/How-to-Contribute)**
1. **[Project Files](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Project-Files)**
1. **[Core Technologies & Dependencies](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Core-Technologies-&-Dependencies)**
1. **[Containerized Virtualization with Docker](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Containerized-virtualization-with-Docker)**
1. **[Server Hosting by AWS](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Server-Hosting-by-AWS)**
1. **[Elasticsearch](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Elasticsearch)**
1. **[Testing with Jest](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest)**
1. **[Solving Common Issues](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues)**