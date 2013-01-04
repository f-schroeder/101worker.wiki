# Headline

Tokenize 101repo files and compute some basic metrics

# Source code

https://github.com/101companies/101worker/tree/master/modules/metrics101meta

# Input

* http://data.101companies.org/dumps/matches.json as prepared by [Module matches101meta](Module matches101meta)

# Output

* *.tokens.json file per 101repo file with GeSHi code per metadata
* *.metrics.json file per 101repo file with GeSHi code per metadata

# Clients

* 101explorer
* [Module summary101meta](Module summary101meta)
* Ongoing efforts on data mining from tokens

# Sample

Consider the following *.tokens.json file:

http://data.101companies.org/resources/contributions/jaxbComposition/org/softlang/model/Company.java.tokens.json

It shows Java source code for the 101repo file jaxbComposition/org/softlang/model/Company.java in tokenized form.

Consider the following *.metrics.json file:

http://data.101companies.org/resources/contributions/jaxbComposition/org/softlang/model/Company.java.metrics.json

It shows some basic metrics for the same 101repo file.

# Description

This module looks up the GeSHi code from the metadata for a file and applies GeSHi and MegaLib to extract a token sequence from the the file contents. What GeSHi considers a token for a given language is quite likely not exactly what a proper lexer for the language would consider a token. This is because GeSHi does not perform proper lexical analysis. In addition to the token sequence, this module also computes also basic metrics such as "lines of code".

