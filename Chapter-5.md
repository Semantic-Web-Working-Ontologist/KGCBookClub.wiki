## Questions

### Can you give us some examples of how content negotiation might be used alongside publishing linked data in an HTML document (as JSON-LD in a document `head` or RDFa)?

This chapter does a great job of helping me understand human vs. machine-readable data, but I'm still having a hard time getting my head around how different types of linked data (such as negotiated content vs. HTML metadata) might be consumed by other applications--which, I imagine, would influence which approach I would choose. 

Related question: Is it generally assumed (or a best practice) that a server negotiated data source will be an active SPARQL endpoint or are these just as likely to be downloadable RDF files? For example, dbpedia.org/resource/Paris is "explorable" here:[http://en.lodlive.it/?http://dbpedia.org/resource/Paris](http://en.lodlive.it/?http://dbpedia.org/resource/Paris), gives me an RDF file here: [http://dbpedia.org/data/Paris](http://dbpedia.org/data/Paris), and a human-readable page here: [http://dbpedia.org/page/Paris](http://dbpedia.org/page/Paris). I think I understand the dbpedia.org/resource/Paris uses content negotiation as explained on page 98, but if I put [http://dbpedia.org/data/Paris](http://en.lodlive.it/?http://dbpedia.org/data/Paris) in LOD live, I end up with an endpoint error. (Andy Fitzgerald)

## Can you write your way towards the Giant Global Graph?

First, praise for Fabien for such great distillations and word choices: the cat example, the “mysterious” word (re: CURIEs), and the datatouille metaphor.) The chapter is not only informative but inspiring in some hard to deconstruct right away way :) So, thank you for this.

And now my questions:

### Head-in-the-LOD-cloud questions

1. Can you write your way towards the Giant Global Graph? [Or: Writing about the http://cat]

I know this might sound radical at first, yet it is about a way of writing on the Web that if applied would mean texts as graphs from the very conception and texts with Wikidata boxes, without the need to semantically annotate them, but rather from the very beginning write them with the proper naming in mind. 

That is if I create content (excuse me for this word :)) about Mytsie, my first thing is not a content strategy, nor SEO, neither it is what domain name to choose. It is rather to think about how to create stable URIs and second to understand how Mytsie relates to the other world (that is the world of other URIs, preferably in the Linked data spirit of reusing other data) 

2. How can we better communicate the need for Linked Data to digital content professionals (people who do strategies, who write content etc)?

(Everybody is welcome to add thoughts to this Long Live the URI Manifesto :))

- my first guess is naming

I have been thinking through data and text for a long time. And now I realized this is not about data first, data-driven, etc. It is about naming! The communicative aspect of pointing (not with a finger) but using a URI, making sure both a human and a machine see what you are talking about. 

- other ideas:

### More down-to-earth questions

3. How do we choose which URIs to include in our dataset [i.e. there are several URIs for one and the same thing, on what factors do we decide which one to include in our dataset]?
4. Is there an analog in the physical world, that is the not so abstracted world vs. cyberspace, where we have I. a name for the thing and II. a name for the description of the thing. Is it like I. The bag of chips and its contents (words) and II. the chips inside or are it like I. the cake II. a label with ingredients next to it. [ref. p. 102]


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

The pointers of today:

* DBpedia Spotlight https://www.dbpedia-spotlight.org/demo/
* LOD Live on Paris http://en.lodlive.it/?http://fr.dbpedia.org/resource/Paris
* Cool URIs https://www.w3.org/TR/cooluris/#cooluris
* The owl:sameAs relation to declaring that two URIs identify the same resource https://www.w3.org/TR/2012/REC-owl2-syntax-20121211/#Individual_Equality
* A diagram fo the LOD Cloud http://lod-cloud.net/
* The RDF Translator: http://rdf-translator.appspot.com/
* RDF descriptions of... RDF sources using VoID ontology and available at a SPARQL endpoint http://void.rkbexplorer.com/sparql/
* Web Futures: Inclusive, Intelligent, Sustainable. The 2020 Manifesto for Web Science https://www.webscience.org/2020/07/09/the-2020-manifesto-for-web-science/
* After today's session, if you haven't watched them before, you may want to watch the TED talks of Sir Tim (especially the 2009 and 2010 ones): https://www.ted.com/speakers/tim_berners_lee?language=en

## Discussion that followed (Slack KGC community)

### How can we better communicate the need for Linked Data to digital content professionals (people who do strategies, who write content etc)? _Jereme Mongeon_

* _Teodora Petkova_:
  * Yes, me too. I would be happy if we can collaboratively, or separately work on this idea. I think what Fabien said, actually showed, was partly the answer. The idea of taking the Web (and its contents) being hypertext. (I refer to the first demo)
* _Jereme Mongeon_:
  * FWIW — I’ve been learning about and messing around with different semantic web and LOD technologies for about a decade, and never in that time have I ever recommended that one of my clients implement anything in this area (except for apply Schema.org markup and Open Graph tags to their webpages). There’s a core problem around time & cost and their relation to incentives & outcomes.
* _Ellie Young_:
  * yes, it's a sticky issue to solve -- long term benefits but short-term costs. I wonder how this could be redesigned (if possible)
* _Teodora Petkova_:
  * @Jereme Mongeon looking forward to reading you. And I understand about Li led Data and the so-called maturity of the tech and tools, and also there is this organizational (and mindset ) change. But I never get tired of talking to anyone about the benefits. Even if that does not translate into actions, these are important search-change ripples. And the more we talk, the more chances we will see this happening.
* _Andy Fitzgerald_:
  * @Jereme Mongeon — As a consultant, I often find myself in the same spot, regarding recommending anything beyond Schema.org/OG — and even then it can be a hard sell to justify anything beyond the surface level. One thing I think has changed in the last couple of years is the increasing prevalence of voice interactions. These are less convincing for organizations that only have increased page views in mind, but if their goal is to get information out (like, say, a healthcare organization or state benefits office), I think the argument is stronger.
  * Either way, I’d also love to see what you come up with. If it tempts at all, I put together and published some thoughts on linked data and voice early last year that I suspect are probably still relevant: https://alistapart.com/article/conversations-with-robots/
  * Another thought on the use of linked data beyond just SEO: Over lunch, I started playing with [Extruct](https://github.com/scrapinghub/extruct) [Extruct](https://github.com/scrapinghub/extruct); it’s a tool for extracting linked data from web pages, and it turns out that this is surprisingly easy to do. You can run this on the command line if you're so inclined (there’s no CLI install needed, just pip install [Extruct](https://github.com/scrapinghub/extruct) made it work on the cl for me).
Running, for example, [Extruct](https://github.com/scrapinghub/extruct)"https://www.knowledgegraph.tech/" --syntaxes JSON-LD returns a pretty rich \@graph object, which, paired with the mapping @Fabien Gandon showed today, could integrate into, say, a conference “roundup” tool (:homme_haussant_les_épaules:) … maybe one that could do a lot more than just list dates?
* _François Scharffe_:
  * We're interested in all things KGC KG related. It would indeed be interesting to see how the website and the KG would play together. I've recently been looking at how we could generate web pages containing markup from the KG, using a JAMStack architecture.
* _Andy Fitzgerald_:
  * I’d love to hear more about that and what you’re looking at.  I’ve been noodling with [Jekyll RDF](https://github.com/AKSW/jekyll-rdf) a bit, though I’m a touch hesitant to get too tied to Ruby. 11ty.dev also seems promising (SSG, all in .js), but it’s new enough one would probably have to wire up the RDF connections in Node.
* _Glenn Clatworthy_:
  * When I managed a public research office, people would call in and say things like, “I was watching Channel 48 maybe five years ago, and there was this program on knitting with a woman wearing a red shirt. Oh, and it was snowing outside. Can you find it for me?” I realized early on that the structure of traditional databases didn’t match the way people’s memories worked, which was closer to what KG defines as nodes and edges. One potential value for content producers is the ability to interrelate their data with a broad federated network of what may seem like peripheral information but may be exactly what the users need.
* _Andy Fitzgerald_:
  * @François Re: the /# URLs … that seems to be the Yoast preference, though I agree, it feels awkward. We didn’t get into slash vs. hash with our chapter this week, but I’d love to hear more about folks’ feelings on how better to do that.

### @Matei asked a very interesting question, and it would be wonderful if you can say a word or two, @Fabien Gandon, about how you see Solid in the world of Linked Data. Thanks. _Teodora Petkova_

* _Fabien Gandon_:
  * I didn't see the question of @Matei but to start answering SOLID is entirely built on top of linked data principles, in fact, it leverages these principles to propose an alternative to data silos of the GAFAM by (re)distributing the data of the users as linked data and supporting decentralized social applications where the users remain the owners of their data and retain full control over them. You can check the list of the Web standards used in this platform to see how central linked data and semantic Web are: https://github.com/solid/solid#standards-used
* _Teodora Petkova_:
  * Thanks, @Fabien Gandon - I have been following Solid for some time now. I think same for @Matei. And when you showed this tool - where you can look up your URI - I entered my Solid WebID :visage_légèrement_souriant: My point is - I know Solid is cool and something that I am working to tell everyone around me about, but what I don't know are ways of presenting its power to people. Something like the Demo you made yesterday. If you have played around with it, I will be curious to learn more. Thanks again! Sending you something: :chocolat_plaquette: in exchange :D
* _Fabien Gandon_:
  * Hi, LOD Live seems to require a SPARQL endpoint indeed (have to check) but using the little visualization tool (Visual RDF) we saw three weeks ago I can see my solid card: http://cltl.nl/visualrdf/?url=https://fabiengandon.solidcommunity.net/profile/card#me
* _Matei Canavra_:
  * Thanks for bringing this back @Teodora Petkova! And thank you for the links and great detail @Fabien Gandon
Indeed I was most curious how SOLID could enable users to fluidly interact with Linked Open Data, or if that's even part of the idea behind the project. I would imagine so since it's built on linked data principles (as you mentioned). But I haven't seen much on the interaction from a user's perspective
For example, I would love an easy way to work with linked open data, directly from my SOLID pod, such that I'm basically an extension of the LOD cloud (with all the permissions, of course)
  * Perhaps that interaction is meant to fall on the hands of the applications
* _Andy Fitzgerald_:
  * Thanks for the note on LOD-Live, @Fabien Gandon. That was the impression I had gotten as well (that in needed a SPARQL endpoint to work). That was what prompted the question of whether endpoints were required/expected … and it sounds like from the other examples we’ve seen that “expected” is maybe not a word we’ll use a lot when exploring data (outside of it being in RDF, of course).
  * For anyone else interested in the different ways data is represented in DBpedia, I plugged some examples of the different ways data is represented into VisualRDF: 
    * [Saint-Malo — Page](http://cltl.nl/visualrdf/?url=http%3A%2F%2Fdbpedia.org%2Fpage%2FSait-Malo)
    * [Saint-Malo — Data](http://cltl.nl/visualrdf/?url=http%3A%2F%2Fdbpedia.org%2Fdata%2FSaint-Malo)
    * [Saint-Malo — Resource](http://cltl.nl/visualrdf/?url=http%3A%2F%2Fdbpedia.org%2Fresource%2FSaint-Malo)
  * (“Paris” was a bit much for the tool, so I went a bit further north)
The “Data” and “Page” views were just what I would have expected (daringly), but the Resource view is a bit of a puzzle. Only births and deaths … and only some of them.
* _Teodora Petkova_:
  * @Andy Fitzgerald thanks for the link to your article! I have read it last year and didn't know that was you :visage_légèrement_souriant: Cool! Here's something I wrote with Wordlift re: robots and text. But it is more of a conceptual thing. https://wordlift.io/blog/en/crafting-texts-age-fragmented-reader-experience/  Your examples are great - the three comparisons in the Visual RDF tool. That's surely another "benefit" to show to people re: content.
* _Andy Fitzgerald_:
  * Thanks for sharing, @Teodora Petkova! That’s a thought-provoking piece. I liked the cross of the Saarinen-esq “Always design a thing by considering it in its next larger context” with the fundamentally communal nature of narrative. That idea that a literary corpus doesn’t exist in a set of texts, but rather in a shared experience is, I suspect, a big part of what makes what we’ve been studying not just a technical exercise, but a cultural one, too (or maybe first — power to the humanities scholars!).
* _Teodora Petkova_:
  * @Andy Fitzgerald sorry for the lag! Can I please steal the "communal nature of narrative" for my thesis :D And you won my heart with the power to humanities. :) Yes, exactly. The reason I want to learn RDFese :) is because I want to be able to understand this language and be able to see what translates, what doesn't, who can speak that language, why, in what environment, how that affects our joint :) semiotic efforts towards a larger understanding of the world and the semiosphere we all inhabit - and all this alien and crazy stuff. :) Thanks for the ping and for reading and looking forward to talk more with you :)