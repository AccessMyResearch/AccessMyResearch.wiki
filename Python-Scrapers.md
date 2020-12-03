# Introduction
This will describe the three Python scrapers that were created to read from CORE, DOAJ, and Unpaywall. They are then used by the Indexer to run concurrently as separate processes.

# Files
There were 3 files created, one for each of the databases. They are `database_Core.py` `database_DOAJ.py` and `database_Unpaywall.py`. All three are located in the base directory (`AccessMyResearch/`).

# Implementation
All scrapers were designed in a similar manner. The codes are encompassed in a single method to make it easy to call from other sources.

## Steps Each Scraper Takes

1. Takes in a file name as `keywords` that reads and stores the search words that will be searched on the CORE database.
1. Next in the file is the Requestor class. This class handles methods such as `request_url`, `get_method_query_request_url`, and `get_up_to_x_pages_of_query`.
1. Next is the actual API handling. This involves variables such as `endpoint` or `api_key`. Next is to actually call the API Requestor class and get x pages or query.
1. Once the scraper is done accessing the database, it will now clean the data it received. The data will be removed of properties that currently appear to be unusable.
1. Once done cleaning, the scrapers will connect to Elasticsearch and add each of the cleaned data into the `amr` index.