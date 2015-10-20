The article [KendoUI control componentization](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/wiki/KendoUI-control-componentization) defines the top level categorization of KendoUI controls:

1. Controls that are "input powered" are componentized using **custom attributes**.
1. Controls that are NOT "input powered" are componentized using custom controls**.

This article should clarify the second level categorization applied to Controls that are NOT "input powered" (case 2. above).

Using two well known KendoUI controls - button and grid (both of which require the use of custom controls) explain the differences in approach (for example, **[this grid](https://github.com/charlespockert/aurelia-bs-grid)** uses the dynamic creation of custom elements where Aurelia HTML compiler plays a significant role), where **[that grid](https://github.com/aurelia-widgets/aurelia-kendoui/blob/master/src/components/grid.js)** does not not use the compiler)

How should we implement a simple KendoUI control like **[button](http://demos.telerik.com/kendo-ui/button/index)**, given the above paragraph ? How about the most complex one - **[scheduler](http://demos.telerik.com/kendo-ui/scheduler/index)**?