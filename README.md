# Discovery Artifact Manager

This repository hosts a mirror of Discovery documents from the [API Discovery Service](https://developers.google.com/discovery/) and a reusable GitHub Actions workflow (`.github/workflows/list-services.yml`) used by downstream client library repositories to enumerate services in `discoveries/`.

## Discovery doc cache

To aid hermetic testing and code generation for client libraries, the `discoveries` directory hosts a cached mirror of Discovery documents from the [API Discovery Service](https://developers.google.com/discovery/).

This cache is updated automatically by an internal pipeline and cannot be regenerated locally. Discovery files are expected (but not guaranteed) to be updated within O(day) of availability in the API Discovery Service. Documents are normalized (sorted keys) and only updated when they materially change.

## Reusable workflow

`.github/workflows/list-services.yml` exposes a `workflow_call` job that lists the unique service names present in `discoveries/` via the GitHub API.

## Discovery-based clients

Discovery-based client library code is not hosted in this repository:

* .NET - https://github.com/googleapis/google-api-dotnet-client
* Go - https://github.com/googleapis/google-api-go-client
* Java - https://github.com/googleapis/google-api-java-client-services
* JavaScript/TypeScript - https://github.com/googleapis/google-api-nodejs-client
* PHP - https://github.com/googleapis/google-api-php-client-services
* Python - https://github.com/googleapis/google-api-python-client
* Ruby - https://github.com/googleapis/google-api-ruby-client
