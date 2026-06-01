## Standalone configuration

When GeoFence is configured as an external application ("standalone" configuration), you only need the `geofence` plugin (and not the `geofence-server` plugin)I

The diagram shows the configuration until GF3.8, since the Spring version in GF3.9 does not support remoting anymore:

<img width="800"  
alt="GeoFence - external engine (v3.8)" 
src="https://github.com/user-attachments/assets/96552985-6d19-4675-8a9b-e8d1f2cf9de3" />

## Embedded configuration

When the `geofence-server` plugin is used, the GeoFence rule engine will be run within GeoServer ("embedded" configuration).

The GeoFenceAccessManager class declared in the `geofence` plugin is still instantiated, since it implements the GeoServer's authorization interface, but in this configuration the Spring properties are rewired so that the `ruleReaderBackend` references directly the bean `ruleReaderService` defined within GeoFence core, which is now run withing the GeoServer JVM:

<img width="2500" alt="GeoFence - external to internal" src="https://github.com/user-attachments/assets/6a6bdef9-5a74-41a4-9cb4-53419e718256" />

This is the embedded configuration, with the `ruleReaderService` (the service containing the actual rule engine) running within GeoServer:

<img width="800"  alt="2026 GeoFence - internal engine" src="https://github.com/user-attachments/assets/c37019aa-6514-416f-b651-620ea52261a6" />
