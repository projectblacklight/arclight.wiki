### Configuring Solr and Search Relevancy
For documentation about configuring Solr in any Blacklight application, consult the [Blacklight wiki](https://github.com/projectblacklight/blacklight/wiki/Solr-Configuration).  
[solrconfig.xml](https://github.com/projectblacklight/blacklight/blob/master/lib/generators/blacklight/templates/solr/conf/solrconfig.xml) is mostly used for configuring the search relevancy and boosting settings.  
[schema.xml](https://github.com/projectblacklight/blacklight/blob/master/lib/generators/blacklight/templates/solr/conf/schema.xml) is mostly used for configuring how a document field should get parsed and analyzed.    

**Different options to modify the score of the documents in solr to get the most relevant results higher in the results list.**.     
1. [Query Time](https://lucene.apache.org/solr/guide/8_2/the-standard-query-parser.html). 
2. Query Time Boosting with the [Dismax Query Parser](https://lucene.apache.org/solr/guide/8_2/the-dismax-query-parser.html):
* Using [Fields](https://lucene.apache.org/solr/guide/8_2/the-dismax-query-parser.html#qf-query-fields-parameter): The Dismax Query Parser QP (get more info) will create a query that will be executed on many different fields. It provides the ability to consider some fields more important than others with the “qf” (query fields) parameter. The same parameter is used to specify the different fileds on which to execute the user query.
* Using a [Phrase](https://lucene.apache.org/solr/guide/8_2/the-dismax-query-parser.html#pf-phrase-fields-parameter)
* Using a [Query](https://lucene.apache.org/solr/guide/8_2/the-dismax-query-parser.html#bq-boost-query-parameter): A boost query will influence the score of the result. Example: bq=bookmarked:true will boost the documents that are bookmarked regardless of the user query. 
* Using [Functions](https://lucene.apache.org/solr/guide/8_2/the-dismax-query-parser.html#bf-boost-functions-parameter): Similar to using queries.
* Using the [tie Breaker](https://lucene.apache.org/solr/guide/8_2/the-dismax-query-parser.html#the-tie-tie-breaker-parameter): example from the [PUL catalog](https://github.com/pulibrary/pul_solr/blob/46f687e13ec05788824200ff79ee8d9518cfc22f/solr_configs/catalog-production/conf/solrconfig.xml#L401).  

[Examples of Queries Submitted to the DisMax Query Parser](https://lucene.apache.org/solr/guide/8_2/the-dismax-query-parser.html#examples-of-queries-submitted-to-the-dismax-query-parser)

***

### [Slides about relevancy from Lucidworks](https://www.slideshare.net/treygrainger/self-learned-relevancy-with-apache-solr)   
For more control over how a search term gets processed by Solr, look at the documentation for [Understanding Analyzers, Tokenizers and Filters.](https://lucene.apache.org/solr/guide/8_1/understanding-analyzers-tokenizers-and-filters.html) Solr comes packaged with sample field configurations to handle searches in multiple languages.   

**Suggestions**   
Solr relevancy tests, [rspec-solr](https://github.com/sul-dlss/rspec-solr), [pul_solr](https://github.com/pulibrary/pul_solr/tree/master/solr_configs).   
Adding extra fields to boost exact matches: left-anchor fields, exact title fields.   
Exclude some words from stemming - [protwords.txt](https://github.com/projectblacklight/arclight/blob/master/solr/conf/protwords.txt).   
Have a version of the field that does language analysis and one that leaves it unchanged, example from [PUL catalog](https://github.com/pulibrary/pul_solr/blob/739c5667e823e24576f3706839c8c04d54fa3985/solr_configs/catalog-production/conf/schema.xml#L674).   
