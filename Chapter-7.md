## Questions

### Chicken and egg

As chapter 8 appears to (we've not yet read it) introduce RDFS in earnest, was there some debate among the authors and/or editors about whether to have chapter 7's content come after chapter 8 rather than before it?

### No free lunch

§7.3 introduces materialized inferencing (forward chaining) and just-in-time (JIT) inferencing (backward chaining) and lists some of the plusses and minuses of each: Materialized inferencing is fast and simple, but can eat up storage in the face of "triple explosion" and introduces complexity when changing triples must be accommodated. JIT inferencing doesn't take up nearly as much storage but is slower and can lead to duplication with already-asserted triples. 

Are there other plusses and minuses in addition to these? Is a hybrid approach possible and, if so, what might it look like?


### Meaning of Meaning

Could you please expand on how "a modeling construct's meaning is given by the pattern of inferences that can be drawn from it" (pg. 199)?

This feels like an important statement, but I'm having a tough time wrapping my head around the implications. Is there a more tangible example available?

## Meeting Minutes

### Some notes taken from the discussion today (Fabien Gandon)

- In choosing between materialized inferencing (forward chaining) and on-demand inferencing (backward chaining) you also have some cases where you may have no choice. Here is one example: rules with existential quantification in the conclusion i.e. a rule that concludes on the fact something (we don’t know exactly what) exists. A simple example is the rule “if you are a person P then there must exist a person M who is your mother” `{ ?P a Person} => {?X a Person . ?X motherOf ?P}`. This is not a rule you can materialize because it will generate an infinity of persons: my mother, the mother of my mother, the mother of the mother of my mother…
- About the statement _“modeling construct's meaning is given by the pattern of inferences that can be drawn from it”_ and in relation with the question not expected knowledge and the example on `skos:broader` here is a case explaining how you could end up with unwanted triples and why you should always look at the semantics and inferences attached to a vocabulary [1] before reusing it:
  - In SKOS [2] the [broader property](https://www.w3.org/2009/08/skos-reference/skos.html#broader) is a sub-property of broaderTransitive which in turns is sub-property of `semanticRelation`. Now semantic relation is defined as a relation between two resources of type Concept. So if you use broader in your data every time you do that between two resources you will also create links of types `broaderTransitive` and `semanticRelation` between these two resources and you will also declare these two resources of type Concept.
  - This is why you must always check the commitment you are making and the inferences you are committing to… the semantic contract you are signing.
- About the many mistakes we will find on the semantic Web and linked data… I usually say _“the Web is a garbage can, the semantic Web is a semantic garbage can"_, but we can perform semantic waste separation”. Articles such as [The Pedantic Web](http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=4F5BA54F7963189352E90CB3E46D392C?doi=10.1.1.183.220&rep=rep1&type=pdf) [3] show we can find a lot of problems in the semantic Web. But they also show through semantics (e.g. OWL) and validation (e.g. SHACL) we can detect, filter, correct, etc.
- About the different levels/fragments/profiles of logic one can use in choosing the right expressivity-complexity balance, in addition to the many possibilities of capturing the semantics you want to apply (RDFS, OWL, SKOS, N3 rules, SPARQL/SPIN rules, RIF SWRL, SKOS, etc.) we can also mention that the SPARQL language you saw in chapter 6 has [a service description mechanism](https://www.w3.org/TR/sparql11-service-description/#sd-defaultEntailmentRegime) to list the features of an endpoint including the entailment profile (i.e. the inferences it performs) on the data it serves [4]
- On Hybrid SW & ML approaches there are already so many ways of coupling the two worlds: (ML->SW) for predicting missing links, learning ontologies, extracting RDF from raw data, …  (SW->ML) representing and augmenting knowledge graphs before learning, selecting training sets according to semantic features, generating potential explanation for predictions, …  (SW<->ML) coupling reasoning and learning over the same dataset to improve its quality, … One funny(*) example I came across recently: [representing neural networks in RDF](https://arxiv.org/pdf/1907.11569.pdf) [5] to make them [FAIR](https://www.nature.com/articles/sdata201618) [6]

- (*) I realize I may be the only one to find this funny.
- [1] ready for a rabbit hole? Here is one… the notion of Ontological Commitment https://en.wikipedia.org/wiki/Ontological_commitment
- [2] https://www.w3.org/2009/08/skos-reference/skos.html#broader
- [3] http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=4F5BA54F7963189352E90CB3E46D392C?doi=10.1.1.183.220&rep=rep1&type=pdf
- [4] https://www.w3.org/TR/sparql11-service-description/#sd-defaultEntailmentRegime  
- [5] https://arxiv.org/pdf/1907.11569.pdf
- [6] https://www.nature.com/articles/sdata201618

### Remarks from Jereme Mongeon

- Regarding the practicalities of ontological commitment, I’m reminded of Martin Hepp’s paper [Possible Ontologies](http://www.heppnetz.de/files/IEEE-IC-PossibleOntologies-published.pdf)
- He’s less concerned here with (e.g.) Quinean debates about what we should accept in principle as admissable to ontological discussion, and more about what entities and relations we’re pragmatically willing to accept within our models.
- Also, fun Wikipedia fact for people sitting in the “AND” part of the Venn Diagram of “Like Philosophical Rabbit Holes” and “Like American Rock Music”:
  - W.V.O. Quine is the uncle of guitarist Robert Quine, who played with Lou Reed, Matthew Sweet, Marianne Faithfull, and a lot more. And he’s a semi-distant cousin of Dan Auerbach of the Black Keys.
- In practice, useful ontologies must be small enough to have reasonable familiarization and commitment costs and big enough to provide substantial added value for using them.
- _Fabien Gandon_: 
  - absolutely: one design principle in ontology engineering is the "principle of minimal ontological commitment" which reminds me of my young years J https://tel.archives-ouvertes.fr/tel-00378201/document