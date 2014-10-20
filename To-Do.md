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


* Dataset page
 * <s>Dataset title: "new dataset" and then "Network $filename"</s>
 * <s>Hide CD runs until a network is uploaded</s>
 * <s>"KB bytes"</s>
 * <s>Make it always delete old network.</s>
 * <s>Table of network properties</s>, and picture at the top - need mini-picture
 * Foldable sections?
 * Method semantics
  * Each new run makes a new method page
  * You have the ability to delete old runs easily from the main page
  * Selecting a method in the drop-down displays a paragraph of what it's about.  Or a link to the methods page above.
  * <s>Categories of methods</s>

* Method page 
 * <s>Pretty display name - use that everywhere instead of the class name.</s> (also on dataset page)
 * <s>Move all docstrings to the bottom.</s>
 * <s>Remove options that are set in a child class that are only documented in the parent class.</s>
 * <s>In pcd, have the raw output be more descriptiove, say "command line", etc.</s>
 * <s>On the communities result, "Ran $name with $options on $ds.netfile_name".</s>
 * <s>Replace "Current community state: D" with something better.</s>
 * <s>Download: line split into two: one for text formats, then one for downloading graphs with attributes</s>
 * Fix "0 minutes".
 * <s>When there is only one layer, remove the outer \<ul\>.</s>
 * Uppercase vs lowercase names?
 * <s>In title, put "(Running)" or Done, etc, so you don't have to scroll to the bottom.</s>

# Done
* Add logging system
* Better dataset ID incrementer
* Link URLs in docstrings