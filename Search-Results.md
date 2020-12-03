# Methods
| Method | Description |
| --- | --- |
| postSearchHistory() | Uses the start time as the key for searchQuery and stores the values: time, total and query. This is then sent into localhost:3000. |
| performSearch() | Searches through elasticsearch and measures the search time. This includes a blacklist and is applicable to the year and type filters. |
| queryBuilder() | Receives the different fields from the user and returns an array. |
| arrayToString() | Joins the array to a string with a comma. |
| shortenDescription() | Shortens the description up to 250 characters. |