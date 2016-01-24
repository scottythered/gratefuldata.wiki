Once your project is created, you will be taken to Refine's main interface. There's a lot going on here, but don't worry -- we're going to take things slowly. (I would suggest, however, you right away change the 'Show' command at the top of the screen from 5 rows to 50.)

Right away, we see a couple of things that stand out. ASCAP's repertory search told us that there were 222 songs credited to Jerry Garcia, but our data has 1527 rows. Two things are happening here:

1 There's a lot of duplicate data in the TITLE column. This is due to ASCAP having multiple pieces of metadata for each song record.

2 Refine is set, be default, to define the data with each row as a "record."

To remedy this, we want to keep just the first instance of each individual song in the TITLE column. To do this, we click on the white arrow box in the TITLE column: Edit Cells > Blank Down.

![Mod1](https://farm2.staticflickr.com/1564/23958624953_b951ea81b8_o.png)

Now under 'Show As', we'll click on *Records*.

![Mod1](https://farm2.staticflickr.com/1489/24477110382_ed654c1f9d_o.png)

Now, all of the data for each song is tethered to each other. This is important so that we don't lose the contextual metadata for each 'record'.