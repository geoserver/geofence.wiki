# REST integration tests

The tests in ``src/services/modules/rest/client`` will be skipped if a test server instance is not found.

In order to run the test server instance:

- go to ``src/services/modules/rest/test``
- run
      
         mvn jetty:run

Then rebuild (or run the test goal) in the rest client module:

- go to ``src/services/modules/rest/client``
- run
      
         mvn clean install

  and make sure the ``ConnectException`` stack traces are not dumped.


# GeoServer integration

The tests in the GeoServer community module ``src/community/geofence`` will be skipped if no test server instance is found; this message will be printed for each skipped test:

        Skipping test in AccessManagerTest as GeoFence service is down: in order to run this test you need the services to be running on port 9191

In order to run the test server instance:

- go to the GeoFence module ``src/services/core/webtest``
- run
      
         mvn jetty:run

Then rebuild (or run the test goal) in the ``geofence`` community module:

- go to ``src/community/geofence``
- run
      
         mvn clean install
