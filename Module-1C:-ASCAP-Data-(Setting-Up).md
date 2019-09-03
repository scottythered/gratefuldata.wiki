Once your project is created, you will be taken to Refine's main interface. There's a lot going on here, but don't worry -- we're going to take things slowly. (I would suggest, however, you right away change the 'Show' command at the top of the screen from 5 rows to 50.)

Right away, we see a couple of things that stand out. ASCAP's repertory search told us that as of 2019, there is 262 songs credited to Jerry Garcia, but our data has 1719 rows. Two things are happening here:

1) There's a lot of duplicate data in the TITLE column. This is due to ASCAP having multiple pieces of metadata for each song record.

2) Refine is set, be default, to define the data with each row as a 'record.'

To remedy this, we want to keep just the first instance of each individual song in the TITLE column. To do this, we click on the white arrow box in the TITLE column: Edit Cells > Blank Down.

![Mod1](https://farm2.staticflickr.com/1564/23958624953_b951ea81b8_o.png)

Now under 'Show As', we'll click on *Records*.

![Mod1](https://farm2.staticflickr.com/1489/24477110382_ed654c1f9d_o.png)

Now, all of the data for each song is tethered to each other. This is important so that we don't lose the contextual metadata for each 'record'.

You may have noticed that our original record number (262) doesn't match our new record number in Refine (240). What happened? The Garcia repertory includes a number of identically labelled works. Blank down has, well, blanked those identically titled records. This situation serves as a lesson in (a) the limitations of the work the Refine software can perform, as well as (b) the need for providing totally unique metadata to prevent cases such as this.

### Let's Fix the Conflated Records

One particular set of problem records are all entitled TWILIGHT ZONE CUES (THE) -- [musical cues and stings the band wrote and performed for the 1985 TV reboot](http://www.allmusic.com/album/twilight-zone-vol-1-mw0001050745).

First, we need to undo the Blank Down. This is a very easy process: click the 'Undo/Redo' tab next to the 'Facet/Filter' tab on the upper lefthand side of the Refine interface. The tab logs every change you make to the data, no matter how minuscule. Click on log entry 0 ('Create Project'), which will take us to before anything was done to the data.

Then, let's make sure we're back to a **Rows view**, instead of Records.

The next step is to isolate the rows we want to work on. Click on the white dropdown box in the column header of 'Title' and select *Text Filter*. The Refine interface will be limited to the column data that matches what we enter here. Type in "TWILIGHT ZONE CUES (THE)".

![Mod1](https://farm2.staticflickr.com/1496/24594287955_507d82bbe7_o.png)

You may have noticed that each row in the Refine interface begins with Star and Flag icons. Beginning with row 1435, click on the star icons, stopping at row 1441. We have starred all rows of the first Twilight Zone Cues record. (Note that each record begins with *ASCAP* in the **RoleType** column and *Total Current ASCAP Share* in the **Name** column.)

![Mod1](https://github.com/scottythered/gratefuldata/raw/master/img/ace_03.png)

In the dropdown menu for the first column ('All'), select *Facet* > *Facet By Star*.

![Mod1](https://farm2.staticflickr.com/1666/24568138596_ca8723e0d0_o.png)

In Refine, facets allow you to take a macro-level look at a large amount of data by counting individual pieces of column data and grouping them. If we click on 'true' in our star facet window, the data that appears will be isolated to only rows that have been starred.

![Mod1](https://farm2.staticflickr.com/1551/24594287925_948bd75170_o.png)

On the dropdown for 'Title', select *Facet* > *Text Facet*.

![Mod1](https://farm2.staticflickr.com/1568/24512028771_bb22636134_o.png)

Facets can also allow you to edit large amounts of data. We'll go over this again in the next section, but for now, hover over the TWILIGHT ZONE heading in the facet window. The options *Edit* and *Include* will appear. Click on Edit, and in the text box that appears, change the heading to "TWILIGHT ZONE CUES (THE) (1)". Then, click **Apply**.

![Mod1](https://farm2.staticflickr.com/1639/24226525079_c07b55d6f1_o.png)

You have now changed all the headings for that particular "record." Close the 'Title' text facet and un-star the rows you just changed. Repeat the process until you have changed the rest of the records to "TWILIGHT ZONE CUES (THE) (2)" through "TWILIGHT ZONE CUES (THE) (10)".

Once these are changed, we can Blank Down the 'Title' column and switch back to Records view. But we're still not back to 262 records! That means there's still more conflated records affected by the Blank Down command. Starting at the first page of rows, use the **Next** and **Previous** links in the upper right-hand corner to track through each page of rows to find the other records that need to be differentiated.

If this sounds time-consuming and aggravating, that's because it is! Welcome to the world of data-cleaning!

[Next >](https://github.com/scottythered/gratefuldata/wiki/Module-1D:-ASCAP-Data-(Cleaning))