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

A data collection of this scale calls for something more involved and unique. What if we wanted to see what percentage of known Dead concerts are represented with recordings in the IA?

Such a project would likely roll out thusly:

1 Identify a baseline source of data on Grateful Dead concerts that we will use for the basis of our reconciliation.

2 Using that source, match up the date values in our IA data and clean any errors or discrepancies using Refine.

3 With the IA data cleaned, export the unique dates of represented concerts and calculate a percentage of coverage.

To get started, we'll need to find our baseline source of Grateful Dead concert data.

[Next >](https://github.com/scottythered/gratefuldata/wiki/Module-3B:-Advanced-Cleaning-with-Internet-Archive-Data-(Cont'd))