# Introduction  
[Google Analytics ](http://www.google.com/analytics/) is a service provided by google that keep track of website traffic and historical data. It is what we are currently used with the [Vue analytics](https://github.com/MatteoGabriele/vue-analytics) plugin for our website analytics. 

# Getting Started
1. install Vue analytics with 
``` 
npm install vue-analytics 
```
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

More information: [Vue analytics](https://github.com/MatteoGabriele/vue-analytics) 

# Custom Event Tracking

To add custom events add this line to where you want the event to occur.

```this.$ga.event('category', 'action', 'label', value)```

* **category** is a required text input typically the object that was interacted with (e.g. 'Video')

* **action** is a required text input typically the type of interaction (e.g. 'play')

* **label** is a optional text input useful for categorizing events (e.g. 'Fall Campaign')

* **value** is a optional integer input use for keeping track of numeric value associated with the event (e.g. 42)


More information: [Vue analytics events](https://github.com/MatteoGabriele/vue-analytics/blob/master/docs/event-tracking.md) , [Google Analytics Events](https://developers.google.com/analytics/devguides/collection/analyticsjs/events)

