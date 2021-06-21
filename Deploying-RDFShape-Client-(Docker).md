# Deploy with Docker
* Use the provided Dockerfile to build RDFShape Client or pull from [Github Container Registry](https://github.com/orgs/weso/packages/container/package/rdfshape-api).

## Building the image
* No build arguments are required. The client will be exposed on container 80 of spawned containers.

## Running containers
* When running a container, you may provide the following environment variables
  via `--env`:
    * **RDFSHAPE_HOST** [optional]: Location where this client will look for the RDFShape API. Defaults to our current deployment at [`https://api.rdfshape.weso.es`](https://api.rdfshape.weso.es).

## Supported tags
- _:stable_: Stable build updated manually.
- <_:hashed_tags_>: Automated builds by our CI pipeline. With the latest features uploaded to our repository but lacking internal testing.