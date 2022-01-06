# Agenda
* update on small site crawl (https://electronicintifada.net/, https://mondoweiss.net/, https://jewishjournal.com/, https://www.tabletmag.com/, http://jewishcurrents.org)
  * does it need to be put through postprocessor? (John should have some notes)
* investigate whether Twint issue resolved: https://github.com/twintproject/twint/pull/1307
  * several comments on that thread are no longer there -- so maybe the new commit worked? 
* optimizing crawl speed with Javascript crawler (instead of redeploying Python crawler) (see https://github.com/UTMediaCAT/mediacat-docs/wiki/December-16%2C-2021)
  * would be great to crawl NYTimes.com
  * John confirmed that several crawls can occur on the same instance, and now just need to see if possible to crawl one domain with several processes
* optimizing CSV preparation (see https://github.com/UTMediaCAT/mediacat-docs/wiki/December-16%2C-2021) 
  * CSV format? better to have separate, smaller files, eg, one for each source site (like Haaretz.com)?
  * would be really great to have the relevant hyperlink listed in each row somehow 
* security issues from Compute Canada:
  * If you have not applied OS updates recently, make time to schedule an outage of your instance to apply operating system and application updates.
  * Review your security group rules and lock down access to services to as few remote IP prefixes as possible.
  * Delete cloud instances you are no longer using/maintaining as those pose a security risk and are consuming valuable resources.
* issues with al-monitor crawl, see: https://docs.google.com/document/d/1_306LFgJb0SheUyjN0vHwecaSHy93ntVfT68hABMKYM/edit#heading=h.rjswpmbmsyoa


