# Summary

Get a local 101worker copy which resembles the state of the actual 101worker.

# Description

Follow these steps:

* Git clone 101worker, if necessary.
* Change directory to 101worker directory.
* Git pull, to be up-to-date, if necessary.
* Run "make download" to get all remote results.

This recipe specifically obtains these remote results (next to the 101worker directory):

* 101web: dumps, resources, and views exposed at data.101companies.org. 
* 101results: various resources retrieved and built by various modules.
