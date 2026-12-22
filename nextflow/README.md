# Nextflow

[Nextflow](https://www.nextflow.io/) runs reproducible workflows. This image adds [Nextflow 26.10.9](https://github.com/nextflow-io/nextflow/releases/tag/v26.10.9) and OpenJDK 21 to `zlskidmore/bio-base:1.0.0` for Linux AMD64 and ARM64.

## Build

From the `nextflow` directory, run

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t zlskidmore/nextflow:26.10.9 -t zlskidmore/nextflow:latest --push .
```

For a local build, omit `--platform linux/amd64,linux/arm64` and replace `--push` with `--load`.

## Run

```bash
docker run --rm zlskidmore/nextflow:26.10.9 nextflow -version

# Run from the directory containing main.nf and the workflow inputs.
docker run --rm -v "$PWD:/data" zlskidmore/nextflow:26.10.9 nextflow run main.nf
```

The working directory is `/data`. The mount keeps the workflow cache and `work/` directory on the host. To reuse completed tasks, append `-resume` to the run command.

The example uses the local executor. Workflow commands must be available inside the image. Pipelines that launch separate containers require additional runtime configuration.

## Docker Hub

[zlskidmore/nextflow](https://hub.docker.com/r/zlskidmore/nextflow)
