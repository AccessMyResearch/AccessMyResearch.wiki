# Introduction
As the AccessMyResearch project grows in size and scope, so does its codebase. To keep this codebase readable and maintainable, there are a few important considerations to make when contributing to the project. First, it is very important to familiarize yourself with the [layout of the project](https://github.com/AccessMyResearch/AccessMyResearch/wiki/About-Project-Files#file-structure). It is also important to keep some of the following notes in mind.
# Contributing Effectively
* Refer to this wiki for everything you need to know about [using Git properly](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Using-Git). It is important that conventions are followed not only with the style of code that is written but also with Git operations. Pushing to the dev branch by accident, deleting someone else's branch, or branching from an older version of the dev branch could cause a lot of issues.
* Please be aware of [what each dependency does](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Core-Technologies-&-Dependencies#web-app-dependencies) so you do not add more than one dependency to accomplish the same task.
* Please follow common coding conventions when writing Vue.js and JavaScript files. You can find the official [Vue.js style guide here](https://vuejs.org/v2/style-guide).
* If you encounter an issue, [check to see if there is a solution](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues#solutions-to-common-issues)

   > Be sure to [document your the solution to your problem](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues#solutions-to-common-issues) if you think others might encounter it too.
# Important Notes
1. Comments indicating what needs to be done should begin with *TODO*, so these comments can be easily searched for instead of getting buried and forgotten about. For example: `//TODO: Replace dummy data with entries from database`
1. A variety of color variables are available. Check what theme colors you can use at `src/assets/custom/_variables.scss`
1. When building the app, you may get a warning that says: `Building for production...WARNING: 'text-emphasis-variant()' has been deprecated as of v4.4.0. It will be removed entirely in v5.` This is okay, we will not be upgrading Bootstrap v5 any time soon. It is not even released yet.
# What's Next?
1. **[About Project Files](https://github.com/AccessMyResearch/AccessMyResearch/wiki/About-Project-Files)**
1. **[Core Technologies & Dependencies](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Core-Technologies-&-Dependencies)**
1. **[Containerized Virtualization with Docker](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Containerized-virtualization-with-Docker)**
1. **[Server Hosting by AWS](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Server-Hosting-by-AWS)**
1. **[Testing with Jest](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest)**