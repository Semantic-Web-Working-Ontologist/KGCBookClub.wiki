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

There was a request to assign a homework around modeling a scientific theory.   Let's give this a try. 

Here is a pretty concise description of the Scientific Method, including Facts, Hypotheses and Theories. It doesn't mention Experiments and barely mentions Observations, but it's a start. https://www.livescience.com/21491-what-is-a-scientific-theory-definition-of-theory.html

As you read this, you'll see bits of many of the things we talked about; temporality and change (in the way they describe it here, a "theory starts out as a hypothesis".  How do we model that?), examples vs classes (Newton's theory of Gravity and Darwin's theory of Evolution vs. the general notion (i.e., Class) of Theory).    We can have the exercise in various levels of detail, starting from the most superficial:

1. Determine the classes of interest for your description of Scientific theory (including at least the three basics of this presentation, i.e., Theory, Hypothesis and Fact).  Determine some relationships between them, and add in any other classes you need to explain these relationships.  Using theories of Gravity and Evolution by Natural Selection, create individual members of these classes, and link them in a way that the ontology suggests. 

1. Do some research beyond this article to find compatible treatments of other concepts in the Scientific Method, e.g., Experiment, Measurement/Observation, Experimental Design, Control variables, repeatability,  etc.  Take this as far as you like.  Elaborate your examples as well. 

1. Bring in the dynamic or temporal aspect; what does it mean for a hypothesis to "become" a theory?  You might model this as two different individuals, and link them by an event of "confirmation" whereby the hypothesis becomes a theory, or use the temporal aspects of (an imagined) database, and have the same individual start off as a hypothesis and change to being a theory, or whatever else you can think of.  Can you model the process by which a hypothesis was promoted? (experiment, measurement, review, repeat experiment, accept)? 

To present your answer, you can either build a picture in, say, PowerPoint, or if you are feeling ambitious, create (using a text editor or an ontology editor like [Protege](https://protege.stanford.edu/)) an RDF file using one of the serializations from Chapter 3, and we can review it.  

We'll carry on the homework discussion in slack. 