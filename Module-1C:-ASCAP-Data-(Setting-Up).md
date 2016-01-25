Once your project is created, you will be taken to Refine's main interface. There's a lot going on here, but don't worry -- we're going to take things slowly. (I would suggest, however, you right away change the 'Show' command at the top of the screen from 5 rows to 50.)

Right away, we see a couple of things that stand out. ASCAP's repertory search told us that there were 222 songs credited to Jerry Garcia, but our data has 1527 rows. Two things are happening here:

1) There's a lot of duplicate data in the TITLE column. This is due to ASCAP having multiple pieces of metadata for each song record.

2) Refine is set, be default, to define the data with each row as a 'record.'

To remedy this, we want to keep just the first instance of each individual song in the TITLE column. To do this, we click on the white arrow box in the TITLE column: Edit Cells > Blank Down.

![Mod1](https://farm2.staticflickr.com/1564/23958624953_b951ea81b8_o.png)

Now under 'Show As', we'll click on *Records*.

![Mod1](https://farm2.staticflickr.com/1489/24477110382_ed654c1f9d_o.png)

Now, all of the data for each song is tethered to each other. This is important so that we don't lose the contextual metadata for each 'record'.

You may have noticed that our original record number (222) doesn't match our new record number in Refine (213). What happened? Well couple of things, both within and out of our control. The Garcia repertory includes 10 identically labelled works, entitled TWILIGHT ZONE CUES (THE) -- [musical cues and stings the band wrote and performed for the 1985 TV reboot] (http://www.allmusic.com/album/twilight-zone-vol-1-mw0001050745). Blank down has, well, blanked those identically titled records. Additionally, ASCAP's data download has in fact given us two more song records which do not exist in the ACE directory:

* _SLIPKNOT_, an alternate spelling of the established record SLIP KNOT, and

* _FRANKLIN'S TOWER_, an alternate form of the established record FRANKLIN S TOWER (ROLL AWAY THE DEW)

These two situations serve as lessons in (a) the limitations of the work the Refine software can perform, as well as (b) the need for providing totally unique metadata to prevent cases such as this.

### Fixing the 'Twilight Zone' Records

We can't do much about the two songs which do not exist in the ACE directory, but we can slightly remedy the issue with the Twilight Zone records. First, we need to undo what we did. This is a very easy process: click the 'Undo/Redo' tab next to the 'Facet/Filter' tab on the upper lefthand side of the Refine interface. The tab logs every change you make to the data, no matter how miniscule. Click on log entry 0 ('Create Project'), which will take us to before anything was done to the data.

The first step is to isolate the records we want to work on. Click on the white dropdown box in the column header of 'Title' and select *Text Filter*. The Refine interface will be limited to the column data that matches what we enter here. Type in "TWILIGHT ZONE CUES (THE).

![Mod1](https://farm2.staticflickr.com/1496/24594287955_507d82bbe7_o.png)



Next >