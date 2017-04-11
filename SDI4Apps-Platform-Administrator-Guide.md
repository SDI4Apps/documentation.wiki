# What should you do?

## Install new instance of SDI4Apps platform on cloud
 * Supported clouds:
   * Amazon AWS
   * CERIT-SC OpenNebula
   * Google Computing Engine
 * follow the instructions of https://github.com/SDI4Apps/cloud-platform/blob/master/README.md
 * after installing, run your instance of the platform by a web browser with domain name which you received from cloud administration interface

## Manage GeoServer
 * http://{host}/geoserver/web/
   * {host} is URL address of platform instance

## Manage Liferay
 * http://{host}
   * {host} is URL address of platform instance
 * [building a site with liferay web content] (https://dev.liferay.com/discover/portal/-/knowledge_base/6-2/building-a-site-with-liferay-web-content)
 * Add user to site
 * Administration tools
   * [Web Content Management](https://dev.liferay.com/discover/portal/-/knowledge_base/6-2/web-content-management)
   * [User Management](https://dev.liferay.com/discover/portal/-/knowledge_base/6-2/user-management)
   * [Configuration](https://dev.liferay.com/discover/portal/-/knowledge_base/6-2/using-the-control-panel)



## Manage SensLog
 * http://{host}/SensLog
 * configuration file: home/ubuntu/liferay-portal-6.2-ce-ga6/tomcat-7.0.62/webapps/SensLog/WEB-INF/database.properties

## Manage Virtuoso
 * http://{host}:8890
   * login:dba pass:dba
   * {host} is URL address of platform instance

