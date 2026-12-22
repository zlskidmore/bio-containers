# bio-base

The shared Ubuntu 24.04 image for this collection includes [samtools, bcftools and HTSlib](https://www.htslib.org/) 1.25 and [bedtools](https://github.com/arq5x/bedtools2) 2.31.1. Version 1.1.0 supports Linux AMD64 and ARM64.

## Build

From the `bio-base` directory, run

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t zlskidmore/bio-base:1.1.0 -t zlskidmore/bio-base:latest --push .
```

For a local build on the current architecture, run `docker build -t zlskidmore/bio-base:1.1.0 .`.

## Run

```bash
docker run --rm zlskidmore/bio-base:1.1.0 samtools --version
docker run --rm zlskidmore/bio-base:1.1.0 bcftools --version
docker run --rm zlskidmore/bio-base:1.1.0 bgzip --version
docker run --rm zlskidmore/bio-base:1.1.0 bedtools --version

# Run from the directory containing reads.bam.
docker run --rm -v "$PWD:/data" -w /data zlskidmore/bio-base:1.1.0 \
  samtools flagstat reads.bam > flagstat.txt
```

## Docker Hub

[zlskidmore/bio-base](https://hub.docker.com/r/zlskidmore/bio-base)
