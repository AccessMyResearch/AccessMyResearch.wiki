# Introduction
To start working on this project, it is important that you know how to use Git pretty well. You'll find everything you need to know on this page. If you are going to use VS Code and already have Git installed, [skip to the bottom](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Using-Git#using-git-in-vs-code). Otherwise, you can just use Git from the terminal. If you are using macOS or Linux, it will probably be called Terminal, while on Windows you should be using the [PowerShell](https://github.com/PowerShell/PowerShell/tree/v7.0.0).
# Setting up Git
To quickly commit your code to the AccessMyResearch repository, it is much easier to use a [Git client](https://git-scm.com) than to drag each modified file into the GitHub website to upload manually.
1. To use Git from Terminal or VS Code, you need to [download and install Git](https://git-scm.com/downloads) *([Windows](https://git-scm.com/download/win), [macOS](https://git-scm.com/download/mac), [Linux](https://git-scm.com/download/linux))*
1. Next, you need to [add your username and email credentials to Git](https://kbroman.org/github_tutorial/pages/first_time.html).
> *Alternatively*, you can use [Github Desktop](https://desktop.github.com)
# Using Git in the Terminal
1. **Clone this repository** into whatever folder you want on your computer. It'll only download one folder called "AccessMyResearch" with all of the files inside, so I recommend cloning directly in whatever folder contains your other project folders.
   * `git clone https://github.com/AccessMyResearch/AccessMyResearch.git`
2. Navigate to the local repo you just cloned
   * `cd AccessMyResearch`
3. **Create a new branch** from the dev branch with whatever name you want. It usually follows the convention <sprint#-sprintfocus>. For example, if it is sprint #1, and you are tasked with creating a messaging window, you might name this branch: *sprint1-message-window*.
   * `git checkout -b <branch-name> origin/dev`
> Write whatever code you would like to commit to your branch
4. To **commit to your branch**, just enter this command with a message indicating what your new code is supposed to accomplish.
   * `git commit -am "<Your message>"`
5. Finally, when you're ready to **push your commit(s)** to your branch on GitHub, just enter the following command.
   * `git push origin <branch-name>`
 > Now, just repeat these last two steps each time you'd like to commit more code.
# Using Git in VS Code
![VS Code Source Control](https://user-images.githubusercontent.com/142650/39063031-806d79bc-44c1-11e8-8b0a-9b005537f3a5.png)
1. In VS Code, click the *Source Control* icon on the left-side activity bar or press `(Ctrl + Shift + G)`
2. Press the `Clone Repository` button from the Source Control pane
3. To **clone this repository**, paste this repository URL into the entry box at the top: `https://github.com/AccessMyResearch/AccessMyResearch.git`
4. To choose a branch, click the *Source Control* icon in the very bottom left of the window. It probably says master beside it.
5. When the box at the top pops up again, click `+ Create New Branch From...`
6. To **create a new branch**, just enter what you want it to be called. This is usually called <sprint#-sprintfocus>. For example, if it is sprint #1 and you are tasked with creating a message window, you might name this branch: *sprint1-message-window*.
7. Finally, choose to branch off the `dev` branch.
> Write whatever code you would like to commit to your branch
8. Click the *Source Control* icon on the left-side activity bar or press `(Ctrl + Shift + G)`. It should show a list of all of the files you have changed.
9. Write a message in the message box at the top of the *Source Control* pane indicating what your new code is supposed to accomplish.
10. Press the plus on each file you would like to include (or none of them if you want to include them all) and then press the check at the top of the *Source Control* pane, to **commit to your branch**.
11. Finally, **push your commit(s)** to your branch by pressing the *upload* button in the bottom left of VS Code next to the name of your branch.
 > Now, just start from step 8 each time you'd like to commit more code.
# Notes
Git will automatically log the changes you make to each file, except for the ones it is set to ignore.
This means that Git will not report changes to files in the `node_modules/` folder or files used by the development environment.
> Git will ignore changes in files specified in the [.gitignore configuration file](https://git-scm.com/docs/gitignore).
# What's Next?
1. **[Getting Started](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Getting-Started)**
1. **[How to Contribute](https://github.com/AccessMyResearch/AccessMyResearch/wiki/How-to-Contribute)**
1. **[Project Files](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Project-Files)**
1. **[Core Technologies & Dependencies](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Core-Technologies-&-Dependencies)**
1. **[Containerized Virtualization with Docker](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Containerized-virtualization-with-Docker)**
1. **[Server Hosting by AWS](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Server-Hosting-by-AWS)**
1. **[Elasticsearch](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Elasticsearch)**
1. **[Testing with Jest](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest)**
1. **[Solving Common Issues](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues)**