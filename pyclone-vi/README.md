# PyClone-VI and PhyClone

This image includes [PyClone-VI 0.2.0](https://github.com/Roth-Lab/pyclone-vi) for clustering somatic mutations and [PhyClone 0.8.0](https://github.com/Roth-Lab/PhyClone) for inferring tumor phylogenies. It supports Linux AMD64 and ARM64. The image tag follows the PyClone-VI version.

## Build

From the `pyclone-vi` directory, run

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t zlskidmore/pyclone-vi:0.2.0 -t zlskidmore/pyclone-vi:latest --push .
```

For a local build on the current architecture, run `docker build -t zlskidmore/pyclone-vi:0.2.0 .`.

## Run

```bash
docker run --rm zlskidmore/pyclone-vi:0.2.0 pyclone-vi --help
docker run --rm zlskidmore/pyclone-vi:0.2.0 phyclone --help
```

The working directory is `/data`. Add `-v "$PWD:/data"` before the image name to make files in your current directory available to both tools.

## Docker Hub

[zlskidmore/pyclone-vi](https://hub.docker.com/r/zlskidmore/pyclone-vi)

To migrate from `zlskidmore/pyclone-iv`, change the repository name to `zlskidmore/pyclone-vi` and keep the same tag and command.
