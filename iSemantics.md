Short URL: [http://tinyurl.com/iSemantics](http://tinyurl.com/iSemantics)

Table of Contents
=================

  * [DBpedia property analysis](#dbpeida-property-analysis)
  * [DBpedia query log analysis](#dppedia-query-log-analysis)
  * [Preprocessing](#preprocessing)
  * [Syntactic analysis](#syntactic-analysis)
  * [Semantic analysis](#semantic-analysis)

## DBpedia property analysis 

* Get top 10 dbp properties 

```javascript
select ?p (count(?s) as ?count) where
{
   ?s ?p ?o .
   FILTER(regex(STR(?p), "http://dbpedia.org/property/", "i"))
} group by ?p
order by desc(?count)
limit 10
```

* Count the number of distinct dbo properties 


* Count the number of distinct dbp properties

## DBpedia query log analysis

* Count the number of distinct queries that use both dbo and dbp properties

```javascript
PREFIX sp:<http://spinrdf.org/sp#>
PREFIX lsqv: <http://lsq.aksw.org/vocab#>
SELECT COUNT DISTINCT (?id) as ?count 
FROM <http://dbpedia.org>
WHERE { 
    ?id lsqv:mentionsPredicate ?dbo;
        lsqv:mentionsPredicate ?dbp .
    FILTER(regex(STR(?dbo), "http://dbpedia.org/ontology/", "i") 
                 && regex(STR(?dbp), "http://dbpedia.org/property/", "i"))
}
```

## Preprocessing

* [Tokenization](https://figshare.com/articles/DBpedia_property_analyis/3168562)

## Syntactic analysis 

* [Normalized Levenshtein with 0.85 threshold](https://figshare.com/articles/SImilar_property_names_using_Normalized_Levenshtein_with_0_85_threshold/1491432)
* [Jaccard Similarity](https://figshare.com/articles/Dbpedia_2015_04_properties_Jaccard_Similarity/3166954)


## Semantic analysis

* [Semantic Similarity](https://figshare.com/articles/Semantic_Similarity/3168196)