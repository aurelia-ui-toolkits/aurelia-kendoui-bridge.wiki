# Title
### Aurelia Bridge to KendoUI ~~PRO~~ User Interface Toolkit

* * *

# Authors
#### Nikolaj Ivancic
#### Charles Pockert
#### Jeroen Vinke

***

# Outline

#### Section Outline (need to assign to people)
* Introduction to Aurelia 
  * If you are here you probably already know what Aurelia is - if not, quick summary with links (Aurelia.io, videos, examples etc)
* Introduction to what Kendo is
  * there is a CORE and PRO version which our plugin both support
* Motivations behind writing the plugin
  * (Charles:) I wanted a grid for a project a rapidly prototyped in Aurelia
    * Wrote a native grid but decided it wouldn't have the enterprise level features you get out of the box with Kendo
  * (Jeroen): I used Kendo controls in a rather large ERP application (built on top of Aurelia) and noticed the large amount of code it took to instantiate even a simple Kendo control. I first created a couple of wrappers for these controls myself but then noticed that Charles was doing this as well. Charles and I wanted to team up and create this plugin but never really took the initiative until Nikolaj brought us together.
* Why not just use jQuery/Kendo
  * Kendo templating can't really talk to Aurelia without some tricks, plus the syntax isn't as clean
  * Aurelia's binding system is nice
  * Keeping concerns in the right place (everyone says View is presentation layer but Kendo examples have column setup n the viewmodel etc)
* Explain how the above birthed the idea for a "bridge" plugin that allows you to wrap jQuery (or any js) widgets in Aurelia bindings/syntax to make it easier to implement other frameworks
* Explain some of the problems we wanted to solve with the dev environment/speed of development (the combined test/dev environment)
  * Originally Patrick Walters showed an example of a self-hosted plugin (using Browsersync routing) and we went a bit further with it. Note: this was (and still is) in the aurelia-validation repository
  * Explain the features of the bridge system
* Explain some of the technical aspects in more detail (e.g. tricks used to generate the bindings that Jeroen created, issues with different approaches like bindables failing on derived controls)
  * we got a lot of inspiration from the angular-kendo integration
  * generate bindable properties
  * template compiler
* Example control implementation
* Reference the Materialize bridge which has been rapidly prototyped due to bridge


# 1. Introduction and basic features

This article describes the motivation for and the work on the project we named a **bridge** (Image 1 below) to indicate its primary purpose: to create the interface (a alternative word for a bridge in this context) for Aurelia application developers to KendoUI toolkit. We started with the Aurelia standard **[plugin](https://github.com/aurelia/skeleton-plugin)** component as the skeleton for our bridge application, carefully reviewed all **[KendoUI controls](http://demos.telerik.com/kendo-ui/)** and decided to present KendoUI to Aurelia Developers in the form of the **[KendoUI Components catalog](http://aurelia-ui-toolkits.github.io/demo-kendo)**.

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

Each Aurelia KendoUI component (Grid on this case) is completely described by presenting its **view** and **view model** in the `Code Previev` panel:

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

Internally, we use this same catalog application as a mini "bridge development environment" described **[here](https://github.com/aurelia-ui-toolkits/skeleton-bridge/wiki/Informal-definition-of-the-bridge-structure-and-development-process)**. While this concept warrants its own article, we are not going to more details other than stating that it dramatically reduces the process of creating a new bridge (the **[Aurelia Materialize Bridge](https://github.com/aurelia-ui-toolkits/aurelia-materialize-bridge)** currently under development by a single person, has almost caught up with the Aurelia KendoUI bridge where three developers are working a lot for 3-4 months already).

To further increase the utility of this catalog application we also define several different installation alternatives, which mainly depend on application developer's preferences for acquiring KendoUI license from Telerik - including the installation of the open source **[Kendo-Core](http://www.telerik.com/kendo-ui/open-source-core)** subset of **[KendoUI PRO](http://www.telerik.com/purchase/kendo-ui)**.

Finally the **[Aurelia KendoUI components catalog application](http://aurelia-ui-toolkits.github.io/demo-kendo)** application offers complete set of **[Online Help documents](http://aurelia-ui-toolkits.github.io/demo-kendo/#/help)**, including **[Application Developers tutorials](http://aurelia-ui-toolkits.github.io/demo-kendo/#/help/docs/app_developers_tutorials/1._introduction)** and **[Bridge developers tutorials](http://aurelia-ui-toolkits.github.io/demo-kendo/#/help/docs/bridge_developers_tutorials/1._introduction)**.
* * *

# 2. Problem definition

##### Describe the initial situation (KendoUI original programming model versus Aurelia programming model and problems that need to be solved in order to convert KendoUI controls to Aurelia components.

* * * 

# 3. Problem solution

##### Use the content of the section above, describe that implementation overview of a selected KendoUI control (Grid).

List of relevant articles

- http://aurelia-ui-toolkits.github.io/demo-kendo/#/help/docs/bridge_developers_tutorials/6._grid_component


* * *

# 4. Solution details

##### Present details of selected parts of the solution.

# 5. Demo

##### Show several screenshots (with appropriate comments) - describe the most interesting aspects of the (plugin, catalog) union and the benefits of that approach for both application and bridge developers.

- grid usage
- aurelia templating syntax in Kendo controls
- perhaps something about conventions? `k-` and `k-on-`
- supports both Kendo PRO and Kendo CORE

