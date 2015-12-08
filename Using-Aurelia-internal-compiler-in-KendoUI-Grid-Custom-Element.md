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
**we want to create an Aurelia Component** (often referred to as a wrapper) that would **process** the Aurelia definition of the grid sample in the form of a *view* and *view-model* pair (`basic-use.htm` - `basic-use.js` defined **[above](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Using-Aurelia-internal-compiler-in-KendoUI-Grid-Custom-Element#view-basic-usehtm)**) and **translate that definition to KendoUI native representation** shown in [Appendix 1](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Using-Aurelia-internal-compiler-in-KendoUI-Grid-Custom-Element/#appendix-1)

This just described process is a core feature of Aurelia, used in many contexts including this one - described in **[Creating Components](http://aurelia.io/docs.html#/aurelia/framework/1.0.0-beta.1.0.3/doc/article/creating-components)**. 

Instead of building that Aurelia Component from scratch, we will dissect the **[existing code](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js)** which is a part of the Aurelia-Toolkits Aurelia-KendoUI plugin (see the live demo of an application using this plugin **[here](http://aurelia-ui-toolkits.github.io/demo-kendo/#/grid))**.

The complete code of this wrapper is attached to this document in **[Appendix 2](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Using-Aurelia-internal-compiler-in-KendoUI-Grid-Custom-Element#appendix-2)**.

* * * 

### Problem solution as implemented by Charles and explained by Rob

Our sample grid consists of five columns as shown below:

![](http://i.imgur.com/rY5sTH2.png)

and we want to define it in **Aurelia style** - like this

##### Kendo Grid Sample `view`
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
Our design uses two Aurelia **[Custom Elements](http://aurelia.io/docs.html#/aurelia/framework/1.0.0-beta.1.0.3/doc/article/creating-components)** `<au-kendo-grid>` and `au-kendo-grid-col` which are necessary and sufficient to completely define this sample grid and at the same time present the solution in the standard Aurelia way, consistent with Aurelia programming methodology.

Let's analyze the content of the **[grid.js](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/grid/grid.js)** file to explain how 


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

