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