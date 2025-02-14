GeoFence
==================================================

**GeoFence** is a java web application that provides an advanced authentication/authorization engine for [GeoServer](http://www.geoserver.org) using the interface 
described in [GSIP 57](http://geoserver.org/display/GEOS/GSIP+57+-+Improving+GeoServer+authorization+framework).

Once integrated with **GeoFence**, GeoServer will send authorization queries to GeoFence using a configurable internal protocol (by default it uses Spring remoting over HTTP).

**GeoFence** provides a complete [REST API](https://github.com/geoserver/geofence/wiki/REST-API) for the programmatic administration of the rules and their ancillary data.  
**GeoFence** also used to provide a graphical user interface to administer GeoServer users and authorization rules upto versione 3.6. 
The upgrade to JDK11 dropped the support for the used client libraries, so since versione 3.7 the only way to interact with a standalone GeoFence is through its API.


### Running modes

**GeoFence** can be run either as a standalone web application, or, since GeoServer 2.8 and GeoFence 3.0, embedded in GeoServer.  

As a *standalone* webapp, a single **GeoFence** instance may handle the authorization and authentication for one or more GeoServer instances. Such GeoServer instances may be configured as a cluster or not, making no difference to GeoFence. 

The *embedded* architecture will only provide authorization services to the local GeoServer, and will use the users and roles information provided by the local GeoServer.

See [[GeoFence setup architectures]] for more info.

License
==================================================
**GeoFence** core modules and GUI are free and Open Source software, released under the [GPL v2](http://www.gnu.org/licenses/gpl.html) license.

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