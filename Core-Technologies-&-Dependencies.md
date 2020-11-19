# Introduction
This page describes the most important underlying technologies used by the AccessMyResearch project. To get started, first [download Node.js](https://nodejs.org/en/download) version 14.5.1. Then, after forking this project, running "npm install" will automatically install all of the web app dependencies below and each of their dependencies.

Below is a listing of all developer-facing dependencies (excluding dependencies for the dependencies, such as fsevents or chokidar). Each dependency is accompanied by its recommended version number (one tested and known to work as intended) and a quick description of its purpose and use in the project. If an update to one of these dependencies causes any issues in the future, it might be a good idea to revert to the versions listed below.
# Global Dependencies
* __[Node.js](https://nodejs.org/en/download) (14.5.1)__
  * NodeJS is the underlying platform upon which our JavaScript code is executed by the V8 engine.
  * NodeJS 14 or greater is required by our current implementation of Jest, but NodeJS 15 breaks some dependencies. Thus, it is recommended that you download NodeJS 14.5.1 from the link above.
* __[@vue/cli](https://cli.vuejs.org/guide) (4.5.8)__
  * The fundamental framework powering the majority of the AccessMyResearch project
  * Required to use Vue.js from the command-line
> Download Vue.js CLI Globally using `npm install @vue/cli -g`
# Web App Dependencies
> Download all dependencies below using `npm install`
### Core
* __[Vue](https://vuejs.org/v2/guide) (2.6.12)__
  * This is the framework used by the AccessMyResearch project. It is used to declaratively render data to the DOM.
> Eventually, the project should transition to [Vue 3](https://v3.vuejs.org)
* __[Vue-Router](https://github.com/NodeRedis/node-redis) (3.4.9)__
  * This is the official router for Vue.js. Allows the use of router-link to=\**page to go to*\* with page transitions and other features.
* __[Vuex](https://vuex.vuejs.org/) (3.5.1)__
  * Vuex acts as a centralized store for all the components in the application, ensuring that the states of each can only be changed in particular ways.
* __[Axios](https://github.com/axios/axios) (0.20.0)__
  * Allows the application to make HTTP requests to fetch or save data.
  * It is used to query information like the title and author(s) of an article from crossref.org
* __[ElasticSearch](https://github.com/elastic/elasticsearch-js-legacy) (16.7.1)__
  * ElasticSearch is used to process search results
> This client will be **deprecated** soon and should eventually be replaced by [@elastic/elasticsearch](https://github.com/elastic/elasticsearch-js)
### Back-End
* __[AWS-SDK](https://aws.amazon.com/sdk-for-node-js) (2.793.0)__
  * This is the core dependency required for AWS integration.
* __[AWS-Amplify](https://aws.amazon.com/amplify) (0.0.11)__
  * AWS Amplify is integral to the implementation of users, logging in, logging out, & user data.
* __[AWS-Amplify-Vue](https://docs.amplify.aws/ui-legacy/q/framework/vue) (2.1.3)__
  * A UI toolkit that encapsulates the AWS-Amplify workflows into Vue.js components
> This dependency has been **deprecated** and it should eventually be replaced by [@aws-amplify/ui-vue](https://docs.amplify.aws/ui/q/framework/vue).
* __[Amazon-Cognito-Auth-JS](https://github.com/amazon-archives/amazon-cognito-auth-js) (1.3.3)__
  * Handles user sign-ins and sign-outs on the web app
* __[Amazon-Cognito-Identity-JS](https://github.com/aws-amplify/amplify-js/tree/master/packages/amazon-cognito-identity-js) (4.5.4)__
  * Handles signing up, authenticating, viewing, deleting, and updating accounts
* __[Firebase](https://firebase.google.com/docs/firestore) (7.24.0)__
  * Firestore from Google Firebase is a database solution currently used as the backend for the messaging system.
### Front-End
* __[Bootstrap-Vue](https://bootstrap-vue.org/docs) (2.19.0)__
  * The majority of the components in the project are built using stock Bootstrap [components from BootstrapVue](https://bootstrap-vue.org/docs/components).
  * Additionally, used for some specialized BootstrapVue directives, such as [v-b toggle](https://bootstrap-vue.org/docs/directives/toggle) & [v-b modal](https://bootstrap-vue.org/docs/components/modal#using-v-b-modal-directive)
* __[Bootstrap](https://getbootstrap.com/docs/4.5) (4.5.3)__
  * Just used as a dependency for BootstrapVue, make sure to use [BootstrapVue components](https://bootstrap-vue.org/docs/components) instead.
* __[Element-UI](https://element.eleme.io/#/en-US/component) (2.14.1)__
  * A themed framework with a variety of components, such as [el-table](https://element.eleme.io/#/en-US/component/table), [el-loading-spinner](https://element.eleme.io/#/en-US/component/loading), and more
* __[Vue2-transitions](https://github.com/BinarCode/vue2-transitions) (0.2.3)__
  * Provides a [variety of animated transitions](https://binarcode.github.io/vue2-transitions), such as the ZoomCenterTransition when clicking register on the login page.
* __[Perfect-Scrollbar](https://github.com/mdbootstrap/perfect-scrollbar) (1.5.0)__
  * If the web app is being run on Windows, Perfect-scrollbar will be used on the sidenav.
* __[Vue-Slider-Component](https://nightcatsama.github.io/vue-slider-component) (3.2.10)__
  * A useful slider component used for year selection in the search bar drop down.
* __[Vue-spinner](https://www.npmjs.com/package/vue-spinner) (1.0.4)__
  * Used for loading animations, like on the AddRemoveUsers page when you scroll to the bottom
  * It does not fully support Vue.js 2, but it works for our purposes.
### Minor Dependencies
* __[Vue-Multiselect](https://vue-multiselect.js.org/#sub-getting-started) (2.1.6)__
  * This dependency allows lists of components to be multiselected (such as when choosing the type of publication a user is uploading).
* __[Vee-Validate](https://logaretm.github.io/vee-validate/guide/basics.html) (3.4.5)__
  * Allows validated rules to be added to fields, such as requiring that an input is a positive number
* __[Es6-Promise](https://github.com/stefanpenner/es6-promise) (4.2.8)__
  * This dependency allows pollyfilling to function. Pollyfilling allows older browsers (namely Internet Explorer) to use the website and allow newer JavaScript features to be used without actual browser support.
### Developer Dependencies
* __[@Vue/CLI-Service](https://cli.vuejs.org/guide/cli-service.html) (3.12.1)__
  * Building, serving, or linting the project will not work without this dependency.
* __[@Vue/CLI-Plugin-Babel](https://cli.vuejs.org/core-plugins/babel.html) (3.12.1)__
  * Babel integration for the Vue command-line interface
* __[Babel-Plugin-Component](https://github.com/ElementUI/babel-plugin-component) (1.1.1)__
  * Allows Babel to convert [Element UI](https://element.eleme.io/) imports
* __[Eslint](https://eslint.org/docs/user-guide/getting-started) (7.13.0)__
  * Allows JavaScript to be linted
* __[Eslint-Plugin-Vue](https://eslint.vuejs.org/user-guide) (7.1.0)__
  * Provides predefined configurations, such as the one the project uses: *plugin:vue/vue3-essential*
* __[@Vue/CLI-Plugin-Eslint](https://eslint.vuejs.org/user-guide) (3.12.1)__
  * Allows linting within the project via Vue.js command-line interface
* __[Sass-Loader](https://webpack.js.org/loaders/sass-loader) (7.3.1)__
  * Allows SASS or SCSS to be loaded in addition to ordinary CSS files.
* __[Node-Sass](https://github.com/sass/node-sass) (4.14.1)__
  * Allows SASS or SCSS to be loaded in addition to ordinary CSS files.
> This dependency has been **deprecated** and it should eventually be replaced by [Dart Sass](https://sass-lang.com/dart-sass).
* __[@Vue/Eslint-Config-Prettier](https://eslint.vuejs.org/user-guide/#faq) (4.0.1)__
  * Adds integration with the prettier linting plugin
### Developer Testing Dependencies
* __[Jest](https://jestjs.io/docs/en/getting-started.html) (26.6.3)__
  * A testing framework from facebook, designed to allow simple unit testing through "expects" statements
  * See some [examples of Jest used in the web app](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest#example).
* __[@Vue/Test-Utils](https://vue-test-utils.vuejs.org/) (1.1.1)__
  * Provides utilities for testing Vue.js components, such as mounting, shallowMounting, a wrapper, and more
  * [Learn more about testing](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Unit-Testing-with-Jest) Vue.js components and JavaScript in the web app.
* __[Vue-Jest](https://github.com/vuejs/vue-jest) (3.0.7)__
  * Transforms Vue.js code to be interpreted by Jest
* __[@Babel/Core](https://babeljs.io/docs/en/babel-core) (7.12.3)__
  * Transforms Vue.js JavaScript code to be interpreted by Jest
* __[Babel-Core](https://github.com/babel/babel-bridge) (7.0.0-bridge.0)__
  * This bridge package for Babel allows Babel 6 to be used if needed instead of Babel 7.
* __[Babel-Jest](https://github.com/facebook/jest/tree/master/packages/babel-jest) (26.6.3)__
  * Allows automatic compilation of JavaScript code when Jest testing begins
* __[Jest-Serializer-Vue](https://github.com/eddyerburgh/jest-serializer-vue) (2.0.2)__
  * Allows snapshots to be serialized by Jest into the test/__snapshots__ folder
  * This is not yet used in the current implementation of the testing suite, but will hopefully be used soon.
* __[Regenerator-Runtime](https://github.com/facebook/regenerator/tree/master/packages/regenerator-runtime) (0.13.7)__
  * Probably not needed, but Jest documentation insists that it is needed for Jest, despite Babel sort of doing what it is meant to do.
### Unused Dependencies
* __[Vue-Infinite-Scroll](https://github.com/ElemeFE/vue-infinite-scroll) (2.0.2)__
  * Currently there are no pages utilizing this dependency to scroll infinitely, although it is likely that the home page will use this in the future.
* __[Vue-ChartJS](https://vue-chartjs.org/guide) (3.5.1)__
  * This dependency is used by the bar chart and line chart components, but these are currently unused in the project.  Perhaps, if the website ever needs to display a bar or line chart this dependency will come in handy.
* __[Chart.js](https://www.chartjs.org/docs/latest) (2.9.4)__
  * This dependency is used by the chart component, although this component is currently unused in the project. Perhaps, if the website ever needs to display a chart this dependency will come in handy.
* __[NoUISlider](https://refreshless.com/nouislider) (12.1.0)__
  * This dependency is used by the BaseSlider component, although this component is currently unused in the project in favor of the Vue Slider from Vue-slider-component.
# Server Dependencies
> Download all dependencies below using `npm install` from the server directory
* __[Redis](https://www.npmjs.com/package/redis) (3.0.2)__
  * Handles connected clients and may be used to implement caching in the future.
* __[Express](https://expressjs.com/en/4x/api.html) (4.17.1)__
  * Express is used for routing on the server instead of Vue-router like in the web app.
* __[Body-Parser](https://github.com/expressjs/body-parser) (1.19.0)__
  * Body Parser is used for parsing JSON files on the server.
# What's Next?
1. **[Containerized Virtualization with Docker](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Containerized-virtualization-with-Docker)**
1. **[Server Hosting by AWS](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Server-Hosting-by-AWS)**
1. **[Elasticsearch](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Elasticsearch)**
1. **[Testing with Jest](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest)**
1. **[Solving Common Issues](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues)**