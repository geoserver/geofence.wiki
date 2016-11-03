GeoFence
==================================================

**GeoFence** is a java web application that provides an advanced authentication/authorization engine for [GeoServer](http://www.geoserver.org) using the interface 
described in [GSIP 57](http://geoserver.org/display/GEOS/GSIP+57+-+Improving+GeoServer+authorization+framework).

**GeoFence** provides a graphical user interface to administer GeoServer users and authorization rules. Furthermore, a quite complete [REST API](https://github.com/geoserver/geofence/wiki/REST-API) allows the programmatic administration of the rules and their ancillary data.

Once integrated with **GeoFence**, GeoServer will send authorization queries to GeoFence using a configurable internal protocol (by default it uses Spring remoting over HTTP).

### Running modes

**GeoFence** can be run either as a standalone web application, or, since GeoServer 2.8 and GeoFence 3.0, embedded in GeoServer.  

As a *standalone* webapp, a single **GeoFence** instance may handle the authorization and authentication for one or more GeoServer instances. Such GeoServer instances may be configured as a cluster or not, making no difference to GeoFence. 

The *embedded* architecture will only provide authorization services to the local GeoServer, and will use the users and roles information provided by the local GeoServer.

License
==================================================
**GeoFence** core modules and GUI are free and Open Source software, released under the [GPL v2](http://www.gnu.org/licenses/gpl.html) license.

Getting GeoFence
==================================================

You will need the **GeoFence** .war file, and the probe module to be installed into your GeoServer instance.

This is the list of the currently available resources for using **GeoFence**:

Stable
------

Stable branch of GeoFence (2.2) is compatible with GeoServer 2.6 and 2.7.

* [Latest GeoFence **probe** for GeoServer **2.7.x**](http://ares.boundlessgeo.com/geoserver/2.7.x/community-latest/geoserver-2.7-SNAPSHOT-geofence-plugin.zip)
* [Latest GeoFence **probe** for GeoServer **2.6.x**](http://ares.boundlessgeo.com/geoserver/2.6.x/community-latest/geoserver-2.6-SNAPSHOT-geofence-plugin.zip)

* [Latest GeoFence 2.2 **.war** file]
(http://ares.boundlessgeo.com/geofence/2.2.x/geofence-2.2.x-latest-war.zip)

Master
------
Master branch of GeoFence (3.0) is compatible with GeoServer master (2.8).

* [Latest GeoFence **probe** for GeoServer master **2.8.x**](http://ares.boundlessgeo.com/geoserver/master/community-latest/geoserver-2.8-SNAPSHOT-geofence-plugin.zip)

* [Latest GeoFence 3.0 **.war** file](http://ares.boundlessgeo.com/geofence/master/geofence-master-latest-war.zip)


Once you have downloaded the resources you need, please follow the instructions on the [GeoFence installation](https://github.com/geoserver/geofence/wiki/GeoFence-installation) wiki page.


Documentation
==================================================
* [How to install GeoFence](https://github.com/geoserver/geofence/wiki/GeoFence-installation)
* [How to configure GeoFence](https://github.com/geoserver/geofence/wiki/GeoFence-configuration)
* [How to build GeoFence](https://github.com/geoserver/geofence/wiki/Building-instructions)
* [Database migration from version 2.X to 3.X](https://github.com/geoserver/geofence/wiki/Database-upgrade-from-version-2.X)
* [Documentation Index](https://github.com/geoserver/geofence/wiki/Documentation-index)

Community
==================================================
* [Users forum](https://groups.google.com/forum/#!forum/geofence-users)
* [Developers forum](https://groups.google.com/forum/#!forum/geofence-developers)