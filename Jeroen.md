## Technical aspects
During the development of the aurelia-kendoui-bridge we encountered many problems (read: challenges) which needed to be solved. We want to explain some of these issues and the solutions we found.

### Angular-kendo
In the first weeks of the development we noticed that Telerik has integrated Kendo with Angular.We looked into this integration and noticed that it did a lot of things we were also aiming for. We were able to discover a couple of cool tricks they used and found these to be a good fit for our implementation.


### @bindable properties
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

We wondered if Kendo had a list of properties from which we could generate these properties. After looking in the source files of Kendo, we found what we were looking for. 

 ![imgur](https://i.imgur.com/CREDIEz.png)

Because Aurelia is open source, we were able to take a peek into the implementation of the [`@bindable` ](https://github.com/aurelia/templating/blob/d02ac893c3e45dcf08d4098ca86f13115ee45c5a/src/decorators.js#L83-L109) decorator, and create a [@generateBindables](
https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/blob/343767e7fe5e484e80d1541a28e7a8e75f52cf70/src/common/decorators.js#L11-L37) decorator. The code became much cleaner:

![imgur](https://i.imgur.com/qN1Is1e.png)


### Template compilation
One of the nicest features of this plugin has got to be the ability to use Aurelia templates in Kendo controls. We got some help from Telerik on how to approach this, and found that we could leverage the `angular` hook that Kendo controls call whenever they want to have a DOM element compiled. 

After we got that tip from Telerik, we began to search for a way to compile DOM elements (which the angular hook provides us) with Aurelia. We found Aurelia's enhance capability to be a great fit.

When we had gathered all the information about the `angular` hook and Aurelia's enhance capability, it was not difficult to write a [template-compiler](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/blob/2f75abbc876a8e7e5282bfd54a4198bbbc9ba23e/src/common/template-compiler.js). The template-compiler's responsibility is to compile DOM elements whenever a Kendo control asks for it. As every Kendo control calls this hook, Aurelia templates can now be used wherever you can supply a template. 



## Control implementation
We have extracted most of the common logic into a different class (the `WidgetBase`). This, combined with the `@generateBindables` decorator and the `TemplateCompiler`, allows us to keep the code of the individual wrapper to a minimum. For example, below is the actual implementation of the Button wrapper.

	import {customAttribute, bindable, inject} from 'aurelia-framework';
	import {WidgetBase} from '../common/widget-base';
	import {generateBindables} from '../common/decorators';
	import 'kendo-ui/js/kendo.button.min';
	
	@customAttribute('k-button')
	@generateBindables('kendoButton')
	@inject(Element, WidgetBase)
	export class Button {
	
	  @bindable options = {};
	
	  constructor(element, widgetBase) {
	    this.element = element;
	    this.widgetBase = widgetBase
	                        .control('kendoButton')
	                        .linkViewModel(this)
	                        .setDefaultBindableValues();
	  }
	
	  bind(ctx) {
	    this.$parent = ctx;
	
	    this.recreate();
	  }
	
	  recreate() {
	    this.kWidget = this.widgetBase.createWidget({
	      element: this.element,
	      parentCtx: this.$parent
	    });
	  }
	
	  detached() {
	    this.widgetBase.destroy(this.kWidget);
	  }
	}

And it is used like this:

	<button k-button="k-icon: ungroup;" k-on-click.delegate="doSomething()">Kendo UI Button</button>
