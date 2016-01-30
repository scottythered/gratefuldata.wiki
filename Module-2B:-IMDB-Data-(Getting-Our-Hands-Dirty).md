In your ZIP package of tutorial data, there is a file labelled _IMDB-titles.txt_. The file contains 32 titles of works found in the IMDB that contain the words "Grateful Dead" in either the cast listings, titles, plot summaries, or other places. We will use this list as our starting point to acquire more data on each title.

## Prepping the Data

First, copy the contents of the text file. In Refine, start a new project, and select _Get data From Clipboard_. Paste the text file contents there and create the project, called IMDB.

![Mod2](https://farm2.staticflickr.com/1587/24605840331_f45918162e_b.jpg)

One of the first things you should notice is that there is errant white space before and after some of the lines of data -- a common occurrence for data copied and pasted from different web sites and other textual sources. Luckily, there is a quick fix for this. On the column dropdown menu, select *Edit Cells* > *Common Transformations* > *Trim Leading and Trailing Whitespace*/

![Mod2](https://farm2.staticflickr.com/1461/24673140056_bb25c85c9a_z.jpg)

Now we should be good to go.

## Calling Out For Data

Now it's time for the good stuff. On the column of titles, go to the dropdown and select *Edit Column* > *Add Column By Fetching URLs*.

![mod2](https://farm2.staticflickr.com/1646/24673140026_7da67460f2_z.jpg)

To get the data out of the OMDB, we're going to create a GREL expression that uses the data in our title column as a search string, and will (hopefully) return our data formatted for the transmission.

The request URL to get the data looks like this:

    http://www.omdbapi.com/?t=[title]&y=&plot=short&r=json

Let's break down what's going on here:

1 *?t=[title]* is what we'll be focused on -- the actual title search.
2 *&y=* is the year of the title in question, and since we don't have years, this will stay blank.
3 *&plot=full* tells the API to give us the long-form of the stored plot metadata.
4 *&r=json* is the other key command, telling hte API to return our results in JSON format. More on this later.

Now that we know what the search will look like, we can build the GREL expression

    'http://www.omdbapi.com/?t=' + escape(value, 'url') + '&y=&plot=full&r=json'

The first and last part of the GREL expression are defined with single quotes, telling Refine that those won't change from search to search. Only the data in our column will change, represented by *value*. But because the title is being sent out as a URL, our title data needs to be encoded to URL so the API can understand it -- this is what *escape* is doing. When our data is encoded for URL, instead of:

    Peyote to LSD: A Psychedelic Odyssey

...Refine will actually be sending:

    Peyote+to+LSD%3A+A+Psychedelic+Odyssey

Once you have the GREL expression entered, you should see a preview of what Refine will send out:

![mod2](https://farm2.staticflickr.com/1526/24605840211_bb96c8e2a7_b.jpg)

If your window looks like this, click OK. Refine will send out to the API and retrieve the data. (This could take a while.) You should see a progress bar as it works:

![mod2](https://farm2.staticflickr.com/1587/24605840121_0816d2e742_b.jpg)

## Receiving

When Refine is finished, your project should look like this:

![mod2](https://farm2.staticflickr.com/1686/24072035304_d8afd505b4_z.jpg)

This may look like a jumbled mess, but it isn't. This is the data returned as JSON. JSON stands for [Javascript Object Notation](http://www.json.org/), and is a data-interchange format that is easy for humans to read and easy for machines to parse. Most (if not all) APIs should be able to return queries in JSON format.

Take a look at your data. You'll notice that some searches died:

    {"Response":"False","Error":"Movie not found!"}

Such is life when using the OMDB -- the data is good, but since it is scraped from IMDB, it isn't necessarily perfect. Let's remove the failed searches We'll star them as we did in the last module, and then in the _All_ column, we'll select *Facet* > *Facet By Star*. For all of the data that is TRUE for being starred, we'll return to the ALL column dropdown and select *Edit Rows* > *Remove All Matching Rows*.

![Mod2](https://farm2.staticflickr.com/1507/24606682011_0c0b9c9645_b.jpg)

You should now be left with 25 rows to work with.

## Parsing Basics

So now that we have all this JSON data, how do we make it useful? We tell Refine to *parse* the data with this raw GREL expression:

    value.parseJson()["element"]

JSON is returned as an *array* of data. Unformatted JSON data looks messy, but when it's properly formatted, it looks like this:

![Mod2](https://farm2.staticflickr.com/1512/24332522729_8361a56d8e_z.jpg)

Each of those lines of the array represent a metadata *element* which has a data value. So, to parse out what language is spoken in each of each these visual works, we would use the GREL command

    value.parseJson()["Language"]

Thus, the OMDB data is VERY uncomplicated. More complicated JSON would have more elements nested under each other. For example, asking the Google Maps API for data on the address of Rice University in Houston returns data nested like this:

![mod2](https://farm2.staticflickr.com/1592/24700439155_e98a2a0ef6_z.jpg)

To parse out the southwest latitude point of these coordinates, we would need to use a GREL command that searches all the way down to the element we want:

    value.parseJson()["results"]["geometry"]["bounds"]["southwest"]["lat"]

### Let's Parse

Let's try parsing our data for writers. On the JSON column, select *Edit Column* > *Add Column Based on This Column*. Let's call the new column 'Writers' and use this GREL:

    value.parseJson()["Writer"]

![Mod2](https://farm2.staticflickr.com/1540/24332928399_b8314f0b9b_b.jpg)

(Remember: parsing JSON elements is case-sensitive! make sure the element(s) matches what's in the data exactly.)

Now let's do the same for Directors and Actors. When finished, you should have three columns of parsed data.

[Next >](https://github.com/scottythered/gratefuldata/wiki/Module-2C:-IMDB-Data-(Enriching-From-Outside-Sources))