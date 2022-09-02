
# About

* What is MediaCat and what is trying to achieve (use cases)
* [A document with evolving notes about the next release of MediaCat is available here on Google Docs](https://docs.google.com/document/d/1OHSEe-pdKC8JSf4kAwdH3J1F77YQq_SshuE_KThbCWE/edit#)
* [A diagram with evolving architecture is available](https://padlet.com/kirstastapelfeldt/sm88l9hv1rzy5ezx)

## Contact info
* The Slack for this project is teammediacat.slack.com

# Installation

* MediaCat code is stored in three repositories. Each repository contains information about how to run and manage this component of the MediaCat stack.  

## [mediacat-twitter-API-crawler](https://github.com/UTMediaCAT/mediacat-twitter-API-crawler)

MediaCat-twitter-API-crawler takes in a scope document in a prescribed format and crawls twitter handles, bringing back the contents of tweets. The end result is one or more .csvs containing all the tweets for the target twitter users. Detailed information for how to run and troubleshoot this application is available in the repository at:

* https://github.com/UTMediaCAT/mediacat-twitter-API-crawler/blob/main/twitter_api_demo.ipynb

## [mediacat-domain-crawler](https://github.com/UTMediaCAT/mediacat-domain-crawler)

mediacat-domain-crawler takes in a scope document in a prescribed format and crawls domains, bringing back the html contents of individual domains. Detailed information for how to run and troubleshoot this application is available in the repository at: 

* https://github.com/UTMediaCAT/mediacat-domain-crawler

## [Post-processor](https://github.com/UTMediaCAT/Post-processor)

Post-processor takes in the data results from both the twitter and domain crawlers and produces a .csv file in a prescribed format from which a user can determine citational practices and approaches between scope twitter and news media sources. Detailed information for how to run and troubleshoot this application is available in the repository at:

* https://github.com/UTMediaCAT/Post-processor/tree/main/Post_processor

# User Guide

* How to run this? Once you install this, go to the command line and execute xxx and it will put the output to xxx.


# Demo

* Example for how to use
* [Sample CSV scope input/output](https://docs.google.com/spreadsheets/d/1DJfiLT7XGL0XXttp8q0BKRZkn6swWAQ74gdlcaYG3CI/edit?usp=sharing)

# Troubleshooting

* Guidance and issues in running the software
* Additional developer Documentation is linked in the [readme](https://github.com/UTMediaCAT/mediacat-docs/blob/master/README.md)

# Credit

* All students that worked on it and grant funding that supported it










