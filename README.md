# Docker hosting provider for Spitzli Cloud

![Plugin icon](assets/icon.svg)

Standalone Docker provider for Greenfield Core.

This repository contains the standalone provider source for Spitzli Cloud Greenfield. The workspace pins the shared Provider SDK to a Git revision.

```sh
cargo build --locked --workspace
```

See the [Spitzli Cloud documentation](https://docs.spitzli.cloud/) for the Core runtime and plugin configuration.

## Distribution and runtime contract

The source release is composed into Core with the docker-remote distribution profile. It implements the private [Hosting contract](https://buf.build/spitzli/hosting). The tagged source and release lock record the tested Core revision and the original source pin.

Remote Core uses CLOUD_PROVIDER_ENDPOINT and the matching PROVIDER_TOKEN. The provider listens on loopback and uses DOCKER_PROVIDER_DSN, DOCKER_PROVIDER_SOCKET and DOCKER_PROVIDER_INSTANCE.
