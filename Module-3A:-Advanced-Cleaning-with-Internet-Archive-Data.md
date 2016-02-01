If you've been able to work through the previous two modules, nice work. This module isn't necessary, but is recommended for people who are interested in more advanced data matching and cleaning.

As mentioned earlier, Refine’s reconciliation function was actually designed to match local data to external "linked data", so that URIs (uniform resource identifiers) could be pulled out and added to local data. URIs represent the “linked” part of Linked Data -- the most common form of a URI is a URL. By pulling URIs out of this process and adding it to data, Refine is adding an extra dimension to what was once static data.

But what if we didn't care about enriching data with URIs? What if we just cared about matching values in our data, and using non-matched data to clean up or analyze what's already there?

## The Internet Archive

If you're reading through this because you're a Deadhead, then I don't need to explain the Internet Archive to you. For everyone else, read on.

Created in 2004, the Internet Archive's Live Music Archive host thousands of audience and soundboard recordings of Grateful Dead concerts. The collection is a natural extension of [the band's openness to fans taping shows](http://www.nytimes.com/2015/07/06/arts/music/tapers-at-the-grateful-dead-concerts-spread-the-audio-sacrament.html). And after more than 10 years, the IA has posted 10,409 shows (as of February 2016). Of course, there is significant overlap as many different tapes exist for the same shows -- especially after 1984, the year the Dead officially sanctioned fan-taping in its own section.

And as with the other collections of the Internet Archive, all of the metadata for these shows is searchable and downloadable through either their REST API or their [advanced search page](https://archive.org/advancedsearch.php). In the interest of saving time, I have acquired and downloaded information on 10,401 of the shows in the LMA whose matched the identifier began with 

    gd[year]-[month]-[day]

and whose creator matched *Grateful Dead*. The resulting data (which can be found in the file *IA-Data.csv*) contains the following Internet Archive metadata fields:

    collection
    creator
    date of concert
    description
    identifier
    title
    year of concert

So what is there for us to do with this data? We could upload it and facet on year to find out which years have the highest concentration of uploads... But we could just as easily look at the IA site and tell that as well.

![mod3](https://farm2.staticflickr.com/1451/24759369255_dea5f0150c_z.jpg)

A data collection of this scale calls for something more involved and unique. What if we wanted to match the date values in our IA data to an outside source to see what percentage of known Dead touring dates are represented in the IA thus far?

Before we can do a project like this, we need standardized data first, and some way to match it to our data.

## SKOS & RDF
At this point, we need talk a little bit about SKOS and RDF. Without getting too technical (which is kind of difficult for the topic), [here's what the W3Schools site says about RDF](http://www.w3schools.com/xml/xml_rdf.asp):

>RDF stands for Resource Description Framework. RDF is a framework for describing resources on the web. RDF is designed to be read and understood by computers. RDF is not designed for being displayed to people. RDF is written in XML. RDF is a part of the W3C's Semantic Web Activity. RDF is a W3C Recommendation from 10 February 2004.

At it's most basic level, RDF is a way to express relationships between data, which can be encoded in lots of different ways. A statement in RDF is called a "triple," since it contains a subject, a predicate, and an object in interaction. The [Wikipedia page on RDF](https://en.wikipedia.org/wiki/Resource_Description_Framework) uses the statement "The sky has the color blue" as a way to express an RDF statement. This statement has:

>a subject denoting "the sky", a predicate denoting "has", and an object denoting "the color blue".

The RDF framework is leveraged by using different vocabularies to express relationships. One such vocabulary is [the Simple Knowledge Organization System (SKOS)](https://www.w3.org/TR/skos-primer/), used for representing Knowledge Organization Systems (KOSs) -- thesauri, taxonomies, classification schemes, and lists of discrete data. Its aim is to allow concepts to be ported to a shared space, enabling wider reuse. 

The fundamental element of the SKOS vocabulary is the Concept. Concepts are the units of thought -- ideas, meanings, (categories of) objects, events, etc. -- which underlie many knowledge organization systems. SKOS introduces the class *skos:Concept*, which allows us to assert that a given resource is a concept by (1) finding (or creating) a URI to uniquely identify the concept, and (2) asserting that the resource connected to the URI is a skos:Concept.

### "Wait, What Does Any of That Have to Do With Our Dead Data?"

Good question -- let's wrap it all up together: if we had structured data on Grateful Dead concert dates, we could take that data and convert it to an RDF file, which we could then use in Refine to reconcile against the known concert dates in the Inter Archive data download.

The problem is, while there are many web sites that contain detailed Grateful Dead setlist databases, to my knowledge, none of them are formally structured with unique resource identifiers AND openly available to acquire as a complete data dump (though Setlist.FM does have a complicated REST API search).

Luckily, I had the ear of political science professor and Grateful Dead researcher [Joe Jupille](http://polsci.colorado.edu/faculty-staff/faculty/joseph-jupille). For his own research, Joe has amassed a remarkably detailed database on the significant events of the life of Jerry Garcia. Joe was kind enough to supply me with a partial export of that data that details the date, venue, and address of all known Grateful Dead live performances. (*Thanks, Joe*)

Thanks to Joe's data, we could feasibly create a SKOS-RDF file that will create a known Concept class for each individual concert. Here are the parameters, based on the metadata provided:

- skos:Concept: connected to a "dummy" URI (more about this in a second)
- skos:prefLabel: short for "preferred label", this is what will be matched against the data;  this will be the date of the concert (formatted as YYYY-MM-DD)
- skos:definition: here is where we will "define" the concept -- Venue, address (where available) and territory, written in a human-readable statement.

It's important to note here that we are using Refine's reconciliation process in a completely different way than it was intended. Our intention is not to extract URIs -- we already know that no URIs exist for them, so there is no point to look for them. For this purpose, URIs do not matter -- BUT, they are a part of the RDF schema, and need to be there. So for our purposes, the URIs linked to each concept are totally fake and useless. (This would change if we wanted to populate a publicly available database with unique, permanent URIs for each live performance -- *THEN* the URIs would matter.)

Here is what a single piece of SKOS-encoded data looks like:

    <skos:Concept rdf:about="http://www.fakedomain.com/id/19650505">
        <skos:prefLabel>1965-05-05</skos:prefLabel>
        <skos:scopeNote>Magoo's Pizza Parlor, 635 Santa Cruz Avenue, Menlo Park, CA 94025</skos:scopeNote>
    </skos:Concept>

Using the above template, the entire data file from Joe was encoded as a SKOS-RDF file. This file is available in the ZIP download of this tutorial, named *dead-dates-skos.rdf*. We will need it for the next part of the module.

[Next >](https://github.com/scottythered/gratefuldata/wiki/Module-3B:-Advanced-Cleaning-with-Internet-Archive-Data-(Cont'd))