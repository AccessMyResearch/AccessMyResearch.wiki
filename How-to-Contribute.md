# Introduction
As the AccessMyResearch project grows in size and scope, so does its codebase. To keep this codebase readable and maintainable, there are a few important considerations to make when contributing to the project. First, it is very important to familiarize yourself with the [layout of the project](https://github.com/AccessMyResearch/AccessMyResearch/wiki/About-Project-Files#file-structure). It is also important to keep some of the following notes in mind.
# Contributing Effectively
* Refer to this wiki for everything you need to know about [using Git properly](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Using-Git). 
* Follow common coding conventions when writing Vue.js and JavaScript files. You can find the official [Vue.js style guide here](https://vuejs.org/v2/style-guide).
* Put any new files you create in logical places to keep the project tidy. Refer to this page for [the project file layout](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Project-Files).
* Avoid creating new colors, fonts, or sizes. Check what theme colors you can use and other project styling globals at `src/assets/custom/_variables.scss`
* Looking to implement a new component? First, check the `src/components/` folder. It is always best to use the components that have already been properly implemented.
   > Still need a new component? Check out [BootstrapVue Components](https://bootstrap-vue.org/docs/components) or [Element Components](https://element.eleme.io/#/en-US/component/layout).
* Avoid adding redundant dependencies. See [what each dependency does](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Core-Technologies-&-Dependencies#web-app-dependencies) before you add a new one.
* If you encounter an issue, [check to see if there is a solution](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues#solutions-to-common-issues)

   > Be sure to [document the solution to your problem](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues#solutions-to-common-issues) if you think others might encounter it too.
# Important Notes
1. Comments indicating what needs to be done should begin with `TODO:`, so these comments can be easily searched for instead of getting buried and forgotten about.
   * In JavaScript: `//TODO: Replace dummy data with entries from database`
   * In HTML/Vue.js: `<!--TODO: Replace dummy data -->`
1. In Vue.js, don't specify the location of the src folder when importing, instead use the `@` symbol. It dynamically points to the src folder of the Vue.js project.

   > Example: `@/components/Settings/ManageIgnoredUsersTab.vue`
1. When building the app, you may get a warning that says: `Building for production...WARNING: 'text-emphasis-variant()' has been deprecated as of v4.4.0. It will be removed entirely in v5.` This is okay, we will not be upgrading Bootstrap v5 any time soon. It is not even released yet.
# What's Next?
1. **[Project Files](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Project-Files)**
1. **[Core Technologies & Dependencies](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Core-Technologies-&-Dependencies)**
1. **[Containerized Virtualization with Docker](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Containerized-virtualization-with-Docker)**
1. **[Server Hosting by AWS](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Server-Hosting-by-AWS)**
1. **[Elasticsearch](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Elasticsearch)**
1. **[Testing with Jest](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest)**
1. **[Solving Common Issues](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues)**