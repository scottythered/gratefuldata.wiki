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

>a subject denoting "the sky"
>a predicate denoting "has"
>and an object denoting "the color blue"

The Simple Knowledge Organization System (SKOS) is an RDF vocabulary for representing semi-formal Knowledge Organization Systems (KOSs), such as thesauri, taxonomies, classification schemes and subject heading lists. SKOS was designed to provide a low-cost migration path for porting existing information to the Semantic Web. It can be used on its own, or in combination with more-formal (ie, more complicated) hierarchical languages such as the Web Ontology Language (OWL).

The aim of SKOS is not to replace original conceptual vocabularies in their initial context of use, but to allow them to be ported to a shared space, enabling wider reuse and better interoperability. 

There are numerous real-world examples of SKOS being used in (almost exactly) the same way as we would likely use it. The best example is the Library of Congress’s Linked Data Vocabularies, which deploys the LC AUthorities data in SKOS and MADS (Metadata Authority Description Schema) instances; other examples include the New York Times Open Data, which makes its news vocabularies (People, Organizations, Locations, Subjects) available exclusively in HTML and SKOS, as well as UNESCO’s multilingual thesaurus and the NASA Authorized Thesaurus, with over 18,400 subject terms, available as RDF/SKOS.

The fundamental element of the SKOS vocabulary is the concept. Concepts are the units of thought—ideas, meanings, or (categories of) objects and events—which underlie many knowledge organization systems. As such, concepts exist in the mind as abstract entities which are independent of the terms used to label them. SKOS introduces the class skos:Concept, which allows us to assert that a given resource is a concept. This is done by (1) creating (or re-using) a URI to uniquely identify the concept, and (2) asserting in RDF that the resource identified by this URI is a skos:Concept. (Implementors are encouraged to use HTTP URIs when minting concept URIs since they are resolvable to representations that can be accessed using standard Web technologies.)

The first characterizations of concepts are the expressions that are used to refer to them in natural language: their labels. SKOS provides three properties to attach labels to conceptual resources: skos:prefLabel, skos:altLabel and skos:hiddenLabel. Each property implies a specific status for the label it introduces, ranging from a strong, univocal denotation relationship, to a string to aid in lookup. These properties are formally defined as being pairwise disjoint. This means, for example, that it is an error if a concept has a same literal both as its preferred label and as an alternative label.

The skos:prefLabel property makes it possible to assign a preferred label to a resource. RDF plain literals are formally defined as character strings with optional language tags; SKOS thereby enables a simple form of multilingual labeling. This is done by using the language tag of a lexical label to restrict its scope to a particular language. Note that the notion of preferred label implies that a resource can only have one such label per language tag.

Example:
<skos:prefLabel xml:lang="fr">Hydrobiologie</skos:prefLabel>
<skos:prefLabel xml:lang="en">Hydrobiology</skos:prefLabel>
<skos:prefLabel xml:lang="es">Hidrobiología</skos:prefLabel>

The skos:altLabel property makes it possible to assign an alternative label to a concept. This is especially helpful when assigning labels beyond the one that is preferred for the concept, for instance when synonyms (or different versions of names) need to be represented. Note that representation of synonyms for preferred labels is not the only use for skos:altLabel -- near-synonyms, abbreviations and acronyms can be represented the same way.

A hidden lexical label, represented by means of the skos:hiddenLabel property, is where a KOS designer would like that character string to be accessible to applications performing text-based indexing and search operations, but would not like that label to be visible otherwise. Hidden labels may be used to include misspelled variants of other lexical labels.

In KOSs, semantic relations play a crucial role for defining concepts. The meaning of a concept is defined not just by the natural-language words in its labels but also by its links to other concepts in the vocabulary. Mirroring the fundamental categories of relations that are used in vocabularies such as thesauri, SKOS supplies three standard properties:

skos:broader and skos:narrower enable the representation of hierarchical links, such as the relationship between one genre and its more specific species, or, depending on interpretations, the relationship between one whole and its parts;
skos:related enables the representation of associative (non-hierarchical) links, such as the relationship between one type of event and a category of entities which typically participate in it. Another use for skos:related is between two categories where neither is more general or more specific. Note that skos:related enables the representation of associative (non-hierarchical) links, which can also be used to represent part-whole links that are not meant as hierarchical relationships. Also note that the skos:related property is symmetric -- in OWL terms, symmetric properties hold that if the pair (x,y) is an instance of P, then the pair (y,x) is also an instance of P.

Semantic relationships are crucial to the definition of concepts, as many KOS guidelines emphasize it. However, next to these structured characterizations, concepts sometimes have to be further defined using human-readable ("informal") documentation, such as scope notes or definitions:

skos:scopeNote supplies some, possibly partial, information about the intended meaning of a concept, especially as an indication of how the use of a concept is limited in indexing practice.
skos:definition supplies a complete explanation of the intended meaning of a concept.
skos:example supplies an example of the use of a concept.
skos:historyNote describes significant changes to the meaning or the form of a concept.
skos:editorialNote supplies information that is an aid to administrative housekeeping, such as reminders of editorial work still to be done, or warnings in the event that future editorial changes might be made.
skos:changeNote documents fine-grained changes to a concept, for the purposes of administration and maintenance.
SKOS in RDF/XML and URIs
As mentioned earlier, Refine’s reconciliation function was actually designed to match local data to external, linked data, so that URIs (uniform resource identifiers) could be pulled out and added to the local data. URIs represent the “linked” part of Linked Data -- the most common form of a URI is a URL (a regular web link), and together, the URL-as-URI identifies a concept and provides a way that it can be looked up. By pulling URIs out of this process and adding it, Refine is adding an extra dimension to what was once static data.

It’s important to note here that we are using the reconciliation process in an almost completely different way. Our intention is not to match our data to get URIs -- we already know our data, and we know that no URIs exist for them (so there is no point to look for them). Instead, we are hoping to use the reconciliation process to automatically match our data to known headings, and change those that are incorrectly formatted. For this purpose, our URIs (seemingly) do not matter, and could just as easily be fake -- but more on that later.

Since we have no linked data out on the net to match against, we’re instead opting to put our SKOS data in the form of an RDF (resource description framework) file. Simply put, RDF is a way to conceptually describe information by making statements about relationships between resources. The reason we’re using an RDF file is out of necessity; not too long ago, a group of developers created an RDF extension for Refine, which will allow us to reconcile our data against a locally-created RDF file, instead of our nonexistent linked data.

Our chosen serialization (or the particular way we’ve chosen to transcribe/translate the relationships) of our SKOS data is RDF/XML, which is just a way of saying we translated our RDF and SKOS concepts into an XML language. Like a lot of languages, there are multiple, perfectly acceptable ways to say the same thing in SKOS-flavored RDF/XML. Take, for example, this element that was generated by the OMR:

<skos:Concept rdf:about="http://sandbox.metadataregistry.org/uri/TV/1004" xml:lang="en">
<skos:inScheme rdf:resource="http://sandbox.metadataregistry.org/uri/TV"/>
<reg:status rdf:resource="http://metadataregistry.org/uri/RegStatus/1001"/>
<reg:identifier rdf:resource="4624"/>
      <skos:prefLabel xml:lang="en">Anderson, Ralph, Jr., 1923-1990</skos:prefLabel>
</skos:Concept>

And here’s an example from LC:

<rdf:Description rdf:about="http://id.loc.gov/authorities/names/n00021130">
<rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept" />
<skos:prefLabel xml:lang="en">Carlson, Gary</skos:prefLabel>
<skos:exactMatch rdf:resource="http://viaf.org/viaf/sourceID/LC%7Cn+00021130#skos:Concept" />
<skos:inScheme rdf:resource="http://id.loc.gov/authorities/names" />
</rdf:Description>

Note the major difference between the two: the OMR element is couched in a skos:Concept statement, while the LC element lives in rdf:Description. Instead of a SKOS concept, the LC example references the Concept by way of a rdf:type statement. However, all said and done, either of these statements work as RDF/XML.