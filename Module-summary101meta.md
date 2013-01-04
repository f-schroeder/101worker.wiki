# Headline

Aggregate scattered metadata, metrics, et al. per file

# Source code

https://github.com/101companies/101worker/tree/master/modules/summary101meta

# Input

* http://data.101companies.org/dumps/matches.json as prepared by [Module matches101meta](Module matches101meta)
* http://data.101companies.org/dumps/predicates.json as prepared by [Module predicates101meta](Module predicates101meta)
* http://data.101companies.org/dumps/fragments.json as prepared by [Module fragments101meta](Module fragments101meta)
* *.metrics.json files in 101repo as prepared by [Module metrics101meta](Module metrics101meta)

# Output

* *.summary.json files per 101repo file

# Clients

* [Module index101meta](Module index101meta): continues aggregation at the directory level

# Sample

Consider the following *.summary.json file:

http://data.101companies.org/resources/contributions/jaxbComposition/org/softlang/model/Company.java.summary.json

It summarizes some metadata, metrics, et al. for the given file jaxbComposition/org/softlang/model/Company.java; the data is scattered a number of other files (see the other extensions for said file).

# Description

Various metadata, metrics et al. is computed for each file (see the input dependencies above). As a result of the modular approach and some implementation constraints, all such data is scattered over several files, which makes it hard to consume by other modules. Thus, the present module aggregates all such data in a single summary file (see the sample above). Such aggregation is also continued at the directory level; see the [Module index101meta](Module index101meta).