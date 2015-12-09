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
Our design uses Aurelia **[Custom Element](http://aurelia.io/docs.html#/aurelia/framework/1.0.0-beta.1.0.3/doc/article/creating-components)** `<au-kendo-grid>` with "auxiliary" HTML tag `<au-co>l` which are necessary and sufficient to completely define this sample grid and at the same time present the solution in the standard Aurelia way, consistent with Aurelia programming methodology.

***Note:*** _The `<au-col>` is not an Aurelia custom element. It is just an HTML tag, which is used to extract column definition data from the grid view_

-------------- comments on the above paragraph ------------------

We actually use one Aurelia custom element: au-kendo-grid. The au-kendo-grid-col is not an Aurelia custom element. It is just an HTML tag, which is used to extract column definition data from. This happens in the [parseUserTemplate function](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js#L126-L150). After we have extracted these au-kendo-grid-col tags, and have converted them into javascript objects, the tags (or more specifically, the entire content of the au-kendo-grid custom element), is [emptied](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js#L147). We convert the <au-kendo-grid-col> tags into javascript objects, so we can pass these onto the Kendo grid as the `columns` property. Some examples:

**Example 1**
`<au-kendo-grid-col Title="Name" Field="FullName"></au-kendo-grid-col>`
is converted to
```
{
   Title: "Name",
   Field: "FullName"
}
```

**Example 2**
`<au-kendo-grid-col Title="Name">${Id}</au-kendo-grid-col>`
is converted to
```
{
   Title: "Name",
   Template: "${Id}"
}
```

These javascript objects are correct column definitions, that we can pass onto the Kendo Grid via the [columns property](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js#L58)

-------------------------------------------------

Let's analyze the content of the **[grid.js](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js)** file to explain how to process (***compile***) the **[above html code](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Using-Aurelia-internal-compiler-in-KendoUI-Grid-Custom-Element#kendo-grid-sample-view)**

Here is how Rob Eisenberg explains the compilation process using the **[`@processContent` decorator](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js#L9-L12)**:
```html`
@processContent((compiler, resources, element, instruction) => {
  parseUserTemplate(element, resources, instruction);
  return true;
})
```
> Using @processContent allows you to hook into the owning view's compilation process. When the custom element is used in a view, the content that is placed inside of that element can be "custom compiled" using the processContent decorator. Your custom function will receive an instance of Aurelia's compiler, the ViewResources dictionary which stores all custom elements and attributes that are visibly scoped to that owning view (needed if you want to compile something), the element whose content is being processed, and the internal compiler "instruction unit" that stores all the data the compiler extracts for your custom element. 
> 
> You can use this instruction object to "cache" or store any custom data that you process in your function, so that you can read it later when the element gets instantiated. To get access to this later, you can have the TargetInstruction injected into the constructor of your element.
> 
> The custom element code you linked is using this technique to efficiently extract the kendo grid columns from the element content during compilation. In the constructor, it retrieves the extracted info with:

> ```html
this.columns = targetInstruction.behaviorInstructions[0].kendoGridColumns;
```
> (see **[this line](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js#L39)**)

> However, the same effect is done more safely  with `targetInstruction.elementInstruction.kendoGridColumns`
(the first behavior instruction is likely to be the element instruction, but isn't guaranteed)
>
>Notice that the **[extracted columns](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js#L39)** are passed along to create the **[options object in getOptions](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js#L9)**.

>The rest is fairly kendo-specific.

> There's some interesting code in the **[dataBound callback](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js#L78-L102)** from kendo (copied below for reading convenience.
> 
> ```javascript
       dataBound: (e) => {
        // After data binding we need to find the rows and the associated
        // data context using the row UID
        let tbody = e.sender.tbody[0];
        let rows = Array.prototype.slice.call(tbody.querySelectorAll('tr'));
>
        rows.forEach(row => {
          let uid = row.getAttribute('data-uid');
          let data = e.sender.dataSource.data();
          // Get the row...
          let ctx = find(data, (item) => { return item.uid === uid; }, this);
          let cellctx = { $item: ctx, $parent: this.$parent };
          // Replace any switched out html
          row.innerHTML = row.innerHTML.replace(/!{/g, '${');
>
          let view = this.compiler.compile(row);
          let viewSlot = new ViewSlot(row, false);
          viewSlot.add(view);
          viewSlot.bind(cellctx);
          viewSlot.attached();
          // Remove the original row
          row.parentNode.removeChild(row);
          return viewSlot;
        });
      }
> ```
> 
>I assumed this relates to (describes the action taking place - ***words added by Nik***) when kendo binds the grid.
>
>The code in here is attempting to treat each row of the grid as a template, compiling it, etc.
>
>However, **that code isn't correct.**

>Calling compile doesn't generate a View. It generates a ViewFactory. Instead of using the compiler here, you probably want to use the TemplatingEngine's enhance capability with takes exisitng HTML and "enhances it" with Aurelia's abilities. That will take html in and return a View. This is fairly low level at this point.
>
>Once you have a View instance, you will need to manage it's lifecycle (bind, attached, detached, unbind) yourself.
It has methods for each of those lifecycle events that you can call.
>
>You probably want to keep the collection of views and associate them with the table rows so that you can call those methods at the appropriate time if data changes.


----------------------- comments on enhance ---------------------

In the current Grid implementation, we use Aurelia's [view-compiler](https://github.com/aurelia/templating/blob/master/src/view-compiler.js) from the `templating` repository. When we run `compile` on this view-compiler with a template as a string, a `ViewFactory` is returned. With this `ViewFactory`, `Views` can be created using the `create` function on the `ViewFactory`.

This is inefficient because we already have Views (table rows `<tr>` tags [here](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js#L82)), so we don't need a `ViewFactory` to create `Views` for us.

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
                    pageSize: 20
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
import {ViewSlot} from 'aurelia-templating';
import {Compiler} from '../common/compiler';
import {pruneOptions} from '../common/options';
import 'jquery';
import 'kendo-ui/js/kendo.grid.min';

@customElement('au-kendo-grid')
@processContent((compiler, resources, element, instruction) => {
  parseUserTemplate(element, resources, instruction);
  return true;
})
@inject(Element, Compiler, TargetInstruction)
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

  @bindable groupable = true;

  constructor(element, compiler, targetInstruction) {
    this.element = element;
    this.compiler = compiler;
    this.columns = targetInstruction.behaviorInstructions[0].kendoGridColumns;
  }

  bind(ctx) {
    this._component = $(this.element).kendoGrid(this.getOptions()).data('kendoGrid');
    this.$parent = ctx;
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
      fixedGroupTemplate: this.fixedGroupTemplate,
      groupTemplate: this.groupTemplate,
      height: this.height,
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
      dataBound: (e) => {
        // After data binding we need to find the rows and the associated
        // data context using the row UID
        let tbody = e.sender.tbody[0];
        let rows = Array.prototype.slice.call(tbody.querySelectorAll('tr'));

        rows.forEach(row => {
          let uid = row.getAttribute('data-uid');
          let data = e.sender.dataSource.data();
          // Get the row...
          let ctx = find(data, (item) => { return item.uid === uid; }, this);
          let cellctx = { $item: ctx, $parent: this.$parent };
          // Replace any switched out html
          row.innerHTML = row.innerHTML.replace(/!{/g, '${');

          let view = this.compiler.compile(row);
          let viewSlot = new ViewSlot(row, false);
          viewSlot.add(view);
          viewSlot.bind(cellctx);
          viewSlot.attached();
          // Remove the original row
          row.parentNode.removeChild(row);
          return viewSlot;
        });
      }
    });

    return Object.assign({}, this.options, options);
  }

  enableChanged(newValue) {
    if (this._component) {
      this._component.enable(newValue);
    }
  }
}


// these functions are not inside the kendo grid class because @processContent needs to call parseUserTemplate
// consider them 'static' functions
function find(arr, test, ctx) {
  let result = null;
  arr.some(function(el, i) {
    return test.call(ctx, el, i, arr) ? ((result = el), true) : false;
  });
  return result;
}

function parseUserTemplate(element, resources, instruction) {
  // Pull all of the attributes off the kendo-grid-col element
  let columns = Array.prototype.slice.call(element.querySelectorAll('au-kendo-grid-col'));
  let colSpecs = columns.map(col => {
    let obj = {};

    for (let i = col.attributes.length - 1; i >= 0; i--) {
      let attr = col.attributes.item(i);
      obj[attr.name] = attr.value;
    }

    // if (obj.field) {
    //   obj.template = col.innerHTML;
    // }

    parseCellTemplate(col, obj);

    return obj;
  });

  // Remove any inner HTML from the element - we don't want it in the DOM
  element.innerHTML = '';

  instruction.kendoGridColumns = colSpecs;
}

function parseCellTemplate(element, spec) {
  // Hack to avoid kendo hijacking Aurelia interpolations - need a good workaround for this
  if (element.childNodes.length > 0) {
    spec.template = element.innerHTML.replace(/\${/g, '!{');
  }
}

```