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