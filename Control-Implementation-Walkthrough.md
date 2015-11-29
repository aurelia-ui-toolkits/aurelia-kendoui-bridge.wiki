
This guide walks through the implementation of a simple Kendo UI control. Check the document **[How to build and use aurelia kendoui plugin](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/How-to-build-and-use-aurelia-kendoui-plugin)** for more information on how the **[plugin itself](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin)** is constructed and organized

## Top level categorization 

KendoUI controls are **integrated** with  Aurelia using either `Custom Attributes` or `Custom Element` approach. In order to do that we need to know when to use either approach. A simple rule of thumb is this

##### If the KendoUI control is a "sub-class" of an HTML `<input` control (button being a good example) we will use the `Custom Attributes` approach. In all other cases, we will use the `Custom Element` (likely combined with `Custom Attributes`) approach.

***

### Example:  KendoUI Button control

In the Kendo development model, a button is rendered using a code sample like this:
```
<button id="primaryTextButton" class="k-primary">Primary Button</button>
...
<script>
    $(document).ready(function () {
        $("#primaryTextButton").kendoButton();
    });
</script>
``` 

In the matching Aurelia development model, this same effect is achieved as
```
<button au-kendo-button class="k-primary">Primary Button</button>
```
where the **au-kendo-button** attribute is an **Aurelia Custom Attribute class** shown in the **Appendix** of this document.

The screen-shot below is taken from the Kendo-Demo application that shows all KendoUI controls integrated with Aurelia.<button au-kendo-button class="k-primary">Primary Button</button>

![](http://i.imgur.com/wowTxLI.png)

***

## Step by step Kendo control integration process

In order to make this process easier to follow, let's start with the definition of the **[Aurelia KendoUI Plugin](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin)** internal structure.


<p align=center>
  <img src="http://i.imgur.com/G0mOYfJ.png"></img>
</p>

***

## Appendix

Definition of the **`au-kendo-button`** Custom Element class:

```javascript
import {customAttribute, bindable, inject} from 'aurelia-framework';
import {pruneOptions} from '../common/options';
import $ from 'jquery';
import 'kendo-ui/js/kendo.button.min';

@customAttribute('au-kendo-button')
@inject(Element)
export class AuKendoButton {

    _component;

    @bindable enable = true;
    @bindable icon;
    @bindable imageUrl;
    @bindable spriteCssClass;

    @bindable options;

    constructor(element) {
        this.element = element;
        this.options = {};
    }

    attached() {
        this._component = $(this.element).kendoButton(this.getOptions()).data('kendoButton');
    }

    detached() {
    	if(this._component)
	        this._component.destroy();
    }

    getOptions() {

        var options = pruneOptions({
            icon: this.icon,
            enable: this.enable,
            imageUrl: this.imageUrl,
            spriteCssClass: this.spriteCssClass
        });

        return Object.assign({}, this.options, options);
    }

    enableChanged(newValue) {
    	if(this._component)
    		this._component.enable(newValue);
    }
}
```

<p align=center>
  <img src=""></img>
</p>
