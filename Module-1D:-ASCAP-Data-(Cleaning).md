## Let's start cleaning!

The first thing we're going to do is change the values in the RoleType column to actual words. In the column drop down, select: Edit Cells > Transform.

![MOD1](https://farm2.staticflickr.com/1599/24292846020_4e96498d93_o.png)

In the Transformation window, we're to write our first Google Refine Expression Language (GREL) command:

    value.replace('W', 'Writer')

In this expression, we're telling Refine to change everything in that column in the first set of quotes to the that in the second set. As you can see, it works like a charm:

![MOD1](https://farm2.staticflickr.com/1572/24588354715_9a04c216bb_o.png)

Click okay to see your data transform.

Now let's try turning 'P' into Publisher:

![MOD1](https://farm2.staticflickr.com/1676/24562196196_db8d7ce247_o.png)

What happened? Refine can't distinguish between the solo 'P' and the P at the end of 'ASCAP'. So this won't work. Luckily, there's another way.

The core of Refine’s power lies in its use of *Facets*. Facets allow you to take a macro-level look at a large amount of data by counting individual pieces of column data and grouping them. Let’s try it out: on the RoleType column, click the drop-down and go to Facets. Since these categories are going to be a form of text, choose Text Facet.

![Mod1](https://farm2.staticflickr.com/1562/24507174241_b8ca5f056c_o.png)

Our facet now tells us how many times each of the unique values appear within that column. Now hover your mouse over the 'P' value int he facet -- you will see a couple of options appear next to it, including 'Edit'. Click on Edit.

![Mod1](https://farm2.staticflickr.com/1704/24563400496_faf32813b1_o.png)

In the text box, remove 'P' and type 'Publisher'. Click apply. The text is now transformed.
