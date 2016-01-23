# Title
### Aurelia Bridge to KendoUI PRO User Interface Toolkit

* * *

# Authors
#### Nikolaj Ivancic
#### Charles Pockert
#### Jeroen Vinke

***

# 1. Introduction
##### Describe the factual situation where 1 + 1 = 4 (best part of KendoUI - world's richest collection of UI controls, "married" with world's best front end framework results with exceptional collection of "components" (better form of KendoUI native controls).

This article describes the motivation for and the work on the project we named a **bridge** (Image 1 below) to indicate its primary purpose: to create the interface (a alternative word for a bridge in this context) for Aurelia application developers to KendoUI toolkit. We started with the Aurelia standard **[plugin](https://github.com/aurelia/skeleton-plugin)** component as the skeleton for our bridge application, carefully reviewed all **[KendoUI controls](http://demos.telerik.com/kendo-ui/)** and decided to present KendoUI to Aurelia Developers in the form of the **[KendoUI Components catalog](http://aurelia-ui-toolkits.github.io/demo-kendo)**

<p align=center>
  <img src="https://cloud.githubusercontent.com/assets/2712405/12531588/83f0066a-c1cc-11e5-9725-5fd8014c29fb.png"></img>
 <br><br>
 Image 1
</p>

Presenting the bridge (interface) in the form of a catalog (an Aurelia application) means that we maintain the plugin as a collection of Aurelia wrappers for KendoUI native controls as an integral part of the catalog application, "consuming" these wrapped controls and offering a rich navigation support to inspect all components:

<p align=center>
  <img src="https://cloud.githubusercontent.com/assets/2712405/12531823/a6b3d194-c1d2-11e5-9555-19a7275cd326.png"></img>
 <br><br>
 Image 2
</p>

Each Aurelia KendoUI components is completely described by presenting its **view** and **view model** in the `Code Previev` panel:

<p align=center>
  <img src="https://cloud.githubusercontent.com/assets/2712405/12531855/74c5aefe-c1d3-11e5-9f7c-cbabd2df6a87.png"></img>
 <br><br>
 Image 3
</p>

<p align=center>
  <img src="https://cloud.githubusercontent.com/assets/2712405/12531869/c0d26346-c1d3-11e5-9739-6930258101c2.png"></img>
 <br><br>
 Image 4
</p>


Near real-time sharing of the project's stat
* * *

# 2. Problem definition

##### Describe the initial situation (KendoUI original programming model versus Aurelia programming model and problems that need to be solved in order to convert KendoUI controls to Aurelia components.

* * * 

# 3. Problem solution

##### Present all elements of interest to Aurelia developers (probably by just picking all issues encountered in the Grid, including the most current ones) in an overview form - few paragraphs per such element.

* * *

# 4. Solution details

##### Present details of selected parts of the solution.

# 5. Demo

##### Show several screenshots (with appropriate comments) - describe the most interesting aspects of the (plugin, catalog) union and the benefits of that approach for both application and bridge developers.

- grid usage
- aurelia templating syntax in Kendo controls
- perhaps something about conventions? `k-` and `k-on-`
- supports both Kendo PRO and Kendo CORE

