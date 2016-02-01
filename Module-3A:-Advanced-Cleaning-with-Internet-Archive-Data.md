If you've been able to work through the previous two modules, nice work. This module isn't necessary, but is recommended for people who are interested in more advanced data matching and cleaning. But before we get into it, we need talk a little bit about SKOS-RDF.

## SKOS & RDF
Without getting too technical, [here's what the w3schools site says about RDF](http://www.w3schools.com/xml/xml_rdf.asp):

>RDF stands for Resource Description Framework.
RDF is a framework for describing resources on the web.
RDF is designed to be read and understood by computers.
RDF is not designed for being displayed to people.
RDF is written in XML.
RDF is a part of the W3C's Semantic Web Activity.
RDF is a W3C Recommendation from 10 February 2004.

At it's most basic level, RDF expresses relationships between data, which can be encoded for computers in lots of different ways. The [Wikipedia page on RDF](https://en.wikipedia.org/wiki/Resource_Description_Framework) uses the statement "The sky has the color blue" as a way to express an RDF statement :

>a subject denoting "the sky", a predicate denoting "has", and an object denoting "the color blue"

[The Simple Knowledge Organization System (SKOS)](https://www.w3.org/TR/skos-primer/) is an RDF vocabulary for representing Knowledge Organization Systems (KOSs), such as thesauri, taxonomies, classification schemes and lists of discrete data. Its aim is not to replace original conceptual vocabularies, but to allow them to be ported to a shared space, enabling wider reuse and better interoperability. 

The fundamental element of the SKOS vocabulary is the concept. Concepts are the units of thought -- ideas, meanings, or (categories of) objects and events -- which underlie many knowledge organization systems. As such, concepts exist in the mind as abstract entities which are independent of the terms used to label them. SKOS introduces the class skos:Concept, which allows us to assert that a given resource is a concept. This is done by (1) creating (or re-using) a URI to uniquely identify the concept, and (2) asserting in RDF that the resource identified by this URI is a skos:Concept.

## "So What?"

As mentioned earlier, Refine’s reconciliation function was actually designed to match local data to external "linked data", so that URIs (uniform resource identifiers) could be pulled out and added to local data. URIs represent the “linked” part of Linked Data -- the most common form of a URI is a URL. By pulling URIs out of this process and adding it to data, Refine is adding an extra dimension to what was once static data.



It’s important to note here that we are using the reconciliation process in an almost completely different way. Our intention is not to match our data to get URIs -- we already know our data, and we know that no URIs exist for them (so there is no point to look for them). Instead, we are hoping to use the reconciliation process to automatically match our data to known headings, and change those that are incorrectly formatted. For this purpose, our URIs (seemingly) do not matter, and could just as easily be fake -- but more on that later.

Since we have no linked data out on the net to match against, we’re instead opting to put our SKOS data in the form of an RDF (resource description framework) file. Simply put, RDF is a way to conceptually describe information by making statements about relationships between resources. The reason we’re using an RDF file is out of necessity; not too long ago, a group of developers created an RDF extension for Refine, which will allow us to reconcile our data against a locally-created RDF file, instead of our nonexistent linked data.
