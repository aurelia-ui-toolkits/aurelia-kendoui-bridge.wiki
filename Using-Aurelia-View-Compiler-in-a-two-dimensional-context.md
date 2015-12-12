### Introduction
This text is written to explain some details of the **[Issue 135](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/issues/135)**

Specifically we want to create a "graphic" equivalent of this summary paragraph

> ![](https://cloud.githubusercontent.com/assets/2189477/11762315/a43f4012-a0e2-11e5-9696-5a1c1a3da572.png)

> Basically, we will have two loops, we loop through all the columns, and we loop through all the rows. We first process the first column. We know the template of the column (as we passed this to Kendo), so we can create a ViewFactory from this template. This is what I mean by the green column.
Then, we iterate through all the rows in this column. Each row has a dataItem (this is the term used by Telerik), and the dataItem is essentially the context of the row (it contains all the variables, functions etc). the dataItem can be seen as an item of the datasource. We can use the previously created ViewFactory to create a View for each cell (these are the <td> tags). After we create the View for a cell, we need to call bind() on it, passing in the dataItem as it's context. Why? So if you'd have ${Name} in your template, it would bind to the Name property of the dataItem.
Now we have the View, we must inject it in the cell. We create a ViewSlot where we pass in the <td> element. We add the View to the ViewSlot and we are done for this cell, and move on to the next cell. When we are out of cells for the column, we move to the next column and create a ViewFactory and repeat..





# being written ... #
