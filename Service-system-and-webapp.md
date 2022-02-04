# Companion

## Core services:
The Core container has several services intended to support main companion features from ground:

- ### [Ardupilot Manager](http://companion.local/autopilot/general)
    - Allow management of autopilot, such as adding/removing endpoints

- ### [Bridget](http://companion.local/tools/bridges)
    - Allow connection between serial interfaces and UDP endpoints

- ### [Cable Guy](http://companion.local/tools/available-services)
    - Allows ethernet management through a web interface

- ### [Commander](http://companion.local/tools/available-services)
    - Helper service that allows abstraction over linux commands (internal use only)

- ### [File Browser](http://companion.local/tools/filebrowser)
    - Allow access to a web file manager

- ### [linux2rest](http://companion.local/tools/system-information)
    - Provides live system information

- ### [mavlink2rest](http://companion.local/tools/available-services)
    - Provides live mavlink information

- ### [Mavlink Camera Manager](http://companion.local/autopilot/videomanager)
    - Extensible cross-platform camera server that provides a RTSP service for sharing video stream and a MAVLink camera protocol compatible API to configure ground control stations (E.g: QGroundControl).

- ### [NMEA Injector](http://companion.local/tools/nmea-injector)
    - Allow to add endpoints for NMEA source

- ### [Ping Service](http://companion.local/tools/available-services)
    - Allow Ping information via REST API

- ### [Terminal](http://companion.local/terminal)
    - Provides a web terminal for system control

- ### [Version Chooser](http://companion.local/version-chooser)
    - Allows control of running version of companion-core

- ### [Wifi Manager](http://companion.local/wifi-manager)
    - Allows wifi management through a web interface


## Companion service specification

Standard used to register any service running inside companion.
The running service should provide an HTTP server with a specific path and content requirement or communicate with the helper service to register itself through the REST API.

### REST API method
The service can also register itself with the **helper service** through the REST API, where it can send the [service metadata][2] to `/register_service`.

### HTTP server method
The endpoint should provide the path `/companion_service_metadata.json`, where it should contains the same payload described in the [service description metadata][2].

Companion will find the service automatically and fetch the metadata file to register the service automatically.

## Service description metadata
A structure that describes the necessary information for a service to be used inside companion infrastructure.

```json
name: "Service name"
description: "A small description about the service",
icon: "Icon URL",
company: "Company Name",
version: "1.2.0", // Semantic Versioning format
webpage: "Webpage URL",
api: "API URL",
webapp: {
    service_page: "Service page vue component URL",
    widgets: [
        {
            name: "Widget name",
            component: "Vue component URL",
        }
    ]
}
```

# WebApp

Companion WebApp is the web user interface for the companion computer as a [PWA application](https://en.wikipedia.org/wiki/Progressive_web_application).

## Capabilities
- Manage the ROV and Companion computer system
- Able to register any service that follows the [companion service specification][1]
- Support service specific widgets
- Support to user made widgets

[1]: #companion-service-specification
[2]: #service-description-metadata
