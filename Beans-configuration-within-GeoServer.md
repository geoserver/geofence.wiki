## Standalone configuration

When GeoFence is configured as an external application ("standalone" configuration), you only need the `geofence` plugin (and not the `geofence-server` plugin)I

The diagram shows the configuration until GF3.8, since the Spring version in GF3.9 does not support remoting anymore:

<img width="800" 
alt="GeoFence - external engine (v3.8)" 
src="https://github.com/user-attachments/assets/db71c294-263e-421f-ba2d-4b4b0a1a2406" />


## Embedded configuration

When the `geofence-server` plugin is used, the GeoFence rule engine will be run within GeoServer ("embedded" configuration).

The GeoFenceAccessManager class declared in the `geofence` plugin is still instantiated, since it implements the GeoServer's authorization interface, but in this configuration the Spring properties are rewired so that the `ruleReaderBackend` references directly the bean `ruleReaderService` defined within GeoFence core, which is now run withing the GeoServer JVM:

  <img width="750" alt="GeoFence - external to internal (1)" src="https://github.com/user-attachments/assets/5f6fb50e-6797-48f9-b0e9-f352d95697c5" />


This is the embedded configuration, with the `ruleReaderService` (the service containing the actual rule engine) running within GeoServer:

<img width="800"  
alt="GeoFence - internal engine" 
src="https://github.com/user-attachments/assets/9d401ffb-da02-48cc-84bd-c8db3be7c2ac" />


