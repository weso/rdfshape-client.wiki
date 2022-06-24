# Deploy with Docker
* Use the provided Dockerfile to build RDFShape Client or pull from [Github Container Registry](https://github.com/orgs/weso/packages/container/package/rdfshape-api).

## Building the image
* No build arguments are required. The client will be exposed on container 80 of spawned containers.

## Running containers
* When running a container, you may provide the following environment variables
  via `--env`:
    * **RDFSHAPE_HOST** [optional]: Location where this client will look for RDFShape's API. Defaults to our current deployment at [`https://api.rdfshape.weso.es`](https://api.rdfshape.weso.es).
    * **RDFSHAPE_WS_HOST** [optional]: Location where this client will look for RDFShape's WebSockets server, used in [streaming validations](https://www.weso.es/rdfshape-api/docs/api-usage/streaming/). Defaults to our current deployment at `wss://api.rdfshape.weso.es`.


## Environment variables
Notice the file [`env.sh`](https://github.com/weso/rdfshape-client/blob/master/env.sh) in the project's root folder. It is a _manual_ fix that is executed on container environments to pretend to have environment variables in client-side code. It picks all environment variables in the container, strips the string `REACT_APP_` from their name if necessary and replaces them in the client's code, as long as those variables are defined in [EnvironmentConfig.js](https://github.com/weso/rdfshape-client/blob/master/src/EnvironmentConfig.js).

## Supported tags
- _:stable_: Stable build updated manually.
- <_:hashed_tags_>: Automated builds by our CI pipeline. With the latest features uploaded to our repository but lacking internal testing.