# WORK IN PROGRESS


## Standalone configuration

When GeoFence is configured as an external application ("standalone" configuration), you only need the `geofence` plugin (WRT the `geofence-server` plugin)I

This is the configuration until GF3.8, since the Spring version in GF3.9 does not support remoting anymore:

<img width="800"  alt="2026 GeoFence - external engine (2)" src="https://github.com/user-attachments/assets/96552985-6d19-4675-8a9b-e8d1f2cf9de3" />

When the `geofence-server` plugin is used, the GeoFence rule engine will be run within GeoServer ("embedded" configuration).

In this case the Spring properties are rewired so that the `ruleReaderBackend` 

<img width="800"  alt="2026 GeoFence - internal engine" src="https://github.com/user-attachments/assets/c37019aa-6514-416f-b651-620ea52261a6" />
