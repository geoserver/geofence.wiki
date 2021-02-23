Here a compatibility matrix for GS and GF versions.  
Strikethrough versions will behave badly.

GeoServer | JTS | Declared GF | GF needed for PG | GF needed for H2 
---|---|---|---|---
 2.19 master | 1.18.0 | **3.5.0** |3.5.0| 3.5.0
 2.18.x | 1.17.1 | 3.4.6.1| 3.4.6.1 | 3.4.6.1
 2.18.2 | 1.17.1 | 3.4.6 |~~3.4.6.1~~| 3.4.6 or 3.4.6.1
 2.18.1 | 1.17.1 | 3.4.6 |~~3.4.6.1~~| 3.4.6 or 3.4.6.1
 2.18.0 | 1.17.1 | 3.4.6 | ~~3.4.6.1~~| 3.4.6 or 3.4.6.1
 2.17.5 (last) | 1.17.0 | 3.4.6.1 | 3.4.6.1 | 3.4.6 or 3.4.6.1
 2.17.4  | 1.17.0 | 3.4.6 | ~~3.4.6.1~~| 3.4.6 or 3.4.6.1
 **2.17.3**  | 1.17.0 | 3.4.6 | ~~3.4.6.1~~| 3.4.6 or 3.4.6.1
 2.17.2  | 1.16.1 | 3.4.6 | 3.4.6 | 3.4.6
 2.17.1  | 1.16.1 | 3.4.6 | 3.4.6 | 3.4.6
 2.17.0  | 1.16.1 | 3.4.6 | 3.4.6 | 3.4.6


- GeoServer, from 2.17.3, depended from a newer JTS version. This change causes errors in hibernate-spatial when running in embedded mode using PostGIS. At the time the GS->GF dependncy was for version 2.4.6; this incompatibility was solved in 3.4.6.1 (#166)

- API Changes: GeoFence version was bumped to 3.5.x. Related GeoServer client part was introduced on master 2.19.0.
  - #161 introduced an API change (SRID definition in area WKT)
  - #163 introduced an API change (Clip area and area restriction mode)

- GeoFence 3.4.7 and 3.4.8 were deprecated in favor of 3.5.0, because they suffered of the JTS upgrade compatibility issue.
