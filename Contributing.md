There are many ways you can contribute to the project:
* by opening issues for existing **bugs** in the project
* by adding new **features/capabilities** to the library
* by **benchmarking** some of the capabilities of the library and providing the results!
* by letting us know if you are using the library in production (and **your experience**)

The library operates under a CI/CD model. Every pull-request is automatically built by TravisCI and a set of code coverage and quality tests are being performed, before being approved. So, in order to contribute a bug-fix or a feature:
* make sure that you can build successfully the project, without breaking existing tests
* make sure you have added sufficient unit testing (& be prepared to justify any missing scenario) for new code
* make a pull request and wait for someone to review it, we try to be as responsive as possible :)

A final tip for adding new features to the library:
* The library makes extensive use of the the Decorator design pattern. So, please try to comply with this design decision, by implementing your new capability as a new ServiceCall and then adding it in the Builder.
* Feel free to open an issue for a missing feature, so that we can first have a fruitful discussion about it. This will help both you and us making potential design decisions, making the pull-request review much smoother.