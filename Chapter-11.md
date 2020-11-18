## Questions

- Matthias Sesboüé:
  - 11.3 Managing SKOS concept schemas (first recommended practice): Can you give some examples of what you mean by a "work process"?

* Could you please elaborate on `rdfs:subPropertyOf propagates triples from the subproperty to the superproperty.` written on page 306 ?
  (note: see p. 204)

* How is `is in mapping relation with `different from `is in semantic relation with`? Why did we need both and couldn't do with just one?

* SKOS Integrity: `if two concepts are related, one cannot have the other as a broader term`, in general this explanation makes sense. My question here is, say we mention that cars and automobiles are related concept, but automobiles is also a broader concept than cars. For sure we could say that cars are subclassOf automobiles, but it dosent stop us from saying that they are both related concepts as someone could refer cars as automobile also. SO why this rule, how this helps and when should this be violated? Also, could you please provide as example of where this rule could provide an interesting outcome?    (see https://www.w3.org/TR/2009/REC-skos-reference-20090818/#L2422)  (glyphosate, agrichemical, herbicide/pesticide)

* Property Inheritance: In the diagram on p. 308 (and the preceding description on 307), we have an explanation of sub-property relationships and inheritance. If I'm reading this right, "hasBroader" is a subproperty of "hasBroaderTransitive" ... but it does not inherit the transitivity of its larger category. Does inheritance (in general) work differently for transitivity (or properties) than it does for classes?  Or is this a case simply a case where "hasBroaderTransitive" includes transitive and intransitive properties, whereas (semantically) "hasBroader" is a narrower definition? (In this latter case, I'm imagining the underlying semantics as hasBroaderIntransitive as a subproperty of hasBroader — is this the same, and I'm just getting tripped up over the labels?) - Andy F

* Converting OWL to SKOS: On page 316 there is reference of converting FIBO from OWL to SKOS. This seems really interesting. What motivates such a conversion? What's gained and what's lost in terms of the semantics? And is there any risk of getting the semantics wrong in the SKOS version if certain things (e.g. class expressions, owl restrictions, etc.) are unavailable?  (https://github.com/nphoulah)

## Meeting Minutes
