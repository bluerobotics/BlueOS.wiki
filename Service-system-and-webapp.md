# Companion

## Companion service specification

Standard used to register any service running inside companion.
The running service should provide an HTTP server with a specific path and content requirement or communicate with the helper service to register itself through the REST API.

### REST API method
The service can also register itself with the **helper service** through the REST API, where it can send the [service metadata](2) to `/register_service`.

### HTTP server method
The endpoint should provide the path `/companion_service_metadata.json`, where it should contains the same payload described in the [service description metadata](2).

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
[1]: #service-description-metadata
