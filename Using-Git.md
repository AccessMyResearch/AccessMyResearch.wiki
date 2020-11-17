# Introduction
To start working on this project, it is important that you know how to use Git pretty well. You'll find everything you need to know on this page. First, if you are going to use VS Code, [skip to the bottom](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Using-Git#using-git-in-vs-code). Otherwise, you can just use the terminal on your computer. If you are using macOS or Linux, it will probably be called Terminal, while on Windows you should be using the PowerShell terminal.
# Using Git in the Terminal
1. Clone this repository into whatever folder you want on your computer. It'll only download one folder called "AccessMyResearch" with all of the files inside, so I recommend cloning directly in whatever folder contains your other project folders.
   * `git clone https://github.com/AccessMyResearch/AccessMyResearch.git`
2. Navigate to the local repo you just cloned
   * `cd AccessMyResearch`
3. Create your own branch from the dev branch with whatever name you want. It usually follows the convention <sprint#-sprintfocus>. For example, if it is sprint #1, and you are tasked with creating a messaging window, you might name this branch: *sprint1-message-window*.
   * `git checkout -b <branch-name> dev`
> Write whatever code you would like to commit to your branch
4. Now, after you've written some code you would like to commit to your branch, just enter this command with a message indicating what your new code is supposed to accomplish.
   * `git commit -am "<Your message>"`
5. Now, when you're ready to push a commit (or commits) to your branch on GitHub, just enter the following command.
   * `git push origin <branch-name>`
 > Now, just repeat these last two steps each time you'd like to commit more code.
# Using Git in VS Code
![VS Code Source Control](https://user-images.githubusercontent.com/142650/39063031-806d79bc-44c1-11e8-8b0a-9b005537f3a5.png)
1. Open VS Code, and navigate to the *Source Control* icon on the left-side and click it (Ctrl + Shift + G)
2. Press the `Clone Repository` button from the Source Control pane
3. Paste this repository URL into the entry box at the top: `https://github.com/AccessMyResearch/AccessMyResearch.git`
4. Click the *Source Control* icon in the very bottom left of the window. It probably says master beside it.
5. When the box at the top pops up again, click `+ Create New Branch From...`
6. Type the name of your new branch. This is usually called <sprint#-sprintfocus>. For example, if it is sprint #1 and you are tasked with creating a message window, you might name this branch: *sprint1-message-window*.
7. Finally, choose to branch off the `dev` branch
8. Push your branch to the GitHub repository by pressing the *upload* button in the bottom left next to the name of your new branch.
> Write whatever code you would like to commit to your branch
9. Navigate to the *Source Control* icon on the left-side and click it (Ctrl + Shift + G). It should show a list of all of the files you have changed.
10. Write a message in the message box at the top of the *Source Control* pane indicating what your new code is supposed to accomplish.
11. Press the plus on each file you would like to include (or none of them if you want to include them all) and then press the check at the top of the *Source Control* pane.
12. Repeat step 8 to upload your commit(s) to your branch
 > Now, just start from step 9 each time you'd like to commit more code.
# What's Next?
1. **[Getting Started](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Getting-Started)**
1. **[How to Contribute](https://github.com/AccessMyResearch/AccessMyResearch/wiki/How-to-Contribute)**
1. **[About Project Files](https://github.com/AccessMyResearch/AccessMyResearch/wiki/About-Project-Files)**
1. **[Core Technologies & Dependencies](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Core-Technologies-&-Dependencies)**
1. **[Containerized Virtualization with Docker](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Containerized-virtualization-with-Docker)**
1. **[Server Hosting by AWS](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Server-Hosting-by-AWS)**
1. **[Testing with Jest](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest)**