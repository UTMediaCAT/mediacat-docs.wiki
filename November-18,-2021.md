# Agenda
* John: regarding Raiyan's out-of-scope URLs notes, and what can be done in the case of a single domain (or limited domain) crawl given that domain crawler propagates to found_urls and not postprocessor
  * thoughts on metascraper?
* John: results of new twitter crawl with url unfurler?
  * also: [new twitter crawl](https://docs.google.com/spreadsheets/d/1SPCEP32RlMsq5ZqbdrydcMoQD9_GKkjRxpS5kCHiCoI/edit#gid=1953198028) seems to include a lot of info that isn't being propagated to the postprocessed output (like, retweet, etc counts)
    * e.g., having quote tweet signaled important
* John: al-monitor crawl?
* John: pull requests from Colin
* Colin: count with stacked area chart? 
* Colin: a chance to look at python crawler? 
* Alejandro: KPP/MediaCAT twitter crawl scope ready - when good time? 
* Alejandro: RA working on updating scope, where add link? MVP?

# Notes not saved from meeting -- human error
* unfortuantely, Alejandro didn't save his notes

# Tasks:
* John:
  * utility to add relevant urls from scope to "found_url"
    * question: would we want a whole list of urls for each JSON file/node (article) or each row of csv (tweets)? Shouldn't the postprocessor decide which are relevant and which are not? 
  * document the twitter crawler feature of expanding short urls, and push to master
  * update on the al-monitor crawl on Monday
  * do some research on metascraper, looking into what Jacqueline had come up with and seeing if there is some other way

* Colin:
  * generate csv with information from revised NYT twitter data as discussed (ie with expanded short url)
  * generate new stacked area chart (esp with rows in orange in file 2021 KPP-MediaCAT Scope Source Sites)
  * if time allows: look at python crawler

* Alejandro:
  * update MVP with new scopes