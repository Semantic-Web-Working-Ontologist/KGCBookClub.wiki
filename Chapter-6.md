## Questions

### MINUS vs FILTER NOT EXISTS?

On page 145 when introducing negation in SPARQL you say "There is a subtle difference in how they (MINUS and FILTER NOT EXISTS) work, that is beyond the scope of this discussion." It makes me curious. Can we go beyond?

### DevOps concepts applied to RDF

Last week I have attended a webinar from the company Semantic Arts in which they introduce their concept SemOps, which is DevOps (Development and IT operations) and continuous integration ideas applied to ontology development. In the technics they present, they use a lot of SPARQL queries (in particular ASK) to test the changes they make on the graph. I am curious about your thoughts on such technics to developed and make an RDF graph evolve.

### Property paths

Can you recommend an in-depth treatment of property paths? They look to be very powerful--and to have a (usually) positive impact on query performance--but seem quite under-documented (your and DuCharme's books notwithstanding). [This](https://hal.inria.fr/hal-01930697/document) reference is quite useful, but I'm hoping there are others.

### Learning SPARQL by “speaking” it [A1 level student] 

This thread has 1 prompt for a green-horn exercise (i) and 2 broad questions (ii, iii). 

i. Can we please write together two queries [I know from experience that this is the best way to learn a language] 
So, 1st query (both are taken from [TBL's book Weaving the Web](https://www.w3.org/People/Berners-Lee/Weaving/) p. 179-180)

**[Please excuse my terrible SPARQL! I am learning]**

a. Yellow cars for sale 

SELECT ?q
WHERE { ?q a: dbo:vehicle 
                  ?q hasColor: ?color
FILTER {?color = yellow
}

b. Did any baseball teams play yesterday in a place where the temperature was 22 C?

[HELP!]

ii. Is it true that the breadth and depth of my understanding of datasets depends on my ability to write SPARQL queries.

iii. How is semantic search related to SPARQL? And is is potentially possible to build a "converter"/"translator" from natural language to SPARQL? It seems that we are now in the situation where we need to speak the language of the system in order to talk to it.

P.s. (mini rant) I have studied Latin and now I can say that Latin is a breeze :) - Just wanted to share :)]

### Fourth edition suggestion

Perhaps in a subsequent edition you might consider extending the "Data in queries" section (p. 176) to show how a VALUES table (Q 6.66) can be used to simplify a UNION query (Q 6.60).

## Meeting Minutes

### Chapter summary

* SPARQL as a first query language is pretty easy to learn.
* It turns out that it is harder to learn SPARQL coming from another query language experience such as SQL.
* From the query interface in the [Semantic Web for the Working Ontologist website](http://workingontologist.org/Queries/ch-6-18-20.html), you can click the owl and view the query in Data.World snippet.

### Learning SPARQL by “speaking” it [A1 level student]

* You can use SPARQL to query the structure of data so you can then build your queries
* You can experiment with the book online examples or with the many freely available datasets
* BE careful to make the difference between a string and a "thing"
  * Representation in strings can be confusing, due to language differences and other overlaps of data
  * If possible, represent as a "thing" instead of as a string

### Property paths

* For details about property paths, look at the specs
* Property-paths tend to have a positive impact on query performance

Query engine notes:

* The order of triples in a SPARQL query has an impact on the performance
* Though modern query engines have optimizer (Jena does not)

### DevOps concepts applied to RDF

* [Semantic Arts](https://www.semanticarts.com/) has introduced a concept called SemOps, which is the application of [DevOps](https://en.wikipedia.org/wiki/DevOps) and Continuous Integration applied to Ontology development: [see their webinar on youtube](https://www.youtube.com/watch?v=Iu8fcJKVk1c)

### FORMAT LATER ###
    - #insights
        - [[Data.World]] allows you to query in either [[SQL]] or [[SPARQL]]
        - From the query interface in the [[Semantic Web for the Working Ontologist]] website (e.g. http://workingontologist.org/Queries/ch-6-18-20.html), you can click the owl and view the query in [[Data.World]]
        - Representation in strings can be confusing, due to language differences and other overlaps of data
            - If you can, represent as a "thing" instead of as a string
        - Property-paths tend to have a positive impact on query performance
        - [[Semantic Arts]] has introduced a concept called [[SemOps]], which is the application of [[DevOps]] and [[Continuous Integration]] applied to [[Ontology]] development
            - #tools
                - [[Terminus Hub]] by [[TerminusDB]]
                    - https://terminusdb.com/hub/
                    - [[Git]] for knowledge graphs
                - [[RDFUnit]]
                    - http://aksw.org/Projects/RDFUnit.html
                    - [[RDF]] unit-testing suite
    - #comments
        - Examples done during bookclub sessions will be kept in [[Data.World]] here - [[Dean Allemang]]
            - https://data.world/swwo/bookclubexamplequeries/workspace
        - Many people come to learn [[SPARQL]] as their first [[query language]] - [[Dean Allemang]]
            - Those who have already learned [[SQL]] often find [[SPARQL]] confusing
        - A string usually refers to a literal. A "thing" can be anything referred to by a URI - [[Matthias Sesboue]]
        - `string = “datatype property”` and `thing = “object property”` - Andy Fitzgerald
        - `MINUS` takes a subtractive stance to querying, while `FILTER NOT EXISTS` takes a "do not match" stance - [[Ellie Young]]
    - #keyq
        - Could you query the entire [[WWW]]?
            - #comments
                - You would need to know something about the data - [[Dean Allemang]]
                    - #insights
                        - [[SPARQL]] allows you to query the structure of the data if you don't already know the schema
    - #books
        - [[Weaving the Web]] by [[Tim Berners Lee]]