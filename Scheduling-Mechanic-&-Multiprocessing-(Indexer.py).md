# Introduction
In Indexer.py, CORE, Unpaywall, and DOAJ database scrapers ([Python Scrapers](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Python-Scrapers)) are compiled and ran. There is also a scheduling mechanic that is used to rerun the scrapers at 11:59 PM every day. The schedule mechanic is from a python library called **schedule**. 

# Keywords 
Keywords are stored in line 19:
`keywords = 'search.json'`
The search.json file has all the keywords used alongside with the scrapers in order to index documents in the three databases (CORE, Unpaywall, and DOAJ). 

# Scrapers & runThreads()
 Three scrapers are used (CORE, Unpaywall, and DOAJ). These scrapers are ran through the `def runThreads()` function. All processes are start and join. Before starting the scrapers, time is recorded to later used to calculate the elapsed time for when the scraper start and finish. 
After runThreads(), elasticsearch is called in order to get all the number of documents in the index "amr" (all documents from CORE, Unpaywall, and DOAJ that has been indexed).
 
# Schedule Mechanic
`schedule.every().day.at("23:59").do(runThreads)` will execute the function runThreads() at 11:59 PM every day.

# How to run the Indexer.py?
In the AccessMyResearch directory, run "python indexer.py".
You should expect to see "Running processes" be printed in terminal and then followed by the total documents being indexed from DOAJ, Unpaywall, and CORE. 

Once all processes have been completed, "All processes done" will appear" along with the total indexing time, and a message for re-running the schedule appear. 
