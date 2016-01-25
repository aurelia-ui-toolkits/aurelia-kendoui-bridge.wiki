### Some interesting problems we encountered

#### Repetitive code
After the first few wrappers, we started to see a pattern emerge. Our wrappers contained a lot of `@bindable` property declarations:

	export class Grid {
	
	  @children('au-col') columns;
	
	  @bindable autoBind = true;
	  @bindable columnMenu;
	  @bindable dataSource;
	  @bindable editable;
	  @bindable filterable;
	  @bindable group;
	  @bindable groupable = true;
	  @bindable height;
	  @bindable navigatable;
	  @bindable page = 1;
	  @bindable pageable;
	  @bindable sortable;
	  @bindable pageSize = 10;
	  @bindable scrollable;
	  @bindable selectable;
	  @bindable selectedItem;
	  @bindable selectedItems;
	  @bindable sort;
	  @bindable reorderable = true;
	  @bindable resizable = true;
	  @bindable toolbar;

That's not it though. Our wrappers also allow the developer to delegate events raised by the Kendo control. Before the optimizations, we had to write (what we call "event proxies") for every event in every wrapper:
	
	cancel: (e) => fireKendoEvent(this.element, 'cancel', e),
	change: (e) => fireKendoEvent(this.element, 'change', e),
	columnHide: (e) => fireKendoEvent(this.element, 'column-hide', e),
	columnLock: (e) => fireKendoEvent(this.element, 'column-lock', e),
	columnUnlock: (e) => fireKendoEvent(this.element, 'column-unlock', e),
	columnMenuInit: (e) => fireKendoEvent(this.element, 'column-menu-init', e),
	columnReorder: (e) => fireKendoEvent(this.element, 'column-reorder', e),
	columnResize: (e) => fireKendoEvent(this.element, 'column-resize', e),
	columnShow: (e) => fireKendoEvent(this.element, 'column-show', e),
	dataBinding: (e) => fireKendoEvent(this.element, 'data-binding', e),
	dataBound: (e) => fireKendoEvent(this.element, 'data-bound', e),
	detailCollapse: (e) => fireKendoEvent(this.element, 'detail-collapse', e),
	detailExpand: (e) => fireKendoEvent(this.element, 'detail-expand', e),
	edit: (e) => fireKendoEvent(this.element, 'edit', e),
	excelExport: (e) => fireKendoEvent(this.element, 'excel-export', e),
	filterMenuInit: (e) => fireKendoEvent(this.element, 'filter-menu-init', e),
	navigate: (e) => fireKendoEvent(this.element, 'navigate', e),
	pdfExport: (e) => fireKendoEvent(this.element, 'pdf-export', e),
	remove: (e) => fireKendoEvent(this.element, 'remove', e),
	save: (e) => fireKendoEvent(this.element, 'save', e),
	saveChanges: (e) => fireKendoEvent(this.element, 'save-changes', e)

So it's safe to say that this was not optimal. We eventually got sick of writing these and started to look for ways to improve.

We wondered if Kendo had a list of properties from which we could generate these properties. After looking in the source files of Kendo, we found what we were looking for. 

 ![imgur](https://i.imgur.com/CREDIEz.png)

This means that every Kendo control has a list defined within of possible properties and their default values. 

Because Aurelia is open source, we were able to take a peek into the implementation of the [`@bindable` ](https://github.com/aurelia/templating/blob/d02ac893c3e45dcf08d4098ca86f13115ee45c5a/src/decorators.js#L83-L109) decorator, and create a [@generateBindables](
https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/blob/343767e7fe5e484e80d1541a28e7a8e75f52cf70/src/common/decorators.js#L11-L37) decorator. The code became much cleaner:

![imgur](https://i.imgur.com/qN1Is1e.png)

Every Kendo control also has a list of available events. From this list, we were able to generate the event proxies mentioned earlier, reducing the size of our codebase even more. 


#### Inheritance
In order to extract some common logic between these wrappers, we wrote a WidgetBase super class. This worked fine for a while, until we wanted to create a bindable property on the WidgetBase. It was causing weird behavior.  In addition to this weird behavior, it also increasingly became more difficult to unit test. So we learned the hard way that it's better to use composition than to use inheritance. 


#### Template compilation
One of the nicest features of this plugin has got to be the ability to use Aurelia templates in Kendo controls. We got some help from Telerik on how to approach this, and found that we could leverage the `angular` hook that Kendo controls call whenever they want to have a DOM element compiled. 

After we got that tip from Telerik, we began to search for a way to compile DOM elements (which the angular hook provides us) with Aurelia. We found Aurelia's enhance capability to be a great fit.

When we had gathered all the information about the `angular` hook and Aurelia's enhance capability, it was not difficult to write a [template-compiler](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/blob/2f75abbc876a8e7e5282bfd54a4198bbbc9ba23e/src/common/template-compiler.js). The template-compiler's responsibility is to compile DOM elements whenever a Kendo control asks for it. As every Kendo control calls this hook, Aurelia templates can now be used wherever you can supply a template. 


#### File collisions in the dist folder
Every plugin has a `dist` folder that contains the transpiled code that is downloaded by the users of a plugin, so it is absolutely necessary to have this `dist` folder in the Git repository. The files in this dist folder are generated with the `gulp build` command, which is used a lot during development. The format and content of the `dist` folder could differ per machine. We have seen that different versions of gulp/npm caused the content of these files to be different, even when the source is the same. Whenever someone pushed a change to the `dist` folder, the other developers got file collisions when they tried to pull this change in. This happened quite often and got quite annoying.

After a while we started to look for alternatives. We first tried to add the `dist` folder to the `.gitignore` file, but this didn't work out as we still needed to have the `dist` folder in the Git repository. Then we decided to not push any changes to the `dist` folder by excluding these files from any commit. This was not ideal because we sometimes wanted to push these changes in order to test the plugin in a seperate application.

Then we came up with the idea to create two different `gulp build` commands: one for development and one for releasing. One command builds to the `dist` directory and the other builds to a `dev` directory which we added to the `.gitignore` file. Problem solved!