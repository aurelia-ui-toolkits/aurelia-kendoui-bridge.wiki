...being written  ![](http://i.imgur.com/UhT7Qaf.png)

***
This article was written to serve as a reference for the **[Templating in the context of aurelia kendoui plugin](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/Templating-in-the-context-of-aurelia-kendoui-plugin)** article. It is an overview of KendoUI Grid control

***

### [Grid Creation](#grid-creation)

#### A) From an empty `<div>`

Start with 
```html
<div id="gridId"></div>
```
and related code

```javascript
$("#gridId").kendoGrid({
    columns: [ { title: "First Name", field: "firstName" },
               { title: "Last Name", field: "lastName"},
               { title: "Email", field: "email" } ]
});
```

**Note** the need to supply the column names (in the form of JSON array)

Run this [this sample](http://plnkr.co/edit/tpl:DPQrY5YEGZvCUuVdlmxU) in Plunker - it will just show the above defined grid header.


#### B) From an HTML `<table`

Starting with this table object

```html
<table id="tableId">
    <colgroup>
        <col style="width:100px" />
        <col style="width:200px" />
        <col />
    </colgroup>
    <thead>
        <tr>
            <th data-field="firstName">First Name</th>
            <th data-field="lastName">Last Name</th>
            <th data-field="email" data-template="<a href='mailto:#= email #'>#= email #</a>">Email</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Nancy</td>
            <td>Davolio</td>
            <td>email@domain.com</td>
        </tr>
    </tbody>
</table>
```
creating the grid is as simple as 
```
$("tableId").kendoGrid();
```

***Run [this sample](http://plnkr.co/edit/ryILuARe0jyrjtotIuEl) in Plunker.***



***

### [Our Basic Grid sample](#basic-grid-sample) 

Here is the first nontrivial Grid, which is rendered in a <div>

```html
<div id="gridId"></div>
```
 where the grid is defined as

```javascript
$("#gridId").kendoGrid({
    dataSource: {
        type: "odata",
        transport: {
            read: "//demos.telerik.com/kendo-ui/service/Northwind.svc/Customers"
        },
        pageSize: 20
    },
    height: 650,
    groupable: true,
    sortable: true,
    pageable: {
        refresh: true,
        pageSizes: true,
        buttonCount: 5
    },
    columns: [{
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
```

Note a bit mode complex JSON based grid definition:
- **grid items are fetched from a remote source**
```
    dataSource: {
        type: "odata",
        transport: {
            read: "//demos.telerik.com/kendo-ui/service/Northwind.svc/Customers"
        },
        pageSize: 20
    }
```
- **column definitions include the column widths, headers and field items**
- **grid height is set to 650 pixels**
- **grid is set to be `pageable`, `groupable` and `sortable`**


***Run [this sample](http://plnkr.co/edit/ZdTn8rW2MkI7LPxEEgOY) in Plunker.***








