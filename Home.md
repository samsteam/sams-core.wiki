## Sams-Core
### Some Awsome Memory Scheduler

#### Motivation
Ever since we took _"Introducción a los sistemas operativos"_ (Introduction to the Operative Systems) at _"Universidad Nacional de La Plata (UNLP)"_ we were interested in how the OS manages it's pages and how complex does it is.

This project surges from the lack of a _tool_ that would easily emulate the **OS Memory Scheduling** in the context of some practices we had at the university. Since we couldn't validate our answers were right and all exersices were made in paper, we said: let's make it!

#### Technologies
So we wanted this _tool_ to be available for everyone, with that premise we thought that ```Javascript``` (more specifically **NodeJS**) would fit well the cross-plataform role.

As we started planning and designing _**SAMS**_ we realized that we would need something to facilitate us the use of _Object Oriented Programming based in classes_ (since ES6 wasn't yet available and we weren't used to prototype-based inheritance either), that's when we found [CocktailJS](https://github.com/CocktailJS/cocktail).

> [CocktailJS](https://github.com/CocktailJS/cocktail) is a small library for NodeJS to help developers defining classes and modules in a better, more readable and organised way. It also explores other technics to reuse code such as Annotations, Traits and Talents.


All code in the core of _**SAMS**_ is written using [Cocktail](https://github.com/CocktailJS/cocktail) annotations and the founder himself (@elmasse) helped us during the first steps of the application.

The testing was driven by [Mocha](https://github.com/mochajs/mocha) which integrated well in our development since it's easy to install and use.

> [Mocha](https://github.com/mochajs/mocha) is a feature-rich JavaScript test framework running on Node.js and the browser, making asynchronous testing simple and fun. Mocha tests run serially, allowing for flexible and accurate reporting, while mapping uncaught exceptions to the correct test cases. Hosted on GitHub.
