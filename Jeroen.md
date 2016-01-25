### Some interesting problems we encountered

#### Repetitive code
After implementing the first few wrappers, we started to see a pattern emerge. Our code contained a lot of `@bindable` property declarations in order to expose Kendo's API to Aurelia's binding system:

	export class Grid {
	
	  @children('au-col') columns;
	
	  @bindable autoBind = true;
	  @bindable columnMenu;
	  @bindable dataSource;
	  @bindable editable;
	  @bindable filterable;
	  @bindable group;
	  // .. and more

That wasn't all - our wrappers also contained what we called *"event proxies"* which delegate events raised by the Kendo control. Before the optimizations, we had to write an event proxy for every event in every wrapper:
	
	cancel: (e) => fireKendoEvent(this.element, 'cancel', e),
	change: (e) => fireKendoEvent(this.element, 'change', e),
	columnHide: (e) => fireKendoEvent(this.element, 'column-hide', e),
	columnLock: (e) => fireKendoEvent(this.element, 'column-lock', e),
	columnUnlock: (e) => fireKendoEvent(this.element, 'column-unlock', e),
	columnMenuInit: (e) => fireKendoEvent(this.element, 'column-menu-init', e),
	columnReorder: (e) => fireKendoEvent(this.element, 'column-reorder', e),
	columnResize: (e) => fireKendoEvent(this.element, 'column-resize', e),
	// .. and more

It's safe to say that this was not optimal. If we missed an event or the Kendo API changed we would need to issue a new version of the plugin. 

A more robust approach was necessary. 

Fortunately, the Kendo source contains a list of properties from which we can generate part of the wrapper implementation:

 ![imgur](https://i.imgur.com/CREDIEz.png)

This gives us all possible properties and their default values for each Kendo control.

Because Aurelia is open source, we were able to take a peek into the implementation of the [`@bindable` ](https://github.com/aurelia/templating/blob/d02ac893c3e45dcf08d4098ca86f13115ee45c5a/src/decorators.js#L83-L109) decorator, and create a [@generateBindables](
https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/blob/343767e7fe5e484e80d1541a28e7a8e75f52cf70/src/common/decorators.js#L11-L37) decorator. This makes the code much cleaner:

![imgur](https://i.imgur.com/qN1Is1e.png)

The event proxies mentioned earlier are also generated, reducing the size of our codebase even more and ensuring that the plugin is resilient to future API changes.

#### Inheritance
In order to extract some common logic between these wrappers, we started with a `WidgetBase` super class. This worked fine for a while, until we wanted to create a `@bindable` property on the `WidgetBase` to expose certain properties. 

This caused some very strange behavior - [Aurelia doesn't yet support `@bindable` decorators on super classes.](https://github.com/aurelia/templating/issues/249)

In addition, it became increasingly difficult to unit test. 

The current implementation uses a composition based approach. `WidgetBase` still exists as a property on each wrapper, encapsulating any common functionality.

#### Template compilation
One of the nicest features of this plugin has got to be the ability to use Aurelia templates in Kendo controls. We got some help from Telerik on how to approach this, and found that we could leverage the `angular` hook that Kendo controls call whenever they want to have a DOM element compiled. 

After we got that tip from Telerik, we began to search for a way to compile DOM elements (which the angular hook provides us) with Aurelia. We found Aurelia's enhance capability to be a great fit.

When we had gathered all the information about the `angular` hook and Aurelia's enhance capability, it was not difficult to write a [template-compiler](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/blob/2f75abbc876a8e7e5282bfd54a4198bbbc9ba23e/src/common/template-compiler.js). The template-compiler's responsibility is to compile DOM elements whenever a Kendo control asks for it. As every Kendo control calls this hook, Aurelia templates can now be used wherever you can supply a template. 


#### File collisions in the dist folder
Every plugin has a `dist` folder that contains the transpiled code that is downloaded by the users of a plugin, so it is absolutely necessary to have this `dist` folder in the Git repository. 

The files in this dist folder are generated with the `gulp build` command, which is used a lot during development. The format and content of the `dist` folder can differ per machine. Different versions of gulp/npm can cause the content of these files to be different, even when the source is the same. 

Whenever someone pushed a change to the `dist` folder, the other developers were getting file collisions when they tried to pull the changes in. This happened quite often and got quite annoying.

After a while we started to look for alternatives. We first tried to add the `dist` folder to the `.gitignore` file, but this didn't work out as we still needed to have the `dist` folder in the Git repository. Then we decided to not push any changes to the `dist` folder by excluding these files from any commit. This was not ideal because we sometimes wanted to push these changes in order to test the plugin in a seperate application.

Then we came up with the idea to create two different `gulp build` commands: one for development and one for releasing. One command builds to the `dist` directory and the other builds to a `dev` directory which we added to the `.gitignore` file. Problem solved!