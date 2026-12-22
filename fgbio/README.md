# fgbio

[fgbio](https://fulcrumgenomics.github.io/fgbio/) provides tools for processing sequencing data, including reads with unique molecular identifiers (UMIs). This image adds [fgbio 4.1.1](https://github.com/fulcrumgenomics/fgbio/releases/tag/4.1.1) and OpenJDK 21 to `zlskidmore/bio-base:1.1.0` for Linux AMD64 and ARM64.

## Build

From the `fgbio` directory, run

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t zlskidmore/fgbio:4.1.1 -t zlskidmore/fgbio:latest --push .
```

For a local build on the current architecture, run `docker build -t zlskidmore/fgbio:4.1.1 .`.

## Run

```bash
docker run --rm zlskidmore/fgbio:4.1.1 fgbio --version

# Run from the directory containing reads.fastq.
docker run --rm -v "$PWD:/data" zlskidmore/fgbio:4.1.1 \
  fgbio FastqToBam -i reads.fastq -o reads.bam -r 4M+T \
  --sample sample1 --library lib1
```

This single-end example uses the first four bases of each read as the UMI and stores them in the `RX` tag. The remaining bases form the template sequence. Adjust `-r` to match your read structure.

When upgrading from 3.1.1, note that the working directory changed from `/usr/local/bin` to `/data`. The `fgbio` command remains on `PATH`, and `$FGBIO` points to the JAR.

## Docker Hub

[zlskidmore/fgbio](https://hub.docker.com/r/zlskidmore/fgbio)
