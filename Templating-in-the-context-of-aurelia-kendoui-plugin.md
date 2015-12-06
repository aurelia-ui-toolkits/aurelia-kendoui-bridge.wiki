... being written
![](http://i.imgur.com/6uBrBU1.png)
***
#### Before reading anything below, read this [Kendo grid walkthrough](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/KendoUI-Grid-walthrough).

***
Note: this article is expected to be fairly long as it will cover several important areas:

- [General JavaScript Templating Concepts](https://en.wikipedia.org/wiki/JavaScript_templating)
- [KendoUI Templating Concepts](http://docs.telerik.com/kendo-ui/framework/templates/overview)
- Aurelia Templating Concepts
- Using Aurelia templates in wrappers for KendoUI controls

It is likely that it will be decomposed into several articles when done

***

### Comments on KendoUI Templating concepts

The "Rendering Raw Values" concept is perfectly clear:

```html
    <div id="example"></div>
    <script>
        var template = kendo.template("<div id='box'>#= firstName #</div>");
        var data = { firstName: "Todd" }; //A value in JavaScript/JSON
        var result = template(data); /Pass the data to the compiled template
        $("#example").html(result); //display the result
    </script>
```

The declaration of 

```html
var template = kendo.template("<div id='box'>#= firstName #</div>");
```



