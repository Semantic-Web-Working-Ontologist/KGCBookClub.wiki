## Questions

### owl:imports

In some models, owl:imports worked, some didn't. 

Does imports just allow one to run inferences, or something more? 

*  there's nothing in the, e.g. RDFS ontology that tells the inferencer anything it doesn't know
*  SKOS, however, has a meta-model (p 308) that tells you a lot about SKOS relations. If you don't import SKOS and you want those inference (e.g. broader transitive), none of that will work if you don't import SKOS. 
*  If you import SKOS, the tool will add the extra classes — and you get those inferences when you run it. 
*  You get a lot more properties as well (e.g. with SKOS).
*  On the other hand, if you import FOAF, then you get a lot. (It's a bit of a kitchen sink —- whereas SKOS is tight and well curated). 
*  TB Composer -- had a limited import; though this is potentially difficult from in inferencing POV.
*  Dean: likes to put imports in wherever he's using something. Both for inference, and for the management of **namespaces**
*  If you don't need the inferences, you don't _need_ to use existing namespaces, but it can be useful to reuse annotation properties (and, in e.g. TB Composer, you can use the autocomplete)
*  Re: reliability: if your import is mission critical, you may want to download & cache, instead of importing. 


## Meeting Minutes
