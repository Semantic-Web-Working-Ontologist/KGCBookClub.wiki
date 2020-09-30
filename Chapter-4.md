## Questions

### Examples of how Linked Data on web pages is used in the wild (beyond SEO)?
On page 73 you mention converters for extracting linked data from web pages. Are there any examples you could share of this in action (i.e. beyond Google's Rich Results), and what the benefit is for pages that publish, say Schema.org as JSON-LD? (Some motivation for this: how make a case to colleagues and clients that this is something to include in a web project). 

### Do you have some example of such applications embedding actual code in the triples?

For instance, having a model expressed with RDF triples that seat on top of a system to federate data that are siloed in various DBs.

### Can you please elaborate on this "Transferring RDF datasets from one store to another" being a "result of ... [an] aggressive standardisation process"

I am curious to learn more about the history of this "shared" understanding about RDF merging and federation. How that happened - what was the dynamics between different parties in the standardisation process back then.

### converting relational databases to RDF

I would like to learn more about converting relational databases to RDF.
If time allows, could you elaborate on this topic, the process, the tools used?

### Linked Data Jazz
Is Linked Data Jazz an example of a web service ("single index of information resources") built on top of RDF? [https://linkedjazz.org/](https://linkedjazz.org/)
Would be happy to hear more examples, if anyone has a list or collects :) RDF apps

### Control access 

In the context of data federation in an enterprise environment,

* what are your views on the data access control?
* and which are the technologies you are aware of that can make the control access transparent?

...for instance when building up an enterprise knowledge graph with instance data. 



## Meeting Minutes

### Linked Data Jazz

* Yes this app is powered by a triple store
* Here is a non-exhaustive list of other examples of such app:
  * [http://www.ontobee.org/](http://www.ontobee.org/)
  * [https://spec.edmcouncil.org/](https://spec.edmcouncil.org/)
  * [http://www.visualdataweb.org/relfinder.php](http://www.visualdataweb.org/relfinder.php)
  * [https://essepuntato.it/lode/](https://essepuntato.it/lode/)
  * [http://cltl.nl/visualrdf/?url=http://cltl.nl/visualrdf/](http://cltl.nl/visualrdf/?url=http://cltl.nl/visualrdf/)

Some of those are visualization tools. It would be interesting to have people add the one they know so we can have a list of them:
 
*
*

Here are some focused on UML oriented OWL visualizations:

* [TopQuadrant](https://www.topquadrant.com/) as one tool
* [http://www.visualdataweb.de/webvowl/#foaf](http://www.visualdataweb.de/webvowl/#foaf)

### Examples of how Linked Data on web pages is used in the wild (beyond SEO)?

* There is a great example in chapter 10 of the book in which [schema.org](https://schema.org/) is used in a shopping context
* Amazon Alexa is another great example of an application making use of the Linked data for instance to give the opening hours listed on the webpage of a shop
* We all know of [The Open Graph protocol](https://ogp.me/) through the Facebook like button.
  * The "like button" on Facebook (and other sites) uses the Open Graph Protocol which is based on RDFa
  * If you use an RDFa parser on a page that uses the Open Graph Protocol, you can extract data

All the above (+ SEO) are great examples of why you would include schema.org and other RDF-based information on your website.

### Do you have some example of such applications embedding actual code in the triples?

Certain large enterprises (especially ones that result from mergers) have innumerable relational databases, for which you can create a virtualized graph layer on top. This graph layer can in some cases embed pieces of code (which is actually data) to extract the data from a specific DB.

### converting relational databases to RDF

* Tools for converting relational databases into Graph Database (RDF triple based)
  - [OpenLink Structured Data Sniffer](https://chrome.google.com/webstore/detail/openlink-structured-data/egdaiaihbdoiibopledjahjaihbmjhdj?hl=en) Chrome Extension
  - [Data.world](https://data.world/) has a tool called UltraWrap
  - [Stardog](https://www.stardog.com/) also has one
  - [SPARQL micro service](https://github.com/frmichel/sparql-micro-service)
  - [OnTop](https://github.com/ontop/ontop)
  - [ANZO from Cambridge Semantics](https://www.cambridgesemantics.com/product/)
  - [xR2RML](https://github.com/frmichel/morph-xr2rml)
  - [Tarql](http://tarql.github.io/)

### Can you please elaborate on this "Transferring RDF datasets from one store to another" being a "result of ... [an] aggressive standardisation process"

- The key point here having some well-defined standards.
- The standard ensures that any RDF compliant DB (triple store), regardless of the vendor or the way it has been implemented, will always interpret RDF data the same way. And this can be mathematically proven. Therefore RDF data can easily be moved from one RDF triple store to another.
- The strong mathematical foundation is the reason why the RDF standard is still around and used after all these years. It provides a strong and reliable logic that enables proof.
- RDFa standard is very modest - does what it sets out to do very well, and doesn't try to do too much (Dean Allemang)
- The power of the Semantic Web standards is that many interoperable tools & systems may arise naturally

### Control access 

- Security as been dealt with often late on the Web (see the history of HTTP -> HTTPS) and in the Semantic Web it is recognized as a big problem (e.g. [http://wimmics.inria.fr/projects/shi3ld/](http://wimmics.inria.fr/projects/shi3ld/) ) but no standards of W3C address that although the next working groups of W3C may be working on security aspects at W3C such as Canonical RDF etc. (Fabien Gandon)