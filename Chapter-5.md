## Questions

### Can you give us some examples of how content negotiation might be used alongside publishing linked data in an HTML document (as JSON-LD in  a document `head` or RDFa)?

This chapter does a great job of helping me understand human vs. machine readable data, but I'm still having a hard time getting my head around how different types of linked data (such as negotiated content vs. HTML metadata) might be consumed by other applications--which, I imagine, would influence which approach I would choose. 

Related question: Is it generally assumed (or a best practice) that a server negotiated data source will be an active SPARQL endpoint, or are these just as likely to be downloadable RDF files? For example, dbpedia.org/resource/Paris is "explorable" here:[http://en.lodlive.it/?http://dbpedia.org/resource/Paris](http://en.lodlive.it/?http://dbpedia.org/resource/Paris), gives me an RDF file here: [http://dbpedia.org/data/Paris](http://dbpedia.org/data/Paris), and a human readable page here: [http://dbpedia.org/page/Paris](http://dbpedia.org/page/Paris). I think I understand the dbpedia.org/resource/Paris uses content negotiation as explained on page 98, but if I put [http://dbpedia.org/data/Paris](http://en.lodlive.it/?http://dbpedia.org/data/Paris) in LOD live, I end up with an endpoint error. (Andy Fitzgerald)

## Meeting Minutes
