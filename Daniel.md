The text below the horizontal rule is the original post. I'll keep it here as notes.

# More to come
Even though we released the kendo plugin, we are not done yet and have more plans for the future. We have set up an infrastructure with which we (or others) are able to rapidly prototype new bridges.
As a first example the [aurelia-materialize-bridge](https://github.com/aurelia-ui-toolkits/aurelia-materialize-bridge) is currently in development by a single person for only 9 days and has almost caught up with the Aurelia KendoUI bridge where three developers are working a lot for 3-4 months already





***
I will be writing mostly about Materialize bridge and how the infrastructure helped me. Of course, please pick any content as you see appropriate since the article will be about the KendoUI bridge. :smile:

# 1. Introduction

I actually like it as it is. One note, though..
> (the Aurelia Materialize Bridge currently under development by a single person, has almost caught up with the Aurelia KendoUI bridge where three developers are working a lot for 3-4 months already)

My first commit was on January 15 - we could emphasize the time saved using the skeleton bridge by mentioning that timeframe compared to the 3-4 months. So as of today:

(the Aurelia Materialize Bridge currently under development by a single person for only 9 days, has almost caught up with the Aurelia KendoUI bridge where three developers are working a lot for 3-4 months already)

# 2. Problem definition

Coming from a Durandal background I have been watching the progress on Aurelia with great interest and I started to look for something I could actually do using Aurelia to try it out. At the same time I have been looking for a Material design implementation which I could use for a rewrite of a Durandal application at work.

So a perfect fit at that time was: use the skeleton-navigation project to create some components wrapping a Material design implementation. At first this implementation was Material Design Lite but I soon noticed that its feature set was too limited for my actual use-case.

I have seen Materialize before and then found a predecessor of aurelia-materialize-bridge. Hanging out in Gitter chat I got into a conversation with @adriatic and @JeroenVinke telling me of their plans to start development of the materialize bridge as soon as they finished an infrastructure for bridge developers.

# 3. Problem solution

I could start right off the bat with a skeleton bridge that combines the Aurelia bridge itself with a catalog app showing components of that bridge. The first task was clear: write components which serve to implement the catalog app using the wrapped framework - Materialize in this case.

The infrastructure provided is a great tool to implement one component at a time and at the same time confirm it's working properly.

# 4. Solution details

# 5. Demo

The catalog's project-status implemented in Material design:

![The catalog's project-status implemented in Material design](https://files.gitter.im/aurelia-ui-toolkits/aurelia-materialize-bridge/QcaS/blob)

Waves effect sample page:

![](http://i.imgur.com/nlzZB2w.png)

Doc viewer:

![](http://i.imgur.com/iM0veMZ.png)