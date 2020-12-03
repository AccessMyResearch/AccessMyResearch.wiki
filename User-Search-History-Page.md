# Introduction
The user Search History page lists the keywords, along with the date (Day Name/Month/Day Value/Year) and the Number of Results found in AMR during that time. It also has a drop down menu button that allows users to set if they want the keyword to be searched again daily, weekly, or monthly (The dropdown menu for repeated search does not do anything at the moment 12/2/2020). 

# Script
## data()
`  data() {
    return {
      searchHistory: [],
      reminders: {},
    };`
## mounted()
`      mounted() {
    this.getSearchHistory();
    this.reminders = JSON.parse(localStorage.reminders);
  }`

## methods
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


