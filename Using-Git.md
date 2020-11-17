# Introduction
To start working on this project, it is important that you know how to use Git pretty well. You'll find everything you need to know on this page. First, if you are going to use VS Code, [skip to the bottom](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Using-Git#using-git-in-vs-code). Otherwise, you can just use the terminal on your computer. If you are using macOS or Linux, it will probably be called Terminal, while on Windows you should be using the PowerShell terminal.
# Using Git in the Terminal
1. Clone this repository into whatever folder you want on your computer. It'll only download one folder called "AccessMyResearch" with all of the files inside, so I recommend cloning directly in whatever folder contains your other project folders.
   * `git clone https://github.com/AccessMyResearch/AccessMyResearch.git`
1. Create your own branch from the dev branch with whatever name you want. It usually follows the convention <sprint#-sprintfocus>. For example, if it is sprint #1, and I am tasked with creating a messaging window, I might name this branch: *sprint1-message-window*.
   * `git checkout -b <branch-name> dev`
1. Now, after you've written some code you would like to commit to your branch, just enter this command with a message indicating what your new code is supposed to accomplish.
   * `git commit -am "<Your message>"`
1. Now, when you're ready to push a commit (or commits) to your branch on Github, just enter the following command.
   * `git push origin <branch-name>`
 * Now, just repeat these last two steps each time you'd like to commit more code.
# Using Git in VS Code
# What's Next?
1. **[Getting Started](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Getting-Started)**
1. **[How to Contribute](https://github.com/AccessMyResearch/AccessMyResearch/wiki/How-to-Contribute)**
1. **[About Project Files](https://github.com/AccessMyResearch/AccessMyResearch/wiki/About-Project-Files)**
1. **[Core Technologies & Dependencies](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Core-Technologies-&-Dependencies)**
1. **[Containerized Virtualization with Docker](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Containerized-virtualization-with-Docker)**
1. **[Server Hosting by AWS](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Server-Hosting-by-AWS)**
1. **[Testing with Jest](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest)**