#### (Draft for the Durandal blog article)

### Aurelia Bridge to KendoUI User Interface Toolkit

* * *

# Authors
#### Nikolaj Ivancic
#### Charles Pockert
#### Jeroen Vinke

***
### 1. Introduction

This article describes the **motivation** for, the **work** on and the **structure** of the project we named a **bridge** (Image 1 below) to indicate its primary purpose: _to create the interface (a alternative word for a bridge in this context) for Aurelia application developers to KendoUI toolkit_. 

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




