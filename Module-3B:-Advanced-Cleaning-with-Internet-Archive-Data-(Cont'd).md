## Adding the RDF Extension to Refine

To be able to use our new SKOS-RDF file, we'll need to add another open source extension to Refine. This one can be downloaded [here](http://refine.deri.ie/). The same way you added the N-ER extension, add the RDF extension to your local Refine directory.

When you restart Refine, you'll see that another button is now at the top right-hand corner. Click it. Select *Add Reconciliation Service* > *Based on RDF File*.

![mod3](https://farm2.staticflickr.com/1489/24733473336_1e9609246a_z.jpg)

In the window that shows up, select our SKOS RDF file from your local hard drive, and use the following parameters:

- Name: Grateful Data
- File Format: RDF/XML
- Label properties: skos:prefLabel (leave no other ones checked)

![mod3](https://farm2.staticflickr.com/1600/24464167960_fcd2514f25_z.jpg)

We're almost ready. Next, import your Internet Archive data (found in the file *IA-Data.csv*) to a new project in Refine.

#### Note...
When you import your Internet Archive data, make sure Refine has selected CSV as the interpreter. Otherwise, your data will import in bad ways.

![mod3](https://farm2.staticflickr.com/1504/24135609173_f25910ee2a_z.jpg)

## Reconciling

The reconciliation process can take a long time, depending on your version of Refine, your computer specs, and the little magic elves shuttling data from the former to the latter. Because of this. we will test out our Reconciliation process on a small amount of data.

Create a text facet on the *Year* column of your IA Data project. Click on the entry for 1977, isolating our data to the year that some people consider almost a perfect year for Dead performances. ("It's as close to a flawless Grateful Dead tour as I've ever heard," [said](http://www.rollingstone.com/music/news/the-grateful-deads-greatest-year-20130626) archivist David Lemieux.)

![mod3](https://farm2.staticflickr.com/1565/24135609133_5df67c7ec8_z.jpg)

Click on the dropdown menu for the *Date* column and select *Reconcile* > *Start Reconciling*. In the 'Reconcile' window, click on the GratefulData RDF file we added. (Refine processing this file may take a minute or two.) When it's ready, be sure that Refine has chosen *skos:Concept* to reconcile against, and that the box for 'Auto-Match with High Confidence' is checked. Click start.

![mod3](https://farm2.staticflickr.com/1715/24644643712_7b6dfe87f0_z.jpg)

The reconciliation process may take a while. 