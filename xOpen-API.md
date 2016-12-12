## Web Map Service (WMS)
Provided by MapServer.

**Description:**
* **Web Map Service (WMS) 1.3.0**
  * enables HTTP clients to issue stateless requests for map-images and feature identification from a map server
* **Web Coverage Service (WCS) 2.0**
  * provides methods for interacting with spatial raster and image data
* **Styled Layer Descriptor (SLD) 1.0**
  * provides methods to manipulate the graphical representation of map elements
* **Web Map Context (WMC) 1.1**
  * permits persistent storage and recall of map states and conscious compositions created during user sessions

## Web Feature Service (WFS)
Provided by MapServer.

**Description:**
* **Web Feature Service (WFS) 2.0**
  * permits download and transactions of spatial vector data between a HTTP server and client
  * the client applications can access vector data for further processing or export to file formats
  * spatial data are represented as GML
  * requests may be in the form of SOAP/XML or simple HTTP Get requests
  * service responses are by default encoded as XML but may optionally be set to return GeoJSON
* **Filter Encoding 1.0**
  * permits advanced spatial filters to be applied to queries, in principle allowing for spatial analysis operations being handled directly by the MapServer

## Transactional Web Feature Service (WFS-T)
**Description:**
* now a part of the core specification of WFS
* permits application scenarios where any number of users can collaborate to build or maintain a centrally managed/stored dataset

## Catalog Service (CSW)
Provided by MICKA.

**Description:**
* enables data discovery using a metadata catalog service

## Routing Service
Provided by pgRouting.

**Description:**
* applicable to any topological network as long as it is a topological network dataset consisting of nodes and links (a road network, an electricity distribution grids or a utility pipelines)
* implements the OpenLS Routing Service interface and adds methods to permit for more generic route calculations that supports a wider set of potential use cases 
* supports an extensive set of network analysis algorithms - enables not only point-to-point routing but also generate service areas, calculate optimal routes for reaching a specific set of destinations in the shortest possible time
* the public methods of the greatest interest in the OpenAPI:
  * _GetShortestPath_
  * _GetOptimalRoute_
  * _GetReachableArea_

## Data Management Service
Provided by LayMan.

**Description:**
* web GUI that allows user on a single click to publish his or her geodata
* uploads vector and raster files, imports rasters into the PostGIS database, creates metadata records in MIcKA metadata catalogue and publishes layers in GeoServer
* REST resources

## Authentication Service
Provided by CAS (Central Authentication Service) server.
 
**Description:**
* authenticates users and grants access to CAS-enabled services by issuing and validating tickets
* use of OpenID allows you to use an existing account to sign in to multiple websites, without needing to create new passwords
* Web API, REST API


