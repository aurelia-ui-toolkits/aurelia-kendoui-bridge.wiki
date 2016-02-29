## Executive summary
(copied from [aurelia-kendoui-plugin demo site](https://github.com/aurelia-ui-toolkits/demo-kendo/blob/master/README.md#aurelia-kendoui-plugin-demo-site))

#### How to run
1. `npm install`
2. `jspm registry create kendo jspm-git`
 1. base URL: **https://bower.telerik.com**
 2. Set advanced configurations? **yes**
 3. Would you like to use the default git repository suffix (.git)? **yes**
 4. Disable shallow git clones? **no**
 5. Enable authentication? **yes**
 6. Enter your Telerik credentials
3. `jspm install`
4. `gulp watch`

#### pre-deploy checklist
1. update the [about page](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/sample/src/about/about.html#L93-L203) with the current status of control development

#### How to deploy from [sample folder](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/tree/master/sample) of the [bridge](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge)
1. remove the `src`, `styles` and `images` folder from the `demo-kendo` repository
2. copy from the aurelia-kendoui-plugin/sample folder, the `src`, `styles`, and `images` folder over to `demo-kendo`
3. update the plugin: `jspm install aurelia-kendoui-bridge`
4. run `gulp watch` and verify that everything runs correctly, and that there are no errors in the console
5. `gulp deploy`
6. **push changes to the github repo**

***

## Detailed instructions

### Introduction

As indicated [above](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/wiki/Creating-the-gh-hosted-Catalog-app#how-to-deploy-from-sample-folder-of-the-bridge) the [Aurelia KendoUI Catalog](http://aurelia-ui-toolkits.github.io/demo-kendo) application is created from the [sample folder](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/tree/master/sample) of the [aurelia-kendoui-bridge](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge) repository instantiated as a standalone Aurelia application hosted on GitHub via gh-pages. In order to preserve the complete infrastructure needed to run such **standalone** application, it is maintained in it's own repository named [demo-kendo](https://github.com/aurelia-ui-toolkits/demo-kendo).

### [Step 1](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/wiki/Creating-the-gh-hosted-Catalog-app#how-to-run)
**A** Create a clone of the [demo-kendo](https://github.com/aurelia-ui-toolkits/demo-kendo) repository on your development computer

**B** Go through the steps 1., 2., 3. and 4. described [above](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/wiki/Creating-the-gh-hosted-Catalog-app#how-to-run). The last step `gulp watch` is used to verify that the Catalog app as cloned from the repository works correctly:

<p align=center>
  <img src="https://cloud.githubusercontent.com/assets/2712405/13409156/98e89938-deff-11e5-8f32-acbed76cebbc.png"></img>
 <br><br>
</p>

***

### [Step 2](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/wiki/Creating-the-gh-hosted-Catalog-app#how-to-deploy-from-sample-folder-of-the-bridge)

(The single instruction at [pre-deploy checklist](https://github.com/aurelia-ui-toolkits/demo-kendo#pre-deploy-checklist)
is folded into this section)
