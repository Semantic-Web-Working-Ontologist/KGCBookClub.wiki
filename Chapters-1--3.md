## Questions

### You talk about 'layering' RDF data. Can you give an example of what that looks like?

### Where can we find sample data in Turtle? Can we see that for the examples in the book?

* http://workingontologist.org/ has all of the data and the queries.

### What are the elements of successful semantic models? 

* Some of the best semantic modelers come from data modeling
* A good semantic model is a durable data model
* Commonality and variability
   * Come from software re-use
   * Help guide you when building a model - what do the entities/things in the UoD have in common? That's the high level. How do they differ/vary? That's the low level.
* A good semantic model manages to cover both variability and commonality
* Hendler - A good semantic model is modular (as opposed to monolithic). This PoV has informed the development of ontologies in that they can be specific to a domain and then be combined with each other.
* From software engineering: tight cohesion and loose coupling
* Assessing a semantic model via competency questions: Questions that the model should be able to answer; can also be driven by use cases--does the model cover them sufficiently?
* Stephan - Recommends frugality, sparseness, and extendability. Must balance these with "future proofing."
   * Dean - this brings to mind scoping - you can't wait to start your project until your model is "done" (it never will be). Best to iterate, starting with a bit of modeling and build on it.
   * Dean - be careful to not carry over ERD/relational "baggage" when building a semantic model.
 
### How does RDF deal with multiple frames of data? For example, celebrity Obama and president Obama? Are they linked to one same entity?

* In some sense RDF is mute on this question in that there's more than one way to tackle it.
* Similar to the "Pluto" example in the book--how does one reconcile the astronomical view with the astrological one? In the book, the two models are merged by having them both point to the same URI.
* Can also, though, have two separate URIs, one for each PoV. In the end it comes down to what makes sense for your domain.
* RDF+ and SKOS have much to say on this topic. Stay tuned.

### RDF* and SPARQL*

* Proposals for extending RDF and SPARQL
* Related to reification (annotation?)
* Bob DuCharme (_[Learning SPARQL](http://www.learningsparql.com/)_ author): Sometimes when you think you need to reify you've likely missed a concept that belongs on your model. More [here](http://www.bobdc.com/blog/reification-is-a-red-herring/).
* Craig: "Is it fair to say RDF* and SPARQL* are a response to property graphs, and an attempt to align RDF with property graphs?"
   * Dean: Yes.
* Reference (see Yutong's transcript entry, below): "[Position Statement: The RDF* and SPARQL* Approach to Annotate Statements in RDF and to Reconcile RDF and Property Graphs](https://blog.liu.se/olafhartig/2019/01/10/position-statement-rdf-star-and-sparql-star/)" by Olaf Hartig

### Is “formal reification” a structure that is used frequently, or is reification a case where blank nodes are more often brought into play (e.g. with OWL)? Is one more common (or useful) than the other?

* This question wasn't addressed directly, but was touched on above, in the "RDF* and SPARQL*" section.
## Meeting Minutes

* Report book errors by creating a new issue on the GitHub site, or adding to [this](https://github.com/Semantic-Web-Working-Ontologist/KGCBookClub/issues/38) one.

## Zoom chat transcript (pasted as-written but with added hyperlinks where appropriate)

* Jim Hendler: At the risk of promoting a different book, Kendall and McGuinness' _[Ontology Engineering](https://www.amazon.com/Ontology-Engineering-Synthesis-Lectures-Semantic/dp/1681733102)_ is more focused on ontology development per se, but has a lot about developing use cases and competency questions at a level deeper than when Dean and I went into it

* Yutong Luo: One of the hardest issues in the modeling is the one of “how expressive” — these days a slogan “just enough ontology” is out there — bottom line is to use what you need for the case your working on - as Dean just said, iteration is a good way to do this
RDF* and SPARQL* are discussed in "[Position Statement: The RDF* and SPARQL* Approach to Annotate Statements in RDF and to Reconcile RDF and Property Graphs](https://blog.liu.se/olafhartig/2019/01/10/position-statement-rdf-star-and-sparql-star/)" for those wondering
but it’s essentially a way to standardize something that each of the stores does differently

* Craig Trim: Is it fair to say rdf* and sparql* are a response to property graphs, and an attempt to align RDF with property graphs?

* David Etlin: Linguists reify events to give semantics of verbs (Slides: ["Terence Parsons (1990):Events in the Semantics of English, A Study in Subatomic Semantics](http://verbs.colorado.edu/~mpalmer/Ling7800/ParsonsMP.pdf)")

* Dean Allemang: I'm sure folks would be interested to see the OMG standard and the blog you mentioned from Bob Duchamp blog: "Reification is irrelevant" (See link above under "RDF* and SPARQL*")

### Concepts mentioned
- FIBO (Financial Industry Business Ontology)
- Financial industry "swap"
- Credit default swap
- Interest rate swap
- Super-typing
- Sub-typing
- Modularity
- Competency Questions
- Bottom-up Modeling
- Reification
- Distributed Systems

### Books
* Ontology Engineering (Synthesis Lectures on the Semantic Web: Theory and Technology) (See link above under "Zoom chat transcript")