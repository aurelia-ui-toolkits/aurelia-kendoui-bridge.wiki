This article (Editing Best practices in **using** Aurelia KendoUI plugin) should be started by writing the instructions for creation of the **[Area Chart Basic use](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/sample/src/area-chart/basic-use.html)** page (both the view and view-model) as a demonstration of the "algorithm" that is used to decide which control attributes are defined in the View (declarative code) and which are defined in the View-Model. Clearly the `datasource` attribute is easier to define in the View-Model, but the decision on `title` is a "toss up" (mater of preference).

This page has only basic declaration:

```
...
       <collapse-panel title="Basic use" allow-collapse.bind="false">
            <au-au-kendo-chart >

            </au-au-kendo-chart>
        </collapse-panel>
...
```

I would like to see the "logic" behind the mapping of the **[KendoUI native attributes definitions](http://demos.telerik.com/kendo-ui/area-charts/index)** and the definitions of the same data in the related Aurelia **[view-model](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/sample/src/area-chart/basic-use.js)**, including the specifications of strings / integers (I believe that one can only specify strings in the view)

### Note: 
This article when finished should be merged (in a well defined way) with several existing ones:

**1. [Component checklist](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Component-checklist)**

**2. [Control Implementation Walkthrough](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Control-Implementation-Walkthrough)**

**3. [How to build and use aurelia kendoui plugin](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/How-to-build-and-use-aurelia-kendoui-plugin)**

**4. [KendoUI Grid walkthrough](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/KendoUI-Grid-walkthrough)**

**5. [Widget Development Guidelines](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Widget-Development-Guidelines)**

The whole set should be divided in **Plugin Developer Guide** and **Plugin User Guide** with cross links wherever beneficial.

