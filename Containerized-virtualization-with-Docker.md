# Introduction
Docker is used to quickly and easily create isolated environments with all of the required Node.js dependencies. It ensures that all developers have a compatible and dependency-synchronized environment, and more importantly that the server can quickly spawn proper environments to execute the JavaScript code.
# Getting Started with Docker
1. You'll need [to install docker](https://docs.docker.com/get-docker/)
1. Run ``docker build .`` from the base directory containing the docker file

   > If the build is successful, you will see an image name as the final console output
1. Run ``docker run -it -d -p 8080:8080 --rm --name AMR <the first 3 characters of the image name>``
1. Check ``docker ps`` and see it running! You should be able to access at 127.0.0.1:8080
# What's Next?
1. **[Server Hosting by AWS](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Server-Hosting-by-AWS)**
1. **[Testing with Jest](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest)**
1. **[Solving Common Issues](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues)**