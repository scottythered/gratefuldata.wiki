Open Refine is an open source desktop application for data cleanup, transformation, extending, and linking to databases. It is similar to spreadsheet applications (and can work with spreadsheet file formats), but it behaves more like a database. Unlike spreadsheets, no formulas are stored in the cells; formulas are instead used to transform the data, using expressions written in Google Refine Expression Language (GREL), Python or Clojure.

Open Refine started life as Freebase Gridworks. In 2010, it was renamed Google Refine. In 2012, original author David Huynh announced that Google would stop supporting the software. Since then, the code has been in transition to an open source version. Version 2.5, released in 2011 (as Google Refine), is the current stable version. Beta version 2.6 (branded as Open Refine) is available on GitHub, but has not been updated since 2013.

For the sake of clarity, this tutorial will refer to the software as Refine.

## After Installation

After you’ve successfully installed Refine, click on the application icon to launch the program. Refine will open in your default web browser, but runs locally as a virtual server; if you use Windows, you’ll see this running behind it:

![Refine1](https://farm2.staticflickr.com/1541/23945016463_c6a619cc3b_b.jpg)

Refine runs on port 3333 of your browser, so once the program is started, you should see your default browser open to either http://127.0.0.1:3333/ or http://localhost:3333/ to show the start screen:

![Refine2](https://farm2.staticflickr.com/1465/24489528601_760fe8cc9f_b.jpg)

As shown above, the start screen will allow you to create projects from known sources of information and file types, continue working on past projects, and import projects exported by others.

Ready to get our hands dirty? [Our data is strong and it pushes us onwards...] (https://github.com/scottythered/gratefuldata/wiki/Module-1A:-ASCAP-Data-(an-Introduction-to-Data-Cleaning-and-Normalization))