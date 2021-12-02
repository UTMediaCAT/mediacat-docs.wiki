# Agenda
## Action Items from last week
- update on Twitter crawler? 
- John to work on issue of slow processing for Found URLs (utility script populating JSON)
- John will look into getting the domain from link for twitter crawler to resolve issue of missing URLs 
- John to run some scripts on the output from al-monitor crawl after stopping the domain crawl to see if there are duplicates. If there are no duplicates, run through URL-finding utility script and then start the start post-processor on this data. 
- John to run the new, database-free metascraper script against 10 JSON from the NYT crawl that have the date in the URL, and respond back about success rate. Share these JSON with Colin, who will run html date against the same sample so we can compare the success. 
- John to delete old metascraper and commit new metascraper to utils folder for the post-processor. 
- Colin to document and commit his .csv processing script to a utils folder in the Front-End repository
- Colin to look at the work involved in running this python crawler again: https://github.com/UTMediaCAT/Voyage/blob/master-conversion/src/Crawler.py particularly the underlying library. What would it take to refactor or redevelop this crawler, and what benefits would it bring to the project. One key piece is understanding the domains supported by the library and how many of those appear in Alejandro's scope. See documentation here: https://newspaper.readthedocs.io/en/latest/