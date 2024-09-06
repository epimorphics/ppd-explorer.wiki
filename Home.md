# Price Paid Data (PPD) Explorer

This is the repo for the HM Land Registry [PPD
explorer](http://landregistry.data.gov.uk/app/ppd), which allows users to
explore the Price Paid linked-data for England and Wales.

Please see the other repositories in the [HM Land Registry Open
Data](https://github.com/epimorphics/hmlr-linked-data/) project for more
details.

## Operator Notes
TODO

## Table of Contents for Developer Notes
- [Price Paid Data (PPD) Explorer](#price-paid-data--ppd--explorer)
  * [Running the Data API locally](#running-the-data-api-locally)
    + [Building and running from [lr-data-api repository](https://github.com/epimorphics/lr-data-api)](#building-and-running-from--lr-data-api-repository--https---githubcom-epimorphics-lr-data-api-)
    + [Running an existing [ECR](https://eu-west-1.console.aws.amazon.com/ecr/repositories/private/018852084843/epimorphics/lr-data-api/dev?region=eu-west-1) image](#running-an-existing--ecr--https---eu-west-1consoleawsamazoncom-ecr-repositories-private-018852084843-epimorphics-lr-data-api-dev-region-eu-west-1--image)
    + [To run the Data API as a docker container](#to-run-the-data-api-as-a-docker-container)
  * [Running the app](#running-the-app)
    + [Locally](#locally)
      - [Running Rails as a server with a sub-directory via Makefile](#running-rails-as-a-server-with-a-sub-directory-via-makefile)
    + [As a docker container](#as-a-docker-container)
    + [Development and Production mode](#development-and-production-mode)
  * [Additional Information](#additional-information)
    + [Coding standards](#coding-standards)
    + [Running the tests](#running-the-tests)
    + [Runtime Configuration environment variables](#runtime-configuration-environment-variables)
    + [Deployment](#deployment)
      - [`entrypoint.sh` features](#-entrypointsh--features)
    + [Prometheus monitoring](#prometheus-monitoring)
    + [Issues](#issues)