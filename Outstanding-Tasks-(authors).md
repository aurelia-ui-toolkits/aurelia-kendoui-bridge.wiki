# Outline

#### Section Outline (need to assign to people)
**Charles**

* Introduction to Aurelia 
  * If you are here you probably already know what Aurelia is - if not, quick summary with links (Aurelia.io, videos, examples etc)

**Charles**

* Introduction to what Kendo is
  * there is a CORE and PRO version which our plugin both support

**Everyone**

* Motivations behind writing the plugin
  * (Charles:) I wanted a grid for a project a rapidly prototyped in Aurelia
    * Wrote a native grid but decided it wouldn't have the enterprise level features you get out of the box with Kendo
  * (Jeroen): I used Kendo controls in a rather large ERP application (built on top of Aurelia) and noticed the large amount of code it took to instantiate even a simple Kendo control. I first created a couple of wrappers for these controls myself but then noticed that Charles was doing this as well. Charles and I wanted to team up and create this plugin but never really took the initiative until Nikolaj brought us together.

**Rob & someone from our side**
* Why not just use jQuery/Kendo
  * Kendo templating can't really talk to Aurelia without some tricks, plus the syntax isn't as clean
  * Aurelia's binding system is nice
  * Keeping concerns in the right place (everyone says View is presentation layer but Kendo examples have column setup n the viewmodel etc)

**Nik (I believe this was Niks ambition)**
* Explain how the above birthed the idea for a "bridge" plugin that allows you to wrap jQuery (or any js) widgets in Aurelia bindings/syntax to make it easier to implement other frameworks

**Charles**
* Explain some of the problems we wanted to solve with the dev environment/speed of development (the combined test/dev environment)
  * Originally Patrick Walters showed an example of a self-hosted plugin (using Browsersync routing) and we went a bit further with it. Note: this was (and still is) in the aurelia-validation repository
  * Explain the features of the bridge system

**Jeroen/Nik**
* Explain some of the technical aspects in more detail (e.g. tricks used to generate the bindings that Jeroen created, issues with different approaches like bindables failing on derived controls)
  * we got a lot of inspiration from the angular-kendo integration
  * generate bindable properties
  * template compiler

**Jeroen**
* Example control implementation

**Thanood**
* Reference the Materialize bridge which has been rapidly prototyped due to bridge