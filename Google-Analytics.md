# Introduction  
[Google Analytics ](http://www.google.com/analytics/) is a service provided by google that keep track of website traffic and historical data. It is what we are currently used with the [Vue analytics](https://github.com/MatteoGabriele/vue-analytics) plugin for our website analytics. 

# Getting Started
1. install Vue analytics with 
> npm install vue-analytics
2. put this block of code in your main.js
```
import Vue from 'vue'
import VueAnalytics from 'vue-analytics'

Vue.use(VueAnalytics, {
  id: 'UA-XXX-X'
})
```
You should be able to find the id on the google analytics page. 

After that google analytics should start tracking the website data. 

