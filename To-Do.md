# Before release


* Documentation
  * Thanks page: projects with code, method writers, testers, reviewers
  * About page: who is involved
  * Contact page
  * Terms of use/disclaimer of warranty
  * How to contribute
* Footer on bottom with key links
* Fill out all method documentation
 * Summary
 * License
 * Arguments
 * URLs: homepage, code
 * Citations
* Static file location for code dumps.
* Methods licenses
 * Check licenses
 * Make section for reference page independent of datasets
 * Make a list of all method licenses
 * Order methods in order of emailing
 * Email method people
 * Method requirements:
  * Ideal: AGPLv3
  * Minimum: any usage less than 1000 nodes.
* Remove non-functional methods.
* Test queuing system (time limits, why do you have to reload page, return sooner if it takes a while)
* Add user account system
  * configurable limits per user.
* Add administrator view for queuing system and dataset view
* Add dataset cleanup functions (remove datasets after N days).
* Compute time scales of different methods to use as time limits.
* new CD objects for each CD submission.  This is needed in order to log all resources used.  Getting a CD object will return the most recent one.
* Check that all upload formats can: read networks, process weights successfully, get correct node labels. (make unit tests)



# Done
* Add logging system
* Better dataset ID incrementer
* Link URLs in docstrings