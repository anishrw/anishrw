[← All projects](https://github.com/anishrw/anishrw#project-directory)

# Cloud-native computing

I took a Flask service from a local Docker container to configurable Kubernetes deployments.

## 1 · Docker

I packaged a Flask service and worked with port mappings, environment variables and mounted files. The service could return a configurable greeting and list the contents of a directory.

## 2 · Kubernetes

I deployed replicas behind a Service and used the Kubernetes Python client to list pods, ConfigMaps and service accounts.

## 3 · Helm

I moved deployment settings into a Helm chart so the same service could run with different values without rebuilding the container.

## 4 · Permissions and monitoring

I worked on namespace-aware resource queries and inspected roles and bindings. In the monitoring version, I instrumented the Flask routes with Prometheus counters so I could track requests by endpoint.

## 5 · KubePlus

I exposed the chart through a custom Greeting resource. I configured two service instances with separate messages and ports, using the same underlying image.

Class restrictions require me to keep the source code private. If you’d like to see a project, contact me at [anish.nishr@gmail.com](mailto:anish.nishr@gmail.com) or [linkedin.com/in/anishroy123](https://www.linkedin.com/in/anishroy123/) for a walkthrough of what I can share.
