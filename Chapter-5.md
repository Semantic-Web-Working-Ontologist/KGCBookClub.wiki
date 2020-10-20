## Questions

### Can you give us some examples of how content negotiation might be used alongside publishing linked data in an HTML document (as JSON-LD in  a document `head` or RDFa)?

This chapter does a great job of helping me understand human vs. machine readable data, but I'm still having a hard time getting my head around how different types of linked data (such as negotiated content vs. HTML metadata) might be consumed by other applications--which, I imagine, would influence which approach I would choose. 

Related question: Is it generally assumed (or a best practice) that a server negotiated data source will be an active SPARQL endpoint, or are these just as likely to be downloadable RDF files? For example, dbpedia.org/resource/Paris is "explorable" here:[http://en.lodlive.it/?http://dbpedia.org/resource/Paris](http://en.lodlive.it/?http://dbpedia.org/resource/Paris), gives me an RDF file here: [http://dbpedia.org/data/Paris](http://dbpedia.org/data/Paris), and a human readable page here: [http://dbpedia.org/page/Paris](http://dbpedia.org/page/Paris). I think I understand the dbpedia.org/resource/Paris uses content negotiation as explained on page 98, but if I put [http://dbpedia.org/data/Paris](http://en.lodlive.it/?http://dbpedia.org/data/Paris) in LOD live, I end up with an endpoint error. (Andy Fitzgerald)

## Can you write your way towards the Giant Global Graph?

First, praise for Fabien for such great distillations and word choices: the cat example, the “mysterious” word (re: CURIEs) and the datatouille metaphor.) The chapter is not only informative but inspiring in some hard to deconstruct right away way :) So, thank you for this.

And now my questions:

### Head-in-the-LOD-cloud questions

1. Can you write your way towards the Giant Global Graph? [Or: Writing about the http://cat]

I know this might sound radical at first, yet it is about a way of writing on the Web that if applied would mean texts as graphs from the very conception and texts with Wikidata boxes, without the need to semantically annotate them, but rather from the very beginning write them with the proper naming in mind. 

That is if I create content (excuse me for this word :)) about Mytsie, my first thing is not content strategy, nor SEO, neither it is what domain name to choose. It is rather to think about how to create stable URIs and second to understand how Mytsie relates to the other world (that is the world of other URIs, preferably in the Linked data spirit of reusing other data) 

2. How can we better communicate the need for Linked Data to digital content professionals (people who do strategies, who write content etc)?

(Everybody is welcome to add thoughts to this Long Live the URI Manifesto :))

- my first guess is naming

I have been thinking through data and text for a long time. And now I realized this is not about data first, data-driven etc. It is about naming! The communicative aspect of pointing (not with finger) but using a URI, making sure both a human and a machine sees what you are talking about. 

- other ideas:

### More down-to-earth questions

3. How do we choose which URIs to include in our dataset [i.e. there are several URIs for one and the same thing, on what factors do we decide which one to include in our dataset]?
4. Is there an analogue in the physical world, that is the not so abstracted world vs. cyberspace, where we have I. a name for the thing and II. a name for the description of the thing. Is it like I. The bag of chips and its contents (words) and II. the chips inside or is it like I. the cake II. a label with ingredients next to it. [ref. p. 102]


## Meeting Minutes

### Can you give us some examples of how content negotiation might be used alongside publishing linked data in an HTML document (as JSON-LD in a document `head` or RDFa)?

* The plugin Xoperator (I am not sure of the name) enhances the user experience, interpreting the web page as a data source alongside the human-readable page. It extracts RDFa pieces of information and makes it available to the human.
  * Linked data allows us to navigate the web without ever clicking a hyperlink
  * Additionally allows outside services to engage with the data on the page, since it is machine-readable (in, say, RDFa or JSON-LD format), without the services ever being specified by the data creator
* You can also extract data from some JSON API that does not provide any JSON-LD data, such as the LinkedIn one for instance, and create a mapping to build JSON-LD data so you now have a JSON-LD API.
* There are a lot of tools translate between the various RDF formats that you can then use to get the format you like.

* Content Negotiation determines what type of content format should be served, depending on who is making the request (i.e. machine or human)
  * For example, a human would need HTML as opposed to RDFa or JSON-LD or Turtle format (which a machine/server would more likely need)
* Use [`curl` tool](https://fr.wikipedia.org/wiki/CURL) to control the content negotiation yourself (since the browser does not let you chose usually)

From Fabien Gandon:

* an example of the same piece of information in different formats:
  * http://www.wikidata.org/entity/Q23014205
  * http://www.wikidata.org/entity/Q23014205.json
  * http://www.wikidata.org/entity/Q23014205.rdf
  * http://www.wikidata.org/entity/Q23014205.ttl
  * http://www.wikidata.org/entity/Q23014205.nt
* Play with CURL on your machine and check the content of the output-file.txt at every step:
  * `curl -o ouput-file.txt -L -H "Accept: text/html" http://dbpedia.org/resource/Paris`
  * `curl -o ouput-file.txt -L -H "Accept: text/turtle" http://dbpedia.org/resource/Paris`
  * `curl -o ouput-file.txt -L -H "Accept: application/rdf+xml" http://dbpedia.org/resource/Paris`
  * `curl -o ouput-file.txt -L -H "Accept: application/json" http://dbpedia.org/resource/Paris`
  * `curl -o ouput-file.txt -L -H "Accept: application/ld+json" http://dbpedia.org/resource/Paris`
* Witness the content negociation and redirection in action:
  * `curl -o ouput-file.txt -v http://dbpedia.org/data/Paris`

### How do we choose which URIs to include in our dataset [i.e. there are several URIs for one and the same thing, on what factors do we decide which one to include in our dataset]?

* URI is the cornerstone of the web architecture
* You don't necessarily have to choose between different URIs for the same resource. You can use the `owl:sameAs` predicate for instance to specify multiple URIs are referring to the same resource.
* If you want to choose between multiple URIs for the same resource, choose the one for which the dereferencing process works

### Is there an analog in the physical world, that is the not so abstracted world vs. cyberspace, where we have I. a name for the thing and II. a name for the description of the thing. Is it like I. The bag of chips and its contents (words) and II. the chips inside or is it like I. the cake II. a label with ingredients next to it. [ref. p. 102]

* Fabien Gandon has a great chocolate analogy to understand RDF. "If you understand chocolate, you understand RDF"

### Extract links and resources from Fabien Gandon



            - #tosearch
                - [[Content Negotiation]]
        - [[OWL]] has a predicate called [[Linkset]] that allows you to assert that two [[URI]]s are talking about the same resource, even if they're not pointing to the same resource
            - This allows other people or machines to later annotate your dataset for completion
                - There is even an entire domain within the [[Semantic Web]] that focuses on this
            - Allows people to better utilize [[Follow Your Nose]]
        - [[Linked Open Data Cloud]] is only a very small subset of all the [[Linked Open Dataset]]s
            - Specifically, only the ones that have published with 5-star ratings
            - #tools
                - [[Linked Open Data Cloud]]
                    - https://lod-cloud.net/
    - #keyq
        - What role could the  [[SOLID Protocol]] and [[Solid Ecosystem]] play in the ecosystem of [[Linked Data]]?
    - #tools
        - [[Google Knowledge Graph]] Search API
            - https://developers.google.com/knowledge-graph
        - [[DBPedia Spotlight]]
            - Uses [[Natural Language Processsing]] (specifically [[Named-Entity Recognition]]) to extract [[Linked Data]], linked to [[DBPedia]] itself, from any text
            - https://www.dbpedia-spotlight.org/
    - #tosearch
        - Web Futures Manifesto by [[Web Science Trust]]
        - [[Yandex]]
        - [[COOL URI]]