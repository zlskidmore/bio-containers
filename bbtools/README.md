# BBTools

[BBTools 40.07](https://github.com/bbushnell/BBTools/releases/tag/v40.07) provides utilities for processing sequencing reads, including filtering, trimming, mapping and format conversion. This image includes OpenJDK 17 and the 40.07 release of `refseqA48_with_ribo.spectra` on `zlskidmore/bio-base:1.1.0`. It supports Linux AMD64 and ARM64.

## Build

From the `bbtools` directory, run

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t zlskidmore/bbtools:40.07 -t zlskidmore/bbtools:latest --push .
```

For a local build on the current architecture, run `docker build -t zlskidmore/bbtools:40.07 .`.

## Run

```bash
# Run from the directory containing reads.fq.
docker run --rm -v "$PWD:/data/input" zlskidmore/bbtools:40.07 \
  reformat.sh in=input/reads.fq out=input/filtered.fq minlength=5

docker run --rm -v "$PWD:/data/input" zlskidmore/bbtools:40.07 \
  stats.sh in=input/filtered.fq
```

The first command keeps reads at least five bases long and writes `filtered.fq` to the host directory. The second reports statistics for the retained reads.

The working directory is `/data`. Mounting files under `/data/input` keeps the bundled reference at `/data/refseqA48_with_ribo.spectra` accessible.

## Docker Hub

[zlskidmore/bbtools](https://hub.docker.com/r/zlskidmore/bbtools)
