# Agenda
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

* Alejandro: scope document: up-to-date scope without problematic aliases (NRG, Globes, The Marker, etc)
  * see MVP: "The current updated scope is entitled “MediaCAT Updated Complete Scope” (ask for permission to access). It is the scope that should be used when running projects for Alejandro Paz’s research. Before running, the scope needs to be formatted for MediaCATL the relevant columns are A, B, D, P, Q, and R. The following columns can be converted into one column with spikes (|) between the terms: E, F, G, X, Y."

## Questions from looking at results:
* The following tweet was retweeted by another NYT journalist (within our crawl scope), @halbfinger:
https://twitter.com/IKershner/status/1278240798165872645
  * However, we don’t see a result for @halbfinger. 
  * Question: maybe retweets aren’t counted in result, only quote tweets? This actually makes sense.

