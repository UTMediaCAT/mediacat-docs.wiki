# Agenda

## Action Items

1. Pending confirmation wi1. th Kirsta: John will kill postprocessor and run only domain article crawl output

* Complete and passed to Colin.

1. Pending confirmation with Kirsta: John will look into multiprocessing with the postprocessor

* Setting up multiprocessing. Tried two different approaches. 1. was a shared python dictionary from which everything could read and write from, but there were race conditions and data missing, so that didn't work out although it ran very quickly. 2. Each process keep its own dictionary, but then final merging before output. That output seems to be what we expected (the same as running with process). The merging still takes a lot of time, so it only got us 7 minutes. But, if we ran with a bigger scope, we'd likely see a bigger difference. Now he is trying to run the full scope with the new multiprocess version, but it has done about a quarter of the domain issues in about an hour. 10 processes running for each of the domain and twitter (20 altogether).  
* Cross referencing is separate from merging. Go to each ID for an article and then accumulating the references from each of the processes to the final python dictionary. 

1. Colin would receive this in about 4 days, and would look it over for potential issues, and look at creating a few kinds of diagrams with it
1. Colin will find a place to store script for reading large output jsons from crawlers, and add this to the MVP notes.
1. Colin will figure out the SSH into Comp Canada as above
1. John will deprecate the Voyage repository

* Kirsta & Alejandro: answer Shengsong
