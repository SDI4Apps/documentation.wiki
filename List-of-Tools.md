# Apache
* **version:** 2.4
* **description:** Open-source HTTP server with PHP module. The goal of this project is to provide a secure, efficient and extensible server that provides HTTP services in sync with the current HTTP standards.
* **references**: 
  * **about:** https://httpd.apache.org/
  * **documentation:** https://httpd.apache.org/docs/2.4/

# ExtJS
* **version:** 4.2.1
* **description:** 
* **references**: 
  * **about:** 
  * **documentation:** 

# Geoserver
* **version:** 2.8.2 (ve skutku Geoserver 2.7.6)
* **description:** 
* **references**: 
  * **about:** 
  * **documentation:** 

# HSLayers NG
* **version:**
* **description:**  
  * a new generation of HSLayers. It extends the OpenLayers 3 functionality and takes some ideas from the original 
HSLayers library, but doesn’t use Ext3 as the frontend JavaScript framework and is more lightweight in general.
  *  is built in a modular way which enables the modules to be freely attached and removed as far as the dependencies for each of them are satisfied. The dependency checking is done automatically.
* **references**: 
  * **about:** http://ng.hslayers.org/
  * **deliverables:** http://sdi4apps.eu/wp-content/uploads/2014/05/d3.2.1_enablers_deployment-first_release_v04.pdf
  * **source code:** https://github.com/hslayers/hslayers-ng
  * **examples:** http://ng.hslayers.org/examples/

# HSProxy
* **version:**
* **description:** 
* **references**: 
  * **about:** 
  * **documentation:** 

# jQuery
* **version:** 1.12.0
* **description:** 
* **references**: 
  * **about:** 
  * **documentation:** 

# LayMan
* **contributors:** CCSS
* **version:**
* **description:**
  * a tool to easily upload, publish and secure geodata.
  * when geodata goes public, several steps are needed: Upload the data to the server, import the data into the database, publish the data through some kind of map server, and, if needed, configure the access rights so only the users with the proper privileges can display the data. LayMan - the Layer Manager - sorts it out for you.
* **references**: 
  * **about:** https://github.com/CCSS-CZ/layman/wiki
  * **source code:** https://github.com/CCSS-CZ/layman
  * **LayMan REST API:** https://docs.google.com/document/d/1riv5nUIPkJF1hk9cAfevtTWjJVZ02TSFg_M7J3Dt48M/edit
* **dependencies**:
  * Liferay - authentification, showing maps and styling published layers
  * PostGIS - database
  * GeoServer - map server
  * Micka - a metadata catalogue

# Liferay
* **version:** 6.2 GA6
* **description:** Liferay Portal is a free and open source enterprise portal software product written in Java. Liferay includes a built-in web content management system allowing users to build websites and portals as an assembly of themes, pages, portlets/gadgets and a common navigation.
* **references**: 
  * **about:** https://www.liferay.com
  * **documentation:** 
    * https://docs.liferay.com/portal/6.2/
    * https://dev.liferay.com/discover/portal/-/knowledge_base/6-2/what-is-liferay

# MapServer
* **version:** 6.4.2
* **description:** an Open Source platform for publishing spatial data and interactive mapping applications to the web 
  * a geographic data rendering engine written in C
  * allows you create “geographic image maps” that can direct users to content
  * the same application serves as a “map engine” for other portions of the site, providing spatial context where needed
  * in its most basic form, MapServer is a CGI program that sits inactive on your Web server. When a request is sent to MapServer, it uses information passed in the request URL and the Mapfile to create an image of the requested map.
* **references**: 
  * **about:** http://mapserver.org/about.html
  * **documentation:** http://mapserver.org/pdf/MapServer-64.pdf

# MICKA
* **version:**
* **description:** 
  * is a software for spatial data / services metadata management according to ISO, OGC and INSPIRE standards
  * System is able to implement any standard based on XML document. For implementation, a separate administration module is required.
  * These standards are implemented:
    * Spatial data metadata (ISO 19115)
    * Spatial services metadata (ISO 19119)
    * Feature catalog (ISO 19110)
    * Dublin Core metadata (ISO 15836)
  * According to user’s privileges, user can:
    * query metadata
    * create and add metadata
    * administrate
      * Metadata tree editing (Editing profiles)
      * Contact management (This module if available for editing user in "Add contact" dialog)
      * Bach INSPIRE check module
      * User management 
* **references**: 
  * **about:** https://geoportal.gov.cz/php/micka5/?ak=help
  * **documentation:** 

# Oracle Java
* **version:** 7
* **description:** 
* **references**: 
  * **about:** 
  * **documentation:** 

# pgRouting
* **version:**
* **description:** 
* **references**: 
  * **about:** 
  * **documentation:** 

# PHP
* **version:**
* **description:** 
* **references**: 
  * **about:** 
  * **documentation:** 

# phpPgAdmin
* **version:**
* **description:** 
* **references**: 
  * **about:** 
  * **documentation:** 

# PostGIS
* **version:**
* **description:** 
* **references**: 
  * **about:** 
  * **documentation:** 

# PostgreSQL
* **version:** 9.5
* **description:** 
* **references**: 
  * **about:** 
  * **documentation:** 

# Proj4js
* **version:**
* **description:** 
* **references**: 
  * **about:** 
  * **documentation:** 

# Proxy4ows
* **contributors:** CCSS, HSRS
* **version:**
* **description:** 
  * Convert OGC WCS and WFS to OGC WMS for easy access from the client.
  * An Open Source server program, which enables to visualize and work with large vector data and raster data in the web environment. It basically transforms OGC Web Feature Service and OGC Web Coverage Service to OGC Web Map Service calls. It can be also used for transformation of the original data into server-unsupported coordinate reference system, including OGC WMS.
* **references**: 
  * **project pages:** http://proxy4ows.org/
  * **about:** http://proxy4ows.org/about/
  * **code source:** git clone git://git.ccss.cz/hsrs/owsproxy.git proxy4ows

# SensLog
* **version:**
* **description:** 
* **references**: 
  * **about:** 
  * **documentation:** 

# Statusmanager
* **contributors:** HSRS
* **version:**
* **description:** 
  * A part of HS Layers.
  * is PHP script, which reads and writes state of the map (using PHP Session id), so that user, while page reloading, get’s the state, he got before leaving.
  * is used as server-side file-handler. Often we need some data, to be offered to the user as file for downloading. Or user sends file, and we need to get it’s content. This simple script enables this javascript <–> file object connection.
* **references**: 
  * **about:** 
  * **documentation:** 

# Tomcat
* **version:** 7
* **description:** The Apache Tomcat® software is an open source implementation of the Java Servlet, JavaServer Pages, Java Expression Language and Java WebSocket technologies. The Java Servlet, JavaServer Pages, Java Expression Language and Java WebSocket specifications are developed under the Java Community Process.
* **references**: 
  * **about:** https://httpd.apache.org/
  * **documentation:** http://tomcat.apache.org/tomcat-7.0-doc/

# Virtuoso
* **version:** 7.2
* **description:** Virtuoso is a modern enterprise grade solution for data access, integration, and relational database management (SQL Tables and/or RDF based Property/Predicate Graphs). It includes support for key Internet, Web, and Data Access standards such as: XML, XPATH, XSLT, SOAP, WSDL, UDDI, WebDAV, SMTP, SQL-92, ODBC, JDBC, and OLE-DB.
* **references**: 
  * **about:** https://virtuoso.openlinksw.com/
  * **documentation:** http://docs.openlinksw.com/virtuoso/

# WebGLayer
* **version:**
* **description:** 
* **references**: 
  * **about:** 
  * **documentation:** 
