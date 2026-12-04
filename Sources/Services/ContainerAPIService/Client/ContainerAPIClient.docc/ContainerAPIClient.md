# ``ContainerAPIClient``

Client library for programming against the `container` API server.

## Overview

`ContainerAPIClient` provides high-level Swift APIs for managing containers, images, networks, volumes, kernels, and system health over XPC.

### Architecture

The API is organized around resource-specific client types that communicate with `apiserver` and its registered plugins:

- **Containers & Processes**: Use ``ContainerClient`` to create, list, start, stop, and delete containers, and ``ClientProcess`` to interact with running container processes.
- **Images**: Use ``ClientImage`` to pull, push, list, tag, inspect, and remove OCI images.
- **Networking**: Use ``NetworkClient`` to create, list, inspect, and delete container networks.
- **Storage**: Use ``ClientVolume`` to manage persistent volumes and ``ClientDiskUsage`` to query disk usage.
- **System & Kernels**: Use ``ClientHealthCheck`` to verify API server readiness and ``ClientKernel`` to manage Linux kernel images.

## Topics

### Containers and Processes

- ``ContainerClient``
- ``ClientProcess``
- ``ProcessIO``

### Images

- ``ClientImage``
- ``ImageLoadResult``
- ``PlatformResolver``

### Networking

- ``NetworkClient``

### Storage and Volumes

- ``ClientVolume``
- ``ClientDiskUsage``
- ``DiskUsage``

### System and Kernels

- ``ClientHealthCheck``
- ``SystemHealth``
- ``ClientKernel``
