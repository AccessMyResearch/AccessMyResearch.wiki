# Introduction
Docker is used to quickly and easily create isolated environments with all of the required Node.js dependencies. It ensures that all developers have a compatible and dependency-synchronized environment, and more importantly that the server can quickly spawn proper environments to execute the JavaScript code.
# Getting Started with Docker
1. You'll need [to install docker](https://docs.docker.com/get-docker/) ([Windows](https://docs.docker.com/docker-for-windows/install), [macOS](https://docs.docker.com/docker-for-mac/install), [Linux](https://docs.docker.com/engine/install))
1. Run `docker-compose up -d --build` from the base directory containing the dockerfile file

   > Now, you should be able to access the web app at `127.0.0.1:8080`.

   > Check `docker ps` to see it running! 
# What's Next?
1. **[Server Hosting by AWS](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Server-Hosting-by-AWS)**
1. **[Elasticsearch](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Elasticsearch)**
1. **[Testing with Jest](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest)**
1. **[Solving Common Issues](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues)**