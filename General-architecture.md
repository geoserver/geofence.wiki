**GeoFence** is split in 2 main modules:

* **Core**:  
  This is the server part.  
  It contains the model, the persistence logic and the service logic.  
  Implementation is at https://github.com/geoserver/geofence
* **AccessManager**:   
  This is the client part.  
  It converts the GeoFence Rule logic into the authorization objects required by GeoServer.  
  It is packaged in a GeoServer extension.  
  Implementation at https://github.com/geoserver/geoserver/tree/main/src/extension/geofence/geofence

GeoFence does not contain an UI for editing Rule. There used to be a GWT GUI to administer the authorization rules and the related objects, but it has been removed in GeoFence 3.7, since it relied on some obsolete libraries.


This is an overview of the architecture in the *standalone application* setup:
<p align="center">
  <img src="https://github.com/user-attachments/assets/28c6fa36-e2ee-4b1a-9189-94a4b7e10407" alt="GeoFence arch 2025 standalone">
</p>
