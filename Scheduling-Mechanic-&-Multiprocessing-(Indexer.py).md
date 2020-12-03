# Introduction
In Indexer.py, CORE, Unpaywall, and DOAJ database scrapers () are compiled and ran. There is also a scheduling mechanic that is used to rerun the scrapers at 11:59 PM every day. The schedule mechanic is from a python library called **schedule**. 

# Keywords 
Keywords are stored in line 19:
`keywords = 'search.json'`
The search.json file has all the keywords used alongside with the scrapers in order to index documents in the three databases (CORE, Unpaywall, and DOAJ). 

# Scrapers & runThreads()
 Three scrapers are used (CORE, Unpaywall, and DOAJ). These scrapers are ran through the `def runThreads()` function. All processes are start and join. Before starting the scrapers, time is recorded to later used to calculate the elapsed time for when the scraper start and finish. 
After runThreads(), elasticsearch is called in order to get all the number of documents in the index "amr" (all documents from CORE, Unpaywall, and DOAJ that has been indexed).
 
# Schedule Mechanic
`schedule.every().day.at("23:59").do(runThreads)` will execute the function runThreads() at 11:59 PM every day. 

`try:
        print(" Will rerun the scrapers at 11:59 PM")
        schedule.every().day.at("23:59").do(runThreads) #Rerun the scrapers every 11:59 PM
    except:
        print("Error with scheduling")`


    `while True: 
        try:
            schedule.run_pending()
            time.sleep(1)
        except:
            print("Error with scheduling")`
