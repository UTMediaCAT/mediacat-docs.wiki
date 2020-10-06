## Agenda

* Discuss sample output and ensure it is properly structured (with June). 
* Jacqueline & Amy presenting research on infrastructure technologies for the project
* Demo of Parser (Danhua)
* Demo of Crawler (Raiyan)
* Twitter Crawler - what comes next
* Parsing sample data from crawler (backend component - Postprocessor)
* Ticket Update

## Notes
* Relation for sample scope clarified: the "referring ID"s for a given article would be the IDs for entities which mention the article or link to it
* Jacqueline: Node.js Express outperforms Python and Flask in terms of input and output operations (when communicating with the crawlers and the application), previous developers on the team also suggested that the Node.js Express framework would be optimal
* Danhua's demo: The processing script notebook walk-through shows 
    * inserting unique IDs
    * creating new rows for associated twitter handles, this will link related sources together through a matching unique id (ex. twitter accounts debkafile and debka_english)
    * new records with linked ids create the processed version of the dataframe 
    * sorts items into "News Source" object and "Twitter Handle" object
    * test checks 
        * csv input
        * check for valid twitter handle (if run into error, this row will be indicated) 
        * check for valid type (e.g. "Twitter Handle" or "News Source") 
        * check for valid url 
        * check for unicode text
* Recommendations to Danhua
    * explore existing functions to check for valid URLs or [create own URL check](https://stackoverflow.com/questions/16778435/python-check-if-website-exists)
    * continuing with splitting the logic of the processing script into individual functions 
