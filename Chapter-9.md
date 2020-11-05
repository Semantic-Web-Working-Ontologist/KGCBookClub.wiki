## Questions

- When beginning to model, do you start with the tiny details or the big picture? (Teodora Petkova)
How, in general, do we search for ontologies and different parts of them? (Nick Houlahan)

## Meeting Minutes

### Comments

- Dean Allemang
  - The power of standards comes into play when you want to use various technologies to work with the same models (interoperability!)
  - E.g. Teodora Petkova used [Protege while](https://protege.stanford.edu/) Dean Allemang uses [TopBraid Composer](https://www.topquadrant.com/products/topbraid-composer/)

### Exercise notes

- Suggested to comment and define your model as much as possible
- Carl Sagan describes a fact as something that is observable, while a theory provides the explanation for what is observed
- [PoolParty](https://www.poolparty.biz/) has a very specific solution to the problem of running Machine Learning over a Semantic Model
- We need a dataset for Ontologies
  - Dean Allemang proposed a name for this, called Ozone (O3), but it's a protected project
  - EDM Council is also working on something like this
        
### When beginning to model, do you start with the tiny details or the big picture?

- Rather look at different models that describe the phenomenon you're interested in and find commonality + mediate variability between them as you build your own model
- In practice, you generally have to work both top-down (using other models) and bottom-up from real-world 

### How, in general, do we search for ontologies and different parts of them?

- Fabien Gandon:
  - Hello, my first reflex when I am looking for an ontology to use, reuse, extend, etc. or just to see if a concept is covered somewhere in an ontology is to use the Linked Open Vocabularies (LOV) portal https://lov.linkeddata.es/dataset/lov/
  - [Linked Open Vocabularies](https://lov.linkeddata.es/dataset/lov/vocabs)
  - For instance, if I want to know if the notion of Artist is covered in a vocabulary somewhere I run a search on the term "Artist" https://lov.linkeddata.es/dataset/lov/terms?q=Artist and not surprisingly the top result is from the music ontology and then I can check how detailed, formal, alive, maintained, etc. is the ontology to decide whether or not to reuse it  https://lov.linkeddata.es/dataset/lov/vocabs/mo
- Andy Fitzgerald:
  - Thank you, Fabien Gandon. The “Comments” section in that example (https://lov.linkeddata.es/dataset/lov/vocabs/mo) is an interesting window into ontology lifecycle and evolution: dates when it was upgraded, checked in an Annual Review, migrated to GitHub. The GitHub pull request log also has an interesting example of collaboration in action: https://github.com/motools/musicontology/pull/11
- Teodora Petkova:
  - Fabien Gandon it does help a lot. Thank you for the tips. I searched for Dialogue. And there are some results, although only as RDFS comments.
- Fabien Gandon:
  - Teodora Petkova Like with any search engine you may also want to test variations around your main search theme for instance if it is about Dialogue as in Dialogic structures there has been work on related topics such as Argumentative structures e.g. https://link.springer.com/chapter/10.1007/11431053_17
- Teodora Petkova:  
  - in the case of the Dialogue I am looking for it is under the Buberian I-Thou notion, and it is a meaning-making, sense-making process, and also a way for proprioception ( D.Bohm)
- Fabien Gandon:
  - Teodora Petkova I just went to one of RDF model I wrote to represent and align argumentative ontologies and extracted these namespaces as an example of ontologies on argument representations:
    - @prefix aif: <http://www.arg.dundee.ac.uk/aif#> . #AIF
    - @prefix dil: <http://diligentarguont.ontoware.org/2005/10/arguonto#> . #DILIGENT
    - @prefix amo: <http://www.essepuntato.it/2011/02/argumentmodel/> . #Toulmin
    - @prefix ibis: <https://privatealpha.com/ontology/ibis/1#> . #IBIS
    - @prefix sioca: <http://rdfs.org/sioc/argument> . #SIOC Argumentation ontology
  - Your mention of the Buberian I-Thou notion makes me think of the work of Sowa and especially when he speaks about the semiotic of Pierce http://www.jfsowa.com/ontology/ontometa.htm
  - In the Multi-agent domain they also have the notion of BDI Agent (i.e. agents with Beliefs, Desire and Intentions) and some approaches have ontologies to represent this and the communications between BDI agents that can be human of software agents.
  - From the other end of the spectrum, you also have ontologies that make the link between natural language and RDF structures e.g. https://www.w3.org/TR/annotation-vocab/
  - From a completely different angle you can look at the social aspect of interactions as in the SIOC ontology: https://www.w3.org/Submission/sioc-spec/

### how can we join the open EDM working group on ontologies of ontologies?

- On another topic, the EDMC Cloud Data Management Capability Workgroup webpage is https://edmcouncil.org/page/CDMC
- There's a link to request more info; that's where you'll figure out how to view the outputs of the meetings, and find out how to participate in the sessions https://edmcouncil.org/page/CDMC

### books
    - [Ontology Engineering (Synthesis Lectures on the Semantic Web: Theory and Technology) 