# Introduction
Just like most websites these days, our codebase is developed using a combination of three main different types of files: markup, code, and styling. In a more "vanilla" website, this would look like HTML, JavaScript, & CSS. However, in our web app, this looks more like Vue, JavaScript, & SCSS.
This is because our web application actually uses the Vue.js framework rather than just plain HTML, and with that comes different layouts for the JavaScript files as well (split into methods, data, functions, etc.). Finally, through the use of a Sass-Loader, .SCSS files can be used instead of .CSS for their ability to use variables, nested rules, mixins, and more.
# Where to Store Things
* Main Code
  * **Layouts** - `src/views/Layout/`
  * **Web Pages** - `src/views/`
  * **Vue.js Components** - `src/components/`
  * **Reusable JavaScript Code** - `src/util/`
  * **Stylesheets** - `src/assets/scss/`
  * **Routes** - `src/routes/routes.js`
* Static Content
  * **Site Icon** - `public/favicon.png`
  * **Static HTML** - `public/`
  * **Site Images** - `public/img/`
* Server Code
  * **Server Code** - `server/app.js`
  * **Docker Server Configuration** - `dockerfile-server`
  * **Node.js Configuration** - `package.json`
* Python Code
  * **DOAJ Scraper** - `database_DOAJ.py`
  * **CORE Scraper** - `database_CORE.py`
  * **Unpaywall Scraper** - `database_Unpaywall.py`
  * **Indexer** - `indexer.py`
* Testing Framework
  * **Tests** - `test/`
  * **Mocks** - `test/__mocks__/`
  * **Snapshots** - `__snapshots__/`
* Project-Wide Configurations
  * **AWS Workflow** - `.github/workflows/aws-workflow.yml`
  * **AWS Amplify Config** - `amplify/.config/project-config.json`
  * **Amplify CLI Config** - `amplify/cli.json`
  * **Git Attributes** - `.gitattributes`
  * **Git Files to Ignore** - `.gitignore`
  * **Docker Files to Ignore** - `.dockerignore`
  * **Docker Configuration** - `dockerfile`
  * **Linter Configuration** - `.eslintrc.js`
  * **GraphQL Configuration** - `.graphqlconfig.yml`
  * **Babel Configuration** - `babel.config.js`
  * **ElasticSearch Configuration** - `config/elastic.js`
  * **Logstash Configuration** - `config/logstash.conf`
  * **Redis Configuration** - `config/redis.conf`
  * **Vue Configuration** - `vue.config.js`
  * **Node.js Configuration** - `package.json`
# File Structure
Below you will find the file structure of the project. Take note of how Vue.js components and pages are organized.
> <details><summary><b>Show Project File Structure</b></summary>
>
> ```
> |-- AccessMyResearch
> |-- .dockerignore
>     |-- .editorconfig
>     |-- .eslintrc.js
>     |-- .gitattributes
>     |-- .gitignore
>     |-- .graphqlconfig.yml
>     |-- babel.config.js
>     |-- docker-compose.yml
>     |-- dockerfile
>     |-- database_Unpaywall.py
>     |-- database_CORE.py
>     |-- database_DOAJ.py
>     |-- indexer.py
>     |-- package.json
>     |-- README.md
>     |-- vue.config
>     |-- config
>     |   |-- elastic.js
>     |   |-- logstash.conf
>     |   |-- redis.conf
>     |-- public
>     |   |-- favicon.png
>     |   |-- index.html
>     |   |-- img
>     |   |   |-- brand
>     |   |   |   |-- orange.png
>     |   |   |   |-- white.png
>     |   |   |-- SSO
>     |   |   |   |-- google.svg
>     |   |   |   |-- linkedin.svg
>     |   |   |-- theme
>     |   |   |   |-- **Placeholder images**
>     |-- server
>     |   |-- app.js
>     |   |-- dockerfile-server
>     |   |-- package.json
>     |-- src
>         |-- App.vue
>         |-- aws-exports.js
>         |-- config.js
>         |-- main.js
>         |-- polyfills.js
>         |-- store.js
>         |-- assets
>         |   |-- scss
>         |   |   |-- argon.scss
>         |   |   |-- core
>         |   |   |   |-- **Scss assets**
>         |   |   |-- custom
>         |   |   |   |-- **Scss assets**
>         |-- components
>         |   |-- Badge.vue
>         |   |-- BaseAlert.vue
>         |   |-- BaseButton.vue
>         |   |-- BaseDropdown.vue
>         |   |-- BaseHeader.vue
>         |   |-- BasePagination.vue
>         |   |-- BaseProgress.vue
>         |   |-- BaseSlider.vue
>         |   |-- BaseTable.vue
>         |   |-- ButtonCheckbox.vue
>         |   |-- ButtonRadioGroup.vue
>         |   |-- CloseButton.vue
>         |   |-- index.js
>         |   |-- LoadingPanel.vue
>         |   |-- Modal.vue
>         |   |-- NavbarToggleButton.vue
>         |   |-- Breadcrumb
>         |   |   |-- Breadcrumb.vue
>         |   |   |-- BreadcrumbItem.vue
>         |   |   |-- RouteBreadcrumb.vue
>         |   |-- Cards
>         |   |   |-- Card.vue
>         |   |   |-- StatsCard.vue
>         |   |-- Charts
>         |   |   |-- BarChart.js
>         |   |   |-- config.js
>         |   |   |-- globalOptionsMixin.js
>         |   |   |-- LineChart.js
>         |   |   |-- optionHelpers.js
>         |   |   |-- roundedCornersExtension.js
>         |   |-- Collapse
>         |   |   |-- Collapse.vue
>         |   |   |-- CollapseItem.vue
>         |   |-- Inputs
>         |   |   |-- BaseCheckbox.vue
>         |   |   |-- BaseInput.vue
>         |   |   |-- BaseRadio.vue
>         |   |-- Interests
>         |   |   |-- InterestCategory.vue
>         |   |   |-- InterestTopics.vue
>         |   |-- Navbar
>         |   |   |-- BaseNav.vue
>         |   |   |-- NavbarToggleButton.vue
>         |   |-- NotificationPlugin
>         |   |   |-- index.js
>         |   |   |-- Notification.vue
>         |   |   |-- Notifications.vue
>         |   |-- Settings
>         |   |   |-- ManageIgnoredUsersTab.vue
>         |   |-- SidebarPlugin
>         |   |   |-- index.js
>         |   |   |-- SideBar.vue
>         |   |   |-- SidebarItem.vue
>         |   |-- Tabs
>         |   |   |-- Tab.vue
>         |   |   |-- Tabs.vue
>         |-- directives
>         |   |-- click-outside.js
>         |-- graphql
>         |   |-- mutations.js
>         |   |-- queries.js
>         |   |-- schema.json
>         |   |-- subscriptions.js
>         |-- plugins
>         |   |-- dashboard-plugin.js
>         |   |-- globalComponents.js
>         |   |-- globalDirectives.js
>         |-- routes
>         |   |-- router.js
>         |   |-- routes.js
>         |-- util
>         |   |-- throttle.js
>         |   |-- upload.js
>         |-- views
>             |-- About.vue
>             |-- Activity.vue
>             |-- Ask.vue
>             |-- Collections.vue
>             |-- Contact.vue
>             |-- Donate.vue
>             |-- Help.vue
>             |-- Home.vue
>             |-- Messages.vue
>             |-- NotFoundPage.vue
>             |-- Notifications.vue
>             |-- Projects.vue
>             |-- Requests.vue
>             |-- SearchHistory.vue
>             |-- SearchResults.vue
>             |-- Settings.vue
>             |-- Updates.vue
>             |-- Upload.vue
>             |-- Dashboard
>             |   |-- PageVisitsTable.vue
>             |   |-- SocialTrafficTable.vue
>             |-- Layout
>             |   |-- Content.vue
>             |   |-- ContentFooter.vue
>             |   |-- DashboardLayout.vue
>             |   |-- DashboardNavbar.vue
>             |   |-- PopupCard.vue
>             |-- Pages
>             |   |-- AddRemoveUsers.vue
>             |   |-- AuthLayout.vue
>             |   |-- CodeVerification.vue
>             |   |-- ForgotPassword.vue
>             |   |-- Interests.vue
>             |   |-- Login.vue
>             |   |-- Register.vue
>             |   |-- SuggestedPeople.vue
>             |   |-- UserProfile.vue
>             |   |-- UserProfile
>             |   |   |-- EditProfileForm.vue
>             |   |   |-- UserActionsDropdown.vue
>             |   |   |-- UserCard.vue
>             |-- SettingsTabs
>             |   |-- Account.vue
>             |   |-- Display.vue
>             |   |-- Localization.vue
>             |   |-- Payment.vue
>             |   |-- Privacy.vue
>             |   |-- Security.vue
>             |-- Tables
>                 |-- articles.js
>                 |-- collections.js
>                 |-- LightTable.vue
>                 |-- projects.js
>                 |-- users.js
> ```
> </details>

Don't be discouraged to add files just because the file structure is posted here. This is not meant to be perfectly up to date anyway. It is just intended to give a good idea of the general structure of the project.
# Original Project Template
> If a component or core feature of the template is not working as intended, it may have been broken by accident. [View or download the original template code on GitHub](https://github.com/creativetimofficial/bootstrap-vue-argon-dashboard) to see how things are supposed to work.

When this project first began, it was built on an existing Bootstrap+Vue.js template called [BootstrapVue Argon Dashboard](https://www.creative-tim.com/product/bootstrap-vue-argon-dashboard) by [Creative Tim](https://www.creative-tim.com). This was very convenient, because it's a very well organized codebase with a handful of useful components and utilities that we would need as development went on. Notably, it offers **pollyfilling** (allows the website to be run on many older, unsupported browsers, like Internet Explorer), **Animated Transitions**, and hundreds of lines of **boilerplate code**, saving the team dozens of hours of development.

> <details><summary><b>Show Additional Template Information</b></summary>
> <br>
>
> BootstrapVue Argon Dashboard is built with over 100 individual components, giving you the freedom of choosing and combining. All components can take > variations in color, that you can easily modify using SASS files.
> You will save a lot of time going from prototyping to full-functional code, because all elements are implemented. This Dashboard is coming with pre-> built examples, so the development process is seamless, switching from our pages to the real website is very easy to be done.
> Every element has multiple states for colors, styles, hover, focus, that you can easily access and use.
> - Copyright 2020 Creative Tim (https://www.creative-tim.com/?ref=bvad-github-readme)
> - Licensed under MIT (https://github.com/creativetimofficial/vue-argon-dashboard/blob/master/LICENSE.md)

</details>

# What's Next?
1. **[Core Technologies & Dependencies](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Core-Technologies-&-Dependencies)**
1. **[Containerized Virtualization with Docker](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Containerized-virtualization-with-Docker)**
1. **[Server Hosting by AWS](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Server-Hosting-by-AWS)**
1. **[Elasticsearch](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Elasticsearch)**
1. **[Testing with Jest](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest)**
1. **[Solving Common Issues](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues)**