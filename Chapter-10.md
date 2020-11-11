## Questions

- Matthias Sesboüé:
  - About OGP, once you described the page content using OGP vocabulary, how do you make sure Facebook will be aware of it? In the case of Schema.org and a search engine, it makes more sense to me since when the engine provides your page as a search result, it simply goes through the content of it and derives the snippets. But in the case of Facebook, does it actually have a robot crawling the web, as Google have?
  - (Reminder) Can you make a reminder and elaborate on the subject of the "sub-properties of transitive properties" pattern? The non-transitive property is defined as a sub-property of the transitive one. Therefore, if we use the non-transitive property, then the transitive property will be inferred. I thought the point was to have the choice between the transitive and the non-transitive one. I am missing something there.

#### Inference vs. Validation when specifying domains and ranges
We have seen how `rdfs:domain` and `rdfs:range` assertions indicate that a subject/object must *always* be a member of a certain class (or intersection of classes).

On the other hand, there is `schema:domainIncludes` and `schema:rangeIncludes`, but these are more informal and we cannot perform inferencing as a result.

What about the case where there is a **fixed and finite set of classes** to which the subject/object must belong to at least one, but not necessarily all? Is this better handled by SHACL, since the problem being solved in this scenario (ensuring a subject/object class is among a given list of classes) is primarily a matter of RDF validation rather than RDF inference?

I am having a problem understanding how use of RDFS Range defers from schema: rangeIncludes. I am guessing that use of rdfs:range works across multiple ontology domains where schema:rangeIcludes works within a single ontology domain.

Second unrelated question: We have discussed using Construct to build triples through inference which facilitates identifying relationships that have not been stated explicitly. How do someone then extract the related data they are looking?

Does someone run a Select query at the end of the Construct statement. I think my question has to do with data persistence and my relational db experience and inexperience with semantic data capability.

#### Linkrot?
What happened to https://www.data.gov/semantic/? At least there are RDF datasets available (https://catalog.data.gov/dataset?res_format=RDF), but would be great to be able to access a SPARQL endpoint... (Side note: is this why the datasets at https://logd.tw.rpi.edu/ are returning Bad Request errors?) 

This goes back to a broader question on URI persistence and reliability on the semantic web. In your opinion is this a technological issue, a societal issue, or some other combination of factors? (URI persistence was a discussion at last week's ISWC, in the context of the many datasets registered on the Linked Open Data Cloud that are no longer accessible.)


## Meeting Minutes
