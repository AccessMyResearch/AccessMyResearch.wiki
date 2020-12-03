# Introduction
The user Search History page lists the keywords, along with the date (Day Name/Month/Day Value/Year) and the Number of Results found in AMR during that time. It also has a drop down menu button that allows users to set if they want the keyword to be searched again daily, weekly, or monthly (The dropdown menu for repeated search does not do anything at the moment 12/2/2020). 

# Script
## data()
There are two datas. `searchHistory:[]`, which stores all keyword searches and `reminders:{}`
`searchHistory:[] ` each element in this data have two indexes. The key (item[0]) and the value (item[1]). The item[1] has **query**, **time**, and **total**. **query** is the keyword searched, **time** is the date the keyword was searched, and **total** is the total results in AMR when the keyword was searched. 

`  data() {
    return {
      searchHistory: [],
      reminders: {},
    };`

## mounted()
In mounted(), the getSearchHistory() function/method is called to load searchHistory:[] in data(). The reminders is loading settings from localStorage.reminders. 

`      mounted() {
    this.getSearchHistory();
    this.reminders = JSON.parse(localStorage.reminders);
  }`

## methods
`reSearch(evt)` will allow users to search for the keywords they clicked in the log. All filters settings are null. 
`getSearchHistory()` will load the searchHistory: [] data. It will list the searchHistory from most recent search to oldest search. 

`createNotification()` is to load the data of the reminders. 

* reSearch(evt) method: 
`    reSearch(evt) {
      this.$router
        .push({
          path: "results",
          query: { text: evt, filter: null, 
          yearRange: localStorage.yearRange, 
          types: null, 
          areas: null,
          databases: null },
        })
        .catch(() => {});
    }, `
* async getSearchHistory() method: 
`async getSearchHistory() {
      let history = await axios.get("http://localhost:3000/search");
      this.searchHistory = Object.entries(history.data).slice().reverse();
}`

* createNotification(id, choice) method: 
`    createNotification(id, choice) {
      this.reminders[id] = choice;
      localStorage.reminders = JSON.stringify(this.reminders);
    }`

# Template
* <div class="col-lg mx-auto form p-4"  v-for="item in searchHistory" :key="item[0]">
This creates a div class for every keyword searched in searchHistory (see #Script > data()). 
 
* base-dropdown 
This is the dropdown menu for the daily, weekly, and monthly for each keyword search. 

* <hr role="separator"...> 
This just creates a horizontal line to separate each keyword search. 