

## Reconciliation

From Refine's [Github wiki](https://github.com/OpenRefine/OpenRefine/wiki/Reconciliation):

>Reconciliation is a semi-automated process of matching text names to database IDs (keys). This is semi-automated because in some cases, machine alone is not sufficient and human judgement is essential. For example, given "Ocean's Eleven" as the name of a film, should it be matched to the original 1960 "Ocean's Eleven" (Freebase entry), or the 2001 remake "Ocean's Eleven" starring George Clooney (Freebase entry)? 

While the wiki talks about databases, a more accurate term would be "name registries" -- in libraries, we call them *authority files*. Library data is described almost entirely using names (of people, places, organizations, etc) and conceptual topics (subject headings), so to keep track of everything, we rely on name authorities and subject authorities, respectively. The Library of Congress has its own [Name Authority](http://id.loc.gov/authorities/names.html) and [Subject Authority](http://id.loc.gov/authorities/subjects.html) files; there are others as well, such as the [Virtual International Authority File](https://viaf.org/).

Nowadays, as libraries move toward linked data, the concept of an authorized form of a name or subject heading can be expressible as a Uniform Resource Identifier (URI) -- that is, a permanent link that signifies that concept. The reason these name registries (and permanent URIs signifying them) are so important is so that when we tag or reference Jerry Garcia in our data, we are sure that we mean the former member of the Grateful Dead, and not someone else with a similar name.

Right now, we have static data in the actor, director, and writer columns, so let's extend them by matching them to an external name registry and giving them permanent URIs.

## 