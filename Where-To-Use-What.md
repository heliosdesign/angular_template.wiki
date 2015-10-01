This document is here to help standardize when to use what type of file or component and where to put it.

##File Organization

###Modules

A module is mostly an organizational technique. It is any feature that is spread across more than one file. Whenever it makes sense, modules should be their own eco-system and should touch other modules as little as possible.

It is important to be flexible and scale up. If a feature is going to be pretty involved, ie have several directives or a bunch of assets, start it as a module. Otherwise just add it to core, and if it becomes larger then make it a module.

##Angular Components

###Views

###Controllers

###Directives

###Services [Service/Factory]

###Values & Constants