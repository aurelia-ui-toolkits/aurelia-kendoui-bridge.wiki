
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

## Integration process overview

Let's start with the definition of the **[Aurelia KendoUI Plugin](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin)** internal structure.


<p align=center>
  <img src="http://i.imgur.com/G0mOYfJ.png"></img>
</p>


### 1. Plugin side
For each KendoUI Control create a folder, named the same as the control (like `src/button` ) and create the code for either Custom Attribute, Custom Element or both - as shown in the **[Appendix](#appendix)** for the Button Custom Attribute. 

### 2. Embedded applicatation side
(see also **[How to build and use aurelia kendoui plugin](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/How-to-build-and-use-aurelia-kendoui-plugin)**)


***

## Details of the integration process


Note that the rendering of all integrated controls is done by the "Embedded Sample Application" shown on the screenshot above - so that the the developer can instantly verify correctness of his implementation, or debug the code if needed.

In addition the same "embedded application" is accessible as http://aurelia-ui-toolkits.github.io/demo-kendo/#/button

The process of adding a new KendoUI control is illustrated next using the KendoUI button control as the example.

***

### Step 1 adding the Button related files to the "embedded application"

#### 1.1 

Add the `button` folder to the `sample/src` folder

#### 1.2

Create three pairs of HTML/JS files (views and vide models):
- `api.html` and `api.js`
- `basic-use.html` and `basic-use.js`
- `images.html` and `images.js`

which create the `sidebar` for rendering the selection of various button use cases

<p align=center>
  <img src="http://i.imgur.com/WFCDYRR.png"></img>
</p>


***

## <a name="appendix"></a>  Appendix

Definition of the **`au-kendo-button`** Custom Attribute class:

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
