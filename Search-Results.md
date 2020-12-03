# Introduction
Elasticsearch is used to get the articles from each database and display each field corresponding to each article. Filters are also applied to the search to help the user when searching through multiple articles. 

# Files
The files specifically involving searching, applying filters and displaying results are `src\views\Layout\DashboardNavbar.vue` and `src\views\SearchResults.vue`.

# Methods
| Method | Description |
| --- | --- |
| postSearchHistory() | Uses the start time as the key for `searchQuery` and stores the values: `time, total` and `query`. This is then sent into `http://localhost:3000/search`. |
| performSearch() | Searches through elasticsearch and measures the search time. This includes a blacklist and is applicable to the year and type filters. |
| queryBuilder() | Receives the different fields from the user including: `title, authors, description, datePublished, url, journal, doi` and `database` and returns an array. |
| arrayToString() | Joins the array to a string with a comma. |
| shortenDescription() | Shortens the description up to 250 characters. |

# What's Next?
1. **[Elasticsearch](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Elasticsearch)**
1. **[Filters](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Filters)**