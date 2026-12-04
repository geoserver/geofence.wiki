Here a compatibility matrix for GS and GF versions.  
Strikethrough versions will behave badly.

GeoServer | GeoFence| Notes
----------|---------|----------
 3.1.x | 3.9.x |  |
 3.0.2-x | 3.9.x | Major refactoring
 3.0.0-1 | - | GeoFence was not ported to GS3 yet |
 2.28.x | 3.8.4 | Fixes |
 2.28.5-6 | 3.8.3 | Fix [GEOS-12096](https://osgeo-org.atlassian.net/browse/GEOS-12096) |
 2.28.4 | 3.8-SNAPSHOT | Includes fix [GEOS-12096](https://osgeo-org.atlassian.net/browse/GEOS-12096) |
 2.28.1-3 | 3.8.2  | 
 2.28.0   | 3.8.1  | 
 2.27.3-x | 3.8.2  | Some REST improvements
 2.27.2   | 3.8.1  | Fix jdbc dependencies/exclusions
 2.27.0-1 | 3.8.0<sup>[3.8]</sup>  | Major libs refactoring, hibernate upgrade
 2.26.1-x | 3.7.2  | 
 2.26.0   | 3.7.x  | *(stuff in 3.7.2 already in)*
 2.25.5-x | 3.7.2  | Added GUI-less .war <sup>[3.7]</sup>
 2.25.0-4 | 3.7.x  | *(stuff in 3.7.2 already in)*
 2.24.1-x | 3.7.1  | Log working <sup>[log4j]</sup>. Missing standalone .war <sup>[3.7]</sup>
 2.24.0   | 3.7-RC | JDK11, GeoTools 30, Missing standalone .war <sup>[3.7]</sup>. Log not working  <sup>[log4j]</sup>
 2.23.4-x | 3.6.1  | Log working  <sup>[log4j]</sup>
 2.23.0-3 | 3.6.0  | DTO changes (subfield) <sup>[3.6.0]</sup>. Log not working  <sup>[log4j]</sup>
 2.22.0-x | 3.5.1  | Improve filtering by role <sup>[3.5.1]</sup>. Log not working <sup>[log4j]</sup>
 2.21.2-x | 3.5.1  | Improve filtering by role <sup>[3.5.1]</sup>. Log not working <sup>[log4j]</sup>
 2.21.0-1 | 3.5.0  | Log not working  <sup>[log4j]</sup>
 2.20.6-x | 3.5.1  | Improve filtering by role <sup>[3.5.1]</sup>
 2.20.0-5 | 3.5.0  |
 2.19.0-x | 3.5.0  | DTO changes (restricted area, clip) <sup>[3.5.0]</sup>
 2.18.4-x     | 3.4.6.1| JTS 1.17.1
 ~~2.18.3~~   | *3.5.0*| JTS 1.17.1 
 ~~2.18.1-2~~ | 3.4.6  | JTS 1.17.1: Use 3.4.6.1 for PG in embedded mode <sup>[JTS]</sup>
 ~~2.18.0~~   | 3.4.2  | JTS 1.17.1: Use 3.4.6.1 for PG in embedded mode <sup>[JTS]</sup>
 2.17.5-x     | 3.4.6.1| JTS 1.17.0
 ~~2.17.3-4~~ | 3.4.6  | JTS 1.17.0: Use 3.4.6.1 for PG in embedded mode <sup>[JTS]</sup>
 2.17.0-2     | 3.4.6  | JTS 1.16.1

Notes -- breaking changes that require version alignment between GS and GF:
- [3.8]:  
  Version 3.8 introduces some major changes:
  - JDK11 compatibility: most deps have been updated:
    - Hibernate, hibernate spatial (many changes related to using JPA instead of hibernate)
    - Spring
    - GenericDAO has been removed, most of the search logic has been rewritten

- [3.7]:  
  Version 3.7 introduces some major changes:
  - JDK11 compatibility: some deps are changes in order to allow building and running with Java11. 
  - GWT GUI removed: most of the client libraries are not JDK11 compliant, so the whole webapp has been removed. Until a [new war is implemented](https://github.com/geoserver/geofence/issues/253), GF can only be used in embedded mode.    
    Since API between 3.6 and 3.7 is not changed, it should be possibile to use the 3.6.0 or 3.6.1 standalone war with a GeoServer 2.24 or 2.25; this has not been tested anyway.
  - GeoTools 30: massive package renaming to remove opengis packages.

- [log4j]:  
  Since 2.21.0 GeoServer moved from log4j to log4j2 ([GEOS-10426](https://osgeo-org.atlassian.net/browse/GEOS-10426)).   
  GeoFence was still dependent to logj4, so DAOs and services were not outputting anything in embedded mode.
  - Issue [#251](https://github.com/geoserver/geofence/issues/251) (Upgrade log4j) was only solved for branch 2.23 with version 3.6.1 and for 2.24 and 2.25 since version 3.7.1.

- [3.6.0]:  
  3.6.0 introduces some API DTO changes related to increased specification in the rules filterings ([#226](https://github.com/geoserver/geofence/issues/226)) in order to improve control on WPS processes ([#225](https://github.com/geoserver/geofence/issues/225)).    
  GeoServer needed some improvements on the handling of the nested WPS calls ([GEOS-10681](https://osgeo-org.atlassian.net/browse/GEOS-10681)).   
  GeoFence modules have been heavily refactored in order to be able to handle authorization for WPS calls ([GEOS-10680](https://osgeo-org.atlassian.net/browse/GEOS-10680), [GEOS-10682](https://osgeo-org.atlassian.net/browse/GEOS-10682))
  The work on GeoServer was implemented on 2.23 and was not backported given the complexity of the refactoring.

- [3.5.1]:  
  3.5.1 introduces some changes related to group authorization. DTO are not changed but group listing in RuleFilter changes some semantics.   
  - Improve filtering by role: [#222](https://github.com/geoserver/geofence/issues/222), [GEOS-10625](https://osgeo-org.atlassian.net/browse/GEOS-10625), [GS PRs](https://github.com/geoserver/geoserver/pulls?q=is%3Apr+++GEOS-10625)

- [3.5.0]:  
  3.5.0 introduces some API DTO changes related to
  - Clip area and area restriction mode: [#161](https://github.com/geoserver/geofence/issues/161), [GEOS-9831](https://osgeo-org.atlassian.net/browse/GEOS-9831)
  - SRID definition in area WKT: [#163](https://github.com/geoserver/geofence/issues/163), [GEOS-9830](https://osgeo-org.atlassian.net/browse/GEOS-9830).   

  Related GeoServer client part was [introduced on master 2.19.0 and backported to 2.18.x](https://github.com/geoserver/geoserver/pulls?q=is%3Apr+GEOS-9830).  
  The DTO changes backported on 2.18.x (only released on 2.18.3) broke some external integrations (GeoNode), so it was reverted ([GEOS-10094](https://osgeo-org.atlassian.net/browse/GEOS-10094)). 2.18.4 was back on GeoFence 3.4.6.1, using the old DTOs.

  GeoFence ~~3.4.7~~ and ~~3.4.8~~ were deprecated in favor of 3.5.0, because they suffered of the JTS upgrade compatibility issue.

- [JTS]:  
  GeoServer, since 2.17.3, depended from a newer JTS version. This change causes errors in `hibernate-spatial` when 
  [GeoFence is running in embedded mode using PostGIS](https://github.com/geoserver/geofence/issues/166).  
  `hibernate-spatial` issue was solved by recompiling it against JTS 1.17.0. This recompiled version is [`hibernate-spatial-postgis-1.1.3.2.jar`](https://maven.geo-solutions.it/org/hibernatespatial/hibernate-spatial-postgis/1.1.3.2/hibernate-spatial-postgis-1.1.3.2.jar).  
  In order to fix the dependencies in GeoServer, GeoFence version 3.4.6.1 was released.   
  Please note that 3.4.6.1 differs from 3.4.6 only in the `hibernate-spatial` dependency, so if you need to fix the postgis issue in a GeoServer 2.17.3, 2.17.4, 2.18.x(x<3), you only need to update `hibernate-spatial-postgis` to version `1.1.3.2`, leaving the GeoFence jars you already have in place.


### A note about `main` and `master` branches

Please disregard the `master` branch, since dev branch is `main`.

`master` evolved (with breaking changes for the standalone version) from the 3.4, but it was never used (there are no tags on it).
Its "3.5" version in pom file was the next in line version from 3.4, but it was never released.
The "real" (released) 3.5 tags are on main, not master.

When github introduced the `main` branch, we created `main` on the GeoFence branch that at that time was the most advanced, that is 3.5.x.

---

Here a coarser version match list, also reporting older versions:

| GeoFence         | GeoServer  |   Main changes                        |
|------------------|------------|---------------------------------------|
| 3.5.x<br/>- nightly: [3.5.x]  | 2.19.x ([client][2.19_client]) ([embedded][2.19_embedded]) | DTO changes in restricted area: wkt, clip |
| 3.4.x<br/>- stable: [3.4.6.1] | 2.18.x ([client][2.18_client]) ([embedded][2.18_embedded]) <br/> 2.17.x ([client][2.17_client]) ([embedded][2.17_embedded]) | JTS Version update <br/> Minor DTO changes |
| 3.3.x            | | LDAP improvements <br/> Minor DTO changes |
| 3.2.x            | 2.12  <br/> 2.11  <br/> 2.10  <br/> 2.9 | Spring 4, JDK 8                       |
| 3.1.x            | >=2.8.2  | Handle Workspace admin <br/> (feature for embedded version only)
| 3.0.x            | 2.8.0, 2.8.1        | GeoFence embedded into GeoServer  <br/>(Only for older 2.8 releases; Not recommended)
| 2.2.x| 2.7 <br/> 2.6  |

[3.5.x]: https://build.geoserver.org/geofence/nightly/3.5.x/geofence-3.5.x-latest-war.zip
[3.4.x]: https://build.geoserver.org/geofence/3.4.x/geofence-3.4.x-latest-war.zip
[3.4.6]: https://github.com/geoserver/geofence/releases/download/v3.4.6/geofence.war
[3.4.6.1]: https://github.com/geoserver/geofence/releases/download/v3.4.6.1/geofence.war
[3.3.x]: https://build.geoserver.org/geofence/3.3.x/geofence-3.3.x-latest-war.zip
[3.3.0]: https://build.geoserver.org/geofence/TODO


[2.19_client]:   https://build.geoserver.org/geoserver/2.19.x/ext-latest/geoserver-2.19-SNAPSHOT-geofence-plugin.zip
[2.19_embedded]: https://build.geoserver.org/geoserver/2.19.x/ext-latest/geoserver-2.19-SNAPSHOT-geofence-server-plugin.zip
[2.18_client]:   https://build.geoserver.org/geoserver/2.18.x/ext-latest/geoserver-2.18-SNAPSHOT-geofence-plugin.zip
[2.18_embedded]: https://build.geoserver.org/geoserver/2.18.x/ext-latest/geoserver-2.18-SNAPSHOT-geofence-server-plugin.zip
[2.17_client]:   https://build.geoserver.org/geoserver/2.17.x/ext-latest/geoserver-2.17-SNAPSHOT-geofence-plugin.zip
[2.17_embedded]: https://build.geoserver.org/geoserver/2.17.x/ext-latest/geoserver-2.17-SNAPSHOT-geofence-server-plugin.zip