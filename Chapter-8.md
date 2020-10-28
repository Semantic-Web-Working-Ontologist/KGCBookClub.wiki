## Questions

How is RDF used in an undisciplined way? [ref. p. 201 paragraph 6]

Can we use the model of understanding the world taxonomy (biology) uses in order to understand the relationships between RDF type -> class ->property that is:  species->genus->family.

How is RDFs different from ontology, from vocabulary (and re: content strategy from taxonomy).

Can I model a theory (or a hypothesis) with RDFS or I better wait for a chapter where bidirectional is shown. [disclaimer: not that I can do it, but still dreaming :)]

(Teodora Petkova)



I don't see where the triples for rank (Captain , Commander, etc) as subClassof Officer are needed to determine that the Commanders have the rank of Captain. The triple ship:hasCommander rdfs:range ship:Captain establishes that the commanders of the 4 listed ships are Captains.

hasCommander in the real Navy would have a range of several ranks. The use of the property term hasCommander is confusing with rank of Commander. A better property term might be hasCommandingOfficer.

(bob)

## Meeting Minutes
