# RESTWEB_service

## Overview

This repository contains a TIBCO BusinessWorks 6 REST web service project with Docker and Kubernetes deployment configuration.

The code is organized as a TIBCO BW module and application, with supporting Maven-based build files and deployment descriptors.

## Repository Structure

- `RESTWEB_Service/` - TIBCO BW module project containing resources, processes, schemas, and module metadata.
- `RESTWEB_Service.application/` - TIBCO BW application project with Maven build configuration, Docker and Kubernetes deployment settings.
- `RESTWEB_Service.application.parent/` - parent Maven module used by the application and module projects.
- `restapp.yaml` - Kubernetes manifest for service and deployment.
- `RESTWEB_Service.application_1.0.0.ear` - generated EAR package output.

## Prerequisites

- Java JDK compatible with TIBCO BW 6
- Apache Maven
- TIBCO BusinessWorks 6.x and BW Maven plugin
- Docker (for local container builds)
- Kubernetes cluster or `kubectl` configured for deployment

## Build Instructions

1. Open the project in TIBCO Business Studio, or use Maven from the application directory.

2. From `RESTWEB_Service.application/`, run:

```bash
cd RESTWEB_Service.application
mvn clean install
```

3. If you need to build the module as well, the parent module at `RESTWEB_Service.application.parent/` should be available on the relative path configured in the POMs.

## Deployment

- Docker build configuration is managed in `RESTWEB_Service.application/docker-dev.properties`, `docker-host-env-dev.properties`, and related property files.
- Kubernetes deployment is defined in `restapp.yaml`.
- The sample container image is currently set to `874242096105.dkr.ecr.us-east-2.amazonaws.com/restapp:1.0`.

To deploy to Kubernetes, update the image name if needed and apply the manifest:

```bash
kubectl apply -f restapp.yaml
```

## Notes

- The repository currently contains a generated EAR artifact (`RESTWEB_Service.application_1.0.0.ear`).
- This project uses TIBCO-specific Maven plugins, so ensure the environment has the required TIBCO libraries and settings.
