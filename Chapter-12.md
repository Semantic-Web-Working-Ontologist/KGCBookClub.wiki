## Questions

#### Chapter 6 introduced skos:exactMatch. Can you compare/contrast it with owl:sameAs?

#### Using Protege

* What does "Subclass Of (Anonymous Ancestor)" is? and means?
* Does Ancestor refers to upper classes in the rdfs sense?
* This field is introduced by protege to help us? We don't usually assert anything there?
* What is the concept of Ancestor in Protege? Which triples does it refer to?
* I use to be able to add some language to an xsd:string of an rdfs:label but the option is not available anymore. Am I missing something?

#### `owl:someValuesFrom` and `owl:allValuesFrom` (Mike D.)

* Can you make any inferences based on `owl:someValuesFrom` ? Or is `owl:someValuesFrom` mostly for informational purposes to someone reading the model?
* What are the differences between using `[ a owl:Restriction ; owl:onProperty :y ; owl:allValuesFrom :X ]`, versus asserting `:y rdfs:range :X` ? Is there no difference in this simple case, but there might be if the model requires more complexity?


### Vegetarian

On page 338, why is Vegetarian defined using subClassOf instead of equivalentClass? Does this imply there are entities who only eat vegetarian food who aren't vegetarians?

### WOL

What is the story on OWL and not WOL, and is there really a Winnie the Pooh connection?

### More vegetarians

I see examples in the chapter where the owl:Restriction is used either with rdfs:subClassOf (Vegetarian example on pg. 338) or with owl:equivalentClass (HighPriorityItem on pg. 335). They seem to do the same thing: populate a class with instances that meet the criteria of the restriction. Is that right? If so, in what circumstances would you use the owl restriction construct as a subclass and when would you use it with an equivalent class? Thanks!
--Nick Houlahan


## Meeting Minutes
