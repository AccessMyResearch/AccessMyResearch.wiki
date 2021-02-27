# Introduction
This will describe the three Python scrapers that were created to read from CORE, DOAJ, and Unpaywall. They are then used by the Indexer to run concurrently as separate threads.

# Files
There were 3 files created, one for each of the databases. They are `database_Core.py` `database_DOAJ.py` and `database_Unpaywall.py`. All three are located in the sub-directory (`python-scraper`).

# Implementation
All scrapers were designed in a similar manner. Each scraper will contain an API runner (named after the database its designed for), and a class implementation for the API to make the code more reusable.

## Steps Each Scraper Takes

1. Takes in an object of ElasticSearch and an array of strings that will serve as the keywords to be searched on the respective database.
2. Each file also contains a Requestor class. This class handles methods such as `requestURL`, `getRequestURL`, and `getNumberOfPages`.
3. Once the scraper is done accessing the database, it will sanitize the data it received using the `clean` function calls. Only useful data will be indexed into ElasticSearch.
4. Once the data is sanitized, the scrapers will connect to Elasticsearch and add each of the cleaned data into the `amr` index.

# Executing the Scraper
In order to run the scraper, execute the `indexer.py` file with the following command-line arguments: 
```python indexer.py <-m for minutes | -h for hours | -d for days> <delay in units> <search terms file path>```

The first command line argument `<-m for minutes | -h for hours | -d for days>` describes the unit of interval in which the scrapers will run. 

The second command line argument `<delay in units>` describes the amount of the interval in which the scrapers will run.

The third command line argument `<search terms file path>` describes the file path of the search terms. * 

Example run command: `python .\python-scraper\indexer.py -m 1 .\python-scraper\search.json`