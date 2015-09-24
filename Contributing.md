Contributing to rage-analytics-backend is easy:

* Fork rage-analytics-backend on http://github.com/e-ucm/rage-analytics-realtime
* Hack away and send a pull request on Github!

### Running & Testing ###

After forking the repository you must execute the following command:
    `mvn clean install`.

This will generate the necessary configuration files for running and testing the module. If all tests have successfully passed, you should have a `realtime-jar-with-dependencies.jar` file inside the `/target` folder. 

You should take a look at a more detailed [deployment guide](https://github.com/e-ucm/rage-analytics-realtime/wiki/Deployment).

### API Changes & Additions ###

Don't forget to add the proper tests to the recent changes and additions. Our tests are located in [/test](https://github.com/e-ucm/rage-analytics-realtime/tree/master/src/test) folder and are executed using [Maven](https://maven.apache.org/).

Keep in mind that rage-analytics-realtime is lincesed under the [Apache 2.0 license](http://en.wikipedia.org/wiki/Apache_License) before you decide to do code contributions.

### Code Style ###

A few things we'd rather not like to see:

* Underscores in any kind of identifier
* [Hungarian notation](http://en.wikipedia.org/wiki/Hungarian_notation)
* Prefixes for fields or arguments
* Curly braces on new lines

If you modify an existing file, follow the style of the code in there.

If you create a new JavaScript file, please add at least some documentation that explains the usage and scope of the file. You can omit documentation for methods that are self-explanatory.

### Git ###

Pull requests for the master repository will be checked by at least one core contributor before inclusion. We may reject your pull requests to master if we do not deem them to be ready or fitting. Please don't take offense in that case. We need to make sure things stay somewhat sane and stable.

rage-analytics-realtime uses a forked public project methodology. [Here is a concise tutorial](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project#Forked-Public-Project) to help you get aquainted with the relevant Git commands for this project type. 

Before you leave check out this [Programming Best Practices Quotes](https://github.com/thomasdavis/best-practices) for developers from around the web.