# Headline

Generate HTML representation of 101repo files with GeSHi

# Source code

https://github.com/101companies/101worker/tree/master/modules/geshi101meta

# Input

* http://data.101companies.org/dumps/matches.json as prepared by [Module matches101meta](Module matches101meta)

# Output

* *.geshi.html file per 101repo file with GeSHi code per metadata

# Clients

* 101explorer
* Web browser

# Sample

Consider the following *.geshi.html file:

http://data.101companies.org/resources/contributions/jaxbComposition/org/softlang/model/Company.java.geshi.html

It shows Java source code for the given file jaxbComposition/org/softlang/model/Company.java.

# Description

This module looks up the GeSHi code from the metadata for a file and applies GeSHi accordingly so that suitable HTML is generated for the file. GeSHi is invoked in a manner that the line numbers are addressable via CSS, if needed, for example, when highlighting some located fragment.
