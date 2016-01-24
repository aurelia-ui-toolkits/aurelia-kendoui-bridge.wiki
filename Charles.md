# Introduction
The Aurelia Kendo Brige is the combined ambition (frustration?) of several people and attempts to bring together the power of Aurelia and [Kendo](http://www.telerik.com/kendo-ui) to allow developers to quickly and easily implement rich functionality in their application. 

One of the main goals was to **maintain the spirit and feel of Aurelia**. This meant leveraging Aurelia's binding system and augmenting the Kendo templating system.

# Kendo
If you've never used Kendo before then [please check it out](http://www.telerik.com/kendo-ui). The [demo showcase](http://demos.telerik.com/kendo-ui/) is also a good place to start.

Kendo offers two licensing models:

#### Kendo Core
A **free (Apache v2 licenced)** cut down version of the Kendo suite.

#### Kendo Pro
A paid package that unlocks the full suite of controls.

We support both of these models, so you can start using some industry leading widgets in your applications right now

# Motivations behind the project

There's no reason why you couldn't pick up Kendo now and start using it in your project. In fact, Kendo even supports MVVM scenarios using *observables* that are built into the Kendo framework. However, these mechanisms do not integrate with Aurelia without the help of the bridge plugin. You would need to use jQuery selectors to find your target element and initialise your widgets in JavaScript.

MVVM (or any MV*) was born from the need to separate concerns and embrace the single responsibility principle (SRP). This allows testable and more easily maintained code.

Aurelia stays true to SRP by allowing a developer to create templates in the HTML **view** and write business logic in the JavaScript **viewmodel** - Aurelia's binding system acts as the *glue* between the two. We wanted to ensure that presentation stuff could be kept in the view and had minimal/no impact on the viewmodel.

This is why we allow you to initialise any Kendo control using a custom element/attribute and allow Kendo to make use of the Aurelia templating system.

Take the following example:

#### Kendo grid layout in the viewmodel
```
$(element).kendoGrid({
 columns: [
   { field: "CustomerId", template: "Customer: ${ CustomerId }" },
   { field: "CustomerName", template: "${ CustomerName }" }
 ];
});
```

#### Initialising in the view

```
<k-grid>
  <au-col field="CustomerId">Customer: ${ CustomerId }</k-col>
  <au-col field="CustomerName">${ CustomerName }</k-col>
</k-grid>
```

The latter is more declarative and easier to visualise/understand. It also sits in the correct place in the MV* model.



# Background bits (use at your own peril!)
After using Angular for a while and experiencing [a whole rollercoaster of emotions](http://fullstack.info/beginning-angularjs/), I was delighted when Google announced Angular 2.0, and even happier when I knew that Rob Eisenberg of Caliburn Micro fame (amongst other things) was working on the development team. In my mind only good things could happen...

However, things didn't quite pan out like that, and a few weeks later (all the way back in January 2015) I got wind of [Aurelia](http://aurelia.io) through the [official Durandal blog](http://blog.durandal.io).

The problem with Aurelia, however, was that it was very new. Don't get me wrong, the framework was impressive and really easy to work with, but it was lacking any *out-of-the-box* UI components.

I was looking for a grid control - so I set about prototyping one (mostly for my own learning), and came up with [this](http://charlespockert.github.io/aurelia-bs-grid-demo/). Unfortunately I didn't have the time to add all the great enterprise features Kendo has, and since I already had a Kendo licence it was a no-brainer; I had to get Kendo talking to Aurelia.

I started experimenting with how to integrate Kendo into Aurelia and it caught the eye of some fellow devs in the gitter channel.

Nikolaj Ivancic brought his own and everyone else's ambitions together and the Aurelia Bridge project was born.

