This article discusses the organization and function of the **[KendoUI Grid Custom Element](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js)** used in **[Aurelia-KendoUI plugin](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin)** 

To make this discussion easier to follow, we will use the **[KendoUI Basic usage demo](http://demos.telerik.com/kendo-ui/grid/index)** defined in **[Appendix 1](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Using-Aurelia-internal-compiler-in-KendoUI-Grid-Custom-Element/#appendix-1)** below as a **model**.

### Problem statement
Our analysis here addresses the following problem: **Starting** with the Custom Element based Aurelia representation of the KendoUI Grid (which is shown in the [Appendix 1](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Using-Aurelia-internal-compiler-in-KendoUI-Grid-Custom-Element/#appendix-1))

##### View (`basic-use.htm`)
```html
<au-kendo-grid data-source.bind="datasource" auto-bind.bind="false" pageable.bind="true" sortable.bind="true">
    <au-kendo-grid-col title="Contact Name" field="ContactName">
        <div class='customer-photo' css="background-image: url(http://demos.telerik.com/kendo-ui/content/web/Customers/${$item.CustomerID}.jpg);"></div>
        <div class='customer-name'>${ContactName}</div>
    </au-kendo-grid-col>
    <au-kendo-grid-col title="Contact Name" field="ContactName"></au-kendo-grid-col>
    <au-kendo-grid-col title="Contact Title" field="ContactTitle"></au-kendo-grid-col>
    <au-kendo-grid-col title="Company Name" field="CompanyName"></au-kendo-grid-col>
    <au-kendo-grid-col field="Country"></au-kendo-grid-col>
</au-kendo-grid>
```

##### View model (`basic-use.js`)

```javascript
export class BasicUse {
  datasource;

  constructor() {
    this.datasource = {
      type: "odata",
      serverFiltering: true,
      transport: {
        read: "//demos.telerik.com/kendo-ui/service/Northwind.svc/Customers"
      }
    };
  }
}
```
**we want to create an Aurelia Component** (often referred to as a wrapper) that would **process** the Aurelia definition of the grid sample in the form of a *view* and *view-model* pair (`basic-use.htm` - `basic-use.js` defined **[above](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Using-Aurelia-internal-compiler-in-KendoUI-Grid-Custom-Element#view-basic-usehtm)**) and **render the same output as the KendoUI code** shown in [Appendix 1](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Using-Aurelia-internal-compiler-in-KendoUI-Grid-Custom-Element/#appendix-1)

This just described process is a core feature of Aurelia, used in many contexts including this one - described in **[Creating Components](http://aurelia.io/docs.html#/aurelia/framework/1.0.0-beta.1.0.3/doc/article/creating-components)**. 

Instead of building that Aurelia Component from scratch, we will dissect the **[existing code](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js)** which is a part of the Aurelia-Toolkits Aurelia-KendoUI plugin (see the live demo of an application using this plugin **[here](http://aurelia-ui-toolkits.github.io/demo-kendo/#/grid))**.

The complete code of this wrapper is attached to this document in **[Appendix 2](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Using-Aurelia-internal-compiler-in-KendoUI-Grid-Custom-Element#appendix-2)**.

* * * 

### Problem solution as implemented by Charles and explained by Rob

Our sample grid consists of five columns as shown below:

![](http://i.imgur.com/rY5sTH2.png)

and we want to define it in **Aurelia style** - like this

##### Kendo Grid "Basic use" `view`
```html
<au-kendo-grid data-source.bind="datasource" auto-bind.bind="false" pageable.bind="pageable" sortable.bind="true">
  <au-col title="Contact Name" field="ContactName">
    <div class='customer-photo' css="background-image: url(http://demos.telerik.com/kendo-ui/content/web/Customers/${CustomerID}.jpg);"></div>
    <div class='customer-name'>${ContactName}</div>
  </au-col>
  <au-col title="Contact Name" field="ContactName"></au-col>
  <au-col title="Contact Title" field="ContactTitle"></au-col>
  <au-col title="Company Name" field="CompanyName"></au-col>
  <au-col field="Country"></au-col>
</au-kendo-grid>
```
Our design uses Aurelia **[Custom Element](http://aurelia.io/docs.html#/aurelia/framework/1.0.0-beta.1.0.3/doc/article/creating-components)** `<au-kendo-grid>` with an "auxiliary" HTML tag `<au-col>` which are necessary and sufficient to completely define this sample grid and at the same time present the solution in the standard Aurelia way, consistent with Aurelia programming methodology.

**Note:** As mentioned above, the `<au-col>` is not an Aurelia custom element, it is an HTML tag, used to extract column definition data from the **[grid view](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Using-Aurelia-internal-compiler-in-KendoUI-Grid-Custom-Element#kendo-grid-basic-use-view)** (see **[parseUserTemplate function](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js#L103-L125)** for details).

After extracting these "auxiliary" `<au-col>` tags , and converting them into javascript objects, the entire content of the **[`<au-kendo-grid>`](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Using-Aurelia-internal-compiler-in-KendoUI-Grid-Custom-Element#kendo-grid-sample-view)** custom element is **[emptied](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js#L120)**. The <au-kendo-grid-col> tags are converted into javascript objects and passed to the the Kendo grid as the **[`columns`](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js#L124)** property.

 Some examples:

**Example 1**
`<au-col Title="Name" Field="FullName"></au-col>`
is converted to
```
{
   Title: "Name",
   Field: "FullName"
}
```

**Example 2**
`<au-col Title="Name">${Id}</au-col>`
is converted to
```
{
   Title: "Name",
   Template: "${Id}"
}
```

These javascript objects are correct column definitions, that we can pass onto the Kendo Grid via the [columns property](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js#L67)

***

#### A few words on using Aurelia `enhance` feature.

Aurelia's `enhance` function, inside the [templating-engine](https://github.com/aurelia/templating/blob/master/src/templating-engine.js) of the `templating` repository, allows us to pass in an existing element. In our example these are the `<tr>` elements. Aurelia still `compiles` this, but this time the existing element is modified. Instead of giving us back a `ViewFactory`, it gives us back a `View` instance.

On the `View` instance we can call the "lifecycle functions", such as bind, attached, unbind, detached. When we use custom elements inside Aurelia, I believe the Router takes care of calling these functions for us. But, because we "compile" elements after the Router has already done its thing, we have to manually handle the lifecycle of the `View`.

We do this already in the current Grid implementation [here](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js#L96-L97). We did this on a `View` returned from the `ViewFactory` returned from the `view-compiler`. Now we call these lifecycle functions on the `View` returned from the `enhance` function.

-----------------------------------------------------------------

* * *
### Appendix 1

![](http://i.imgur.com/Khtz6q1.png)
#### Notes on this grid sample

###### 1. The grid "layout" is defined with the `columns` JSON array
```
                columns: [{
                    template: "<div class='customer-photo'" +
                              "style='background-image: url(../content/web/Customers/#:data.CustomerID#.jpg);'></div>" +
                              "<div class='customer-name'>#: ContactName #</div>",
                    field: "ContactName",
                    title: "Contact Name",
                    width: 240
                }, {
                    field: "ContactTitle",
                    title: "Contact Title"
                }, {
                    field: "CompanyName",
                    title: "Company Name"
                }, {
                    field: "Country",
                    width: 150
                }]
```

###### 2.Grid data is define via KendoUI `datasource` object
```
                dataSource: {
                    type: "odata",
                    transport: {
                        read: "//demos.telerik.com/kendo-ui/service/Northwind.svc/Customers"
                    },
                }
```

```html
<div id="example">
    <div id="grid"></div>
    <script>
        $(document).ready(function () {
            $("#grid").kendoGrid({
                dataSource: {
                    type: "odata",
                    transport: {
                        read: "//demos.telerik.com/kendo-ui/service/Northwind.svc/Customers"
                    },
                    pageSize: 5
                },
                height: 550,
                groupable: true,
                sortable: true,
                pageable: {
                    refresh: true,
                    pageSizes: true,
                    buttonCount: 5
                },
                columns: [{
                    template: "<div class='customer-photo'" +
                                    "style='background-image: url(../content/web/Customers/#:data.CustomerID#.jpg);'></div>" +
                                "<div class='customer-name'>#: ContactName #</div>",
                    field: "ContactName",
                    title: "Contact Name",
                    width: 240
                }, {
                    field: "ContactTitle",
                    title: "Contact Title"
                }, {
                    field: "CompanyName",
                    title: "Company Name"
                }, {
                    field: "Country",
                    width: 150
                }]
            });
        });
    </script>
</div>

<style type="text/css">
    .customer-photo {
        display: inline-block;
        width: 32px;
        height: 32px;
        border-radius: 50%;
        background-size: 32px 35px;
        background-position: center center;
        vertical-align: middle;
        line-height: 32px;
        box-shadow: inset 0 0 1px #999, inset 0 0 10px rgba(0,0,0,.2);
        margin-left: 5px;
    }

    .customer-name {
        display: inline-block;
        vertical-align: middle;
        line-height: 32px;
        padding-left: 3px;
    }
</style>

```
* * * 

### Appendix 2

##### Kendo grid wrapper (`grid.js`)

```javascript
import {inject, customElement, processContent, bindable, TargetInstruction} from 'aurelia-framework';
import {pruneOptions} from '../common/options';
import {TemplateCompiler} from '../common/template-compiler';
import 'jquery';
import 'kendo-ui/js/kendo.grid.min';

@customElement('au-kendo-grid')
@processContent((compiler, resources, element, instruction) => {
  let initFromTable = isInitFromTable(element);
  if (!initFromTable) {
    parseUserTemplate(element, resources, instruction);
  }
  return initFromTable;
})
@inject(Element, TemplateCompiler, TargetInstruction)
export class Grid {

  columns = null;

  @bindable selectable;
  @bindable filterable;
  @bindable pageable;
  @bindable sortable;
  @bindable pageSize = 10;
  @bindable page = 1;
  @bindable selectedItem;
  @bindable selectedItems
  @bindable autoBind = true;
  @bindable resizable = true;
  @bindable reorderable = true;
  @bindable editable;
  @bindable sort;
  @bindable group;
  @bindable dataSource;
  @bindable scrollable;
  @bindable toolbar;

  @bindable groupable = true;

  constructor(element, templateCompiler, targetInstruction) {
    this.element = element;
    this.templateCompiler = templateCompiler;
    this.columns = targetInstruction.behaviorInstructions[0].kendoGridColumns;
  }

  bind(ctx) {
    this.templateCompiler.initialize(ctx);

    // init grid on the <table> tag if initialization is from table
    // else, just use the root element
    let target = isInitFromTable(this.element) ? this.element.children[0] : this.element;

    this._component = $(target).kendoGrid(this.getOptions()).data('kendoGrid');
  }

  detached() {
    if (this._component) {
      this._component.destroy();
    }
  }

  getOptions() {
    let options = pruneOptions({
      animation: this.animation,
      dataSource: this.dataSource,
      dataTextField: this.dataTextField,
      columns: this.columns,
      delay: this.delay,
      enable: this.enable,
      filter: this.filter,
      filterable: this.filterable,
      fixedGroupTemplate: this.fixedGroupTemplate,
      groupTemplate: this.groupTemplate,
      height: this.height,
      pageable: this.pageable,
      scrollable: this.scrollable,
      highlightFirst: this.highlightFirst,
      ignoreCase: this.ignoreCase,
      minLength: this.minLength,
      placeholder: this.placeholder,
      popup: this.popup,
      separator: this.separator,
      suggest: this.suggest,
      sortable: this.sortable,
      groupable: this.groupable,
      headerTemplate: this.headerTemplate,
      template: this.template,
      valuePrimitive: this.valuePrimitive,
      virtual: this.virtual,
      toolbar: this.toolbar
    });

    return Object.assign({}, this.options, options);
  }

  enableChanged(newValue) {
    if (this._component) {
      this._component.enable(newValue);
    }
  }
}

function parseUserTemplate(element, resources, instruction) {
  // Pull all of the attributes off the kendo-grid-col element
  let columns = Array.prototype.slice.call(element.querySelectorAll('au-col'));
  let colSpecs = columns.map(column => {
    let obj = {};

    for (let i = column.attributes.length - 1; i >= 0; i--) {
      let attr = column.attributes.item(i);
      obj[attr.name] = attr.value;
    }

    parseCellTemplate(column, obj);

    return obj;
  });

  // Remove any inner HTML from the element - we don't want it in the DOM
  element.innerHTML = '';

  // set the column definitions object on the instruction, so it can be retreived
  // from within the Grid view-model
  instruction.kendoGridColumns = colSpecs;
}

// checks if there are HTML tags inside of au-kendo-grid-col
// and sets this content as the "template" of the column specification
function parseCellTemplate(element, spec) {
  if (element.childNodes.length > 0) {
    spec.template = element.innerHTML;
  }
}

// if the first child node is a table tag
// then the user wants to initialize the Kendo Grid from an
// existing table
function isInitFromTable(element) {
  return element.children.length > 0 && element.children[0].nodeName === 'TABLE';
}

```