# PostGIS tests

(Since 3.4.8).  

In order to run persistence tests against PostGIS, run the mvn install with the `postgis` profile, 
e.g.:

    mvn clean install -Ppostgis

With this profile, the module `persistence-pg-test` will be included; it runs the very same set of tests implemented in the `persistence` module, but again a pg database called `geofence-test`; the db should be already there, accessible with credentials `geofence-test`/`geofence-test`.  
If you need to change the test db access info, you have to edit the `core/persistence-pg-test/src/test/resources/geofence-datasource-ovr.properties` file.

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
