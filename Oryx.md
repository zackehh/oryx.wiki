# What is Oryx?

Oryx is a small library designed to speed up Node.js (Express) application development in a moderately un-opinionated way. It began as a personal utility to remove the manual loading of routes from application development, and slowly developed into allowing the use of models in order to further aid in route creation. Above all else, Oryx is convenient. 

# Why use Oryx?

For better or worse, I typically find that the applications I work on are designed around an API with very little frontend work. As such, it typically doesn't warrant any of the larger frameworks some of you may love. Having said this, there is an overhead in bringing a vanilla Express app up to speed before even starting on the application-specific design - mainly relating to route loading, or the potential to create and use schemas when interacting with a database.

Oryx aims to solve this bridge by allowing for loading up a model-based application, and autoloading a potentially versioned API (neither rely on the other). Using a proven ORM ([Waterline](https://github.com/balderdashy/waterline)), and an even more proven base framework ([Express](http://expressjs.com/)), Oryx takes away the pain of getting an application to the point of project-specific logic, without the overhead of heavyweight frameworks.