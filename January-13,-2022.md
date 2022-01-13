# Agenda
* Move back to tickets? 
* Colin: setting up a jupyter hub on our resources - update
* Shengsong: Compute Canada updates and mapping -- update
  * shd Compute Canada map be made private? 
* Shengsong: setting up an instance of the domain crawler for nytimes.com -- update
  * with benchmark for speed, can think about optimizing crawler
* Shengsong: Documentation for setting up crawler was confusing, and there is an older documentation (delete?)
* Alejandro: list of commands needed first for jupyter 
* next steps for Shengsong:
  * looking to see if Twint issues are resolved and a crawl can be done
  * forensics on issues with al-monitor crawl (see link above)

# List of commands for Jupyter:
* organize by column
* export to spreadsheet format
* include actual hyperlink or text alias found (see below)
* filter by certain results (e.g., Haaretz or other)
* import (modified) spreadsheet for visualization or other
* visualization

* some of these commands would be better to do as exported in excel or other application:
  * scroll through results
  * delete rows with particular regex (e.g., see the landing pages of al-monitor crawl)

# Jupyter hub on compute canada:
* Colin has ported over the old script to convert postprocessed results to spreadsheet (either csv or excel, other formats too) for export
* Colin will also port over the visualization scripts
* Colin also produced an excel spread sheet with all the relevant citations into a column called citations, should also include text alias
* Colin will adapt the script to allow for either enumerating citations in distinct rows for a given URL-story (such that the URL-story will appear in multiple rows in the results), or else aggregating all citations into one cell for that given URL-story (such that the URL-story will appear only in one row in the results)