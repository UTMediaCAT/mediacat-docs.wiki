# Agenda


1. John will continue looking at the various approaches to optimizing the postprocessor speed:
* try solving the race condition when using the same dictionary by adding a locking mechanism
* when using separate dictionaries, try a formal map produce from an existing python library
* for one dictionary, try assigning separate keys to each process, with a shared dictionary.
1. Colin will look at the repo front-end, and esp look at visualizations ticket (#7); will author a new pull request and we'll look at this request next week
1. John will deprecate Voyage repository
1. Alejandro will follow up on SSH issue for Compute Canada

## Notes

1. Optimizing Postprocessor speed
* John has tried several approaches to optimization and discussed with KS and Nat - the first approach is the best one. 2 days to 4 hours. 
* John spent the week looking at the alternatives and verified his original approach was the correct one to take. 
* New problem: Run out of memory at the very end and didn't process the twitter crawler data and needs to re-run the crawler. Working on an approach to monitor size and write to disk if the process is at risk, and is now seeking to re-run.
* John is having a problem with Graham cloud that he is trying to address (he keeps getting kicked out). He will write Alejandro who will write the Compute Canada stuff.