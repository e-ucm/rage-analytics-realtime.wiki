Deployment can be quite easy if you follow these steps.


### Some dependencies ###

Before we start running some scripts you will need to have installed [Maven](https://maven.apache.org/index.html).

#### Maven ####

Start by downloading the [current stable Maven release](https://maven.apache.org/download.cgi) and reading through the [installation guide](https://maven.apache.org/install.html).

#### Install ####

`mvn clean install`

Will automatically download and install all the additional [dependencies](https://github.com/e-ucm/rage-analytics-realtime/blob/master/pom.xml#L19) required by this module. This command will also compile a `.jar` file inside the automatically generated `/target` folder in the root of the project. E.g. `/target/realtime-jar-with-dependencies.jar`.

This file will need to be linked with the [Rage Analytics Backend module](https://github.com/e-ucm/rage-analytics-backend).

#### Test ####

`mvn clean test`

If you want to [contribute](https://github.com/e-ucm/rage-analytics-realtime/wiki/Contributing) with pull requests you should always run this command prior to creating the pull request to assure that your changes haven't broken any tests. [Travis CI](https://travis-ci.org/e-ucm/rage-analytics-realtime) will automatically do this for you when the pull request is created. If the tests aren't passed successfully the pull request will not be considered ready and won't be accepted.

You can start using the `realtime-jar-with-dependencies.jar` with the following commands: 

1. `storm jar realtime-jar-with-dependencies.jar es.eucm.gleaner.realtime.RealTime <someId>`. This command will create and submit the [module topology](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/gleaner/realtime/topologies/RealtimeTopology.java) for realtime analysis. More info. about topologies can be found [here](https://storm.apache.org/documentation/Tutorial.html).
2. `storm kill <someId>`. Kills a previously created topology.

Congratulations, you've finished deploying rage-analytics-realtime module!