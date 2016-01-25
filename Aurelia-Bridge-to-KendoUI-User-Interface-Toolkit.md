#### Metadata

Text rendered in ___italics font___ is not a part of this document - all such formatted sentences are editor's comments

* * *

#### (Draft for the Durandal blog article)

#### Authors
##### Nikolaj Ivancic
##### Charles Pockert
##### Jeroen Vinke

***
### 1. Introduction

This article describes the **motivation** for, the **work** on and the **structure** of the project we named a **bridge** (Image 1 below) to indicate its primary purpose: _to create the interface (an alternative word for a bridge in this context) for Aurelia application developers to KendoUI toolkit_. 

<p align=center>
  <img src="https://cloud.githubusercontent.com/assets/2712405/12531588/83f0066a-c1cc-11e5-9725-5fd8014c29fb.png"></img>
 <br><br>
 Image 1
</p>

This bridge is a structured, configurable collection of JavaScript classes that "wrap" KendoUI native controls, presenting them to the Aurelia developer in the form of **[Aurelia components](http://aurelia.io/docs.html#/aurelia/framework/1.0.0-beta.1.0.8/doc/article/creating-components)**.

We started with the Aurelia standard **[plugin component](https://github.com/aurelia/skeleton-plugin)** as the skeleton for our bridge application, carefully reviewed all **[KendoUI controls](http://demos.telerik.com/kendo-ui/)** and decided to present KendoUI to Aurelia Developers in the form of the **[KendoUI Components catalog](http://aurelia-ui-toolkits.github.io/demo-kendo)**. This **catalog** is an Aurelia application skilfully created to serve several important roles:

- **During the bridge development process it allows the bridge developer to immediately verify the correct function of the "wrapper" code which presents the KendoUI native control.**

- **It continuously shares the status of the project by by providing rich navigation support to present several different ways of using each wrapper to render KendoUI controls (see image 2 below)**

<p align=center>
  <img src="https://cloud.githubusercontent.com/assets/2712405/12531823/a6b3d194-c1d2-11e5-9555-19a7275cd326.png"></img>
 <br><br>
 Image 2
</p>

- **By adding the extensive online help pages with installation instructions,  several tutorials and samples, this catalog can be used as a teaching tool (Image 3 below):**

<p align=center>
  <img src="https://cloud.githubusercontent.com/assets/2712405/12539737/3a594222-c2c7-11e5-97fd-8a37979e95ef.png"></img>
 <br><br>
 Image 3
</p>

- **Offer a rich set of services that are used to simplify development of new bridges. See more at [Informal definition of the bridge structure and development process](https://github.com/aurelia-ui-toolkits/skeleton-bridge/wiki/Informal-definition-of-the-bridge-structure-and-development-process) and other articles referenced from there**

***

### 2. Why Aurelia

___a) use the data from the **[About page](http://aurelia-ui-toolkits.github.io/demo-kendo/#/about)**___

___b) see whether Rob has something newer to put in this section___


***

### 3. Why KendoUI

___a) use the data from the **[About page](http://aurelia-ui-toolkits.github.io/demo-kendo/#/about)**___

___b) see whether Charles / Jeroen have something better to put in this section___

***

### 4. How did this project start

___I like these below a lot now, once we removed the dry approach to writing this article___

  * (Charles:) I wanted a grid for a project rapidly prototyped in Aurelia. There's no reason why I couldn't pick up Kendo now and start using it in myproject. In fact, Kendo even supports MVVM scenarios using observables that are built into the Kendo framework. However, these mechanisms do not integrate with Aurelia without the help of some plugin interface. You would need to use jQuery selectors to find your target element and initialize your widgets in JavaScript.    
  * (Jeroen): I used Kendo controls in a rather large ERP application (built on top of Aurelia) and noticed the large amount of code it took to instantiate even a simple Kendo control. I first created a couple of wrappers for these controls myself but then noticed that Charles was doing this as well. Charles and I wanted to team up and create this plugin but never really took the initiative until Nikolaj brought us together.
  * (Nik) some 8 years ago, I wrote a complex Silverlight application using KendoUI as the user interface toolkit. Naturally once I discovered Aurelia and decided that this where I stay for a long time, my first move was to find out the means of getting hold of KendoUI in this new context.

***

### 5. Motivations behind this project

All three developers (Charler, Jeroen and Nik) discovered Aurelia the same way: after getting disappointed with the slow pace of evolution of Angular we all got excited hearing the news that Rob Eisenberg of Caliburn Micro fame (which we all knew) is joining Angular team. Then, after a pretty long wait for Angular 2.0, we got hold of two pieces of news: Angular 2.0 is not going to be what we hoped for and more importantly, Rob left the Angular team and announced Aurelia - which we recognized in a few days as the framework we all waited for.

The problem with Aurelia, however, was that it was very new. Don't get us wrong, the framework was impressive and really easy to work with, but it was lacking any out-of-the-box UI components. Rather than waiting to see someone else provide such UI components and having sufficiently good experience with KendoUI we decided to take a plunge and try create a bridge that would make KendoUI controls shine as Aurelia Components. 

Take the following example that briefly explains our intentions

**In KendoUI native programming model, Kendo grid layout is defined in the view model (JavaScript):**

```
$(element).kendoGrid({
 columns: [
   { field: "CustomerId", template: "Customer: ${ CustomerId }" },
   { field: "CustomerName", template: "${ CustomerName }" }
 ];
});
```

**We want to express the same information as Aurelia:**

```
<k-grid>
  <k-col field="CustomerId">Customer: ${ CustomerId }</k-col>
  <k-col field="CustomerName">${ CustomerName }</k-col>
</k-grid>
```

This latter approach is more declarative and easier to visualize / understand. It also sits in the correct place in the MV* model -- and all these improvements are the consequences of using Aurelia's powerful **[binding](https://github.com/aurelia/binding)** and **[templating](https://github.com/aurelia/templating)** features.


***
### 6. Some interesting problems we encountered

- ___Writing a lot of very repetitive code was depressing (result: automatic generation of bindings)___
- ___Using inheritance was not good: we learned that only when discovered that bindables are failing on derived controls___
- ___learning from angular-kendo integration code___
- ___starting the second (Aurelia Materialize) bridge was still a pain (result [plugin-builder](https://github.com/aurelia-ui-toolkits/plugin-builder)___
- ___creating the [Bridge catalog application](http://aurelia-ui-toolkits.github.io/demo-kendo/#/samples/grid/basic-use) manually (from the bridge's embedded application) to be hosted in GitHub with proper use of [Aurelia bundler](https://github.com/aurelia/bundler) was a major pain, where Jeroen was the brave victim (result - bridge infrastructure now supports this deployment automatically.___
- ...
- ___add everything of interest that i forgot___

***
### 7. Some interesting problem we solved

___Charles, Jeroen - please attack this section with vigor.___