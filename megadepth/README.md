# MegaDepth 1.2.0

MegaDepth computes sequencing coverage from BAM/CRAM files and summarizes BigWig signal over genomic regions. This image follows the bio-containers Dockerfile style, builds the CLI from a checksum-pinned upstream release, and uses `zlskidmore/bio-base:1.0.0`.

Supports native Linux AMD64 and ARM64 builds. No `-march=native` is used: AMD64 uses the compiler's baseline instruction set, and ARM64 uses the source's portable paths. HTSlib and samtools come from bio-base; Ubuntu's libBigWig supplies BigWig support. This is the MegaDepth command-line tool, not the separate Bioconductor R wrapper.

## Build

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t zlskidmore/megadepth:1.2.0 -t zlskidmore/megadepth:latest --load .
```

Multi-platform loading requires the containerd image store. To build only for your local architecture:

```bash
docker build -t zlskidmore/megadepth:1.2.0 .
```

Replace `--load` with `--push` when ready to publish. Nothing is published automatically.

## Run

The working directory is `/data`. No tool entrypoint is set; explicitly supply `megadepth` after the image name.

```bash
docker run --rm zlskidmore/megadepth:1.2.0 megadepth --version

# Summed coverage for each BED interval, plus area-under-coverage summaries.
docker run --rm -v "$PWD:/data" zlskidmore/megadepth:1.2.0 \
  megadepth /data/sample.bam --annotation /data/regions.bed \
  --auc --threads 4 --prefix /data/sample \
  --no-annotation-stdout --no-auc-stdout

# Generate BigWig coverage from a BAM.
docker run --rm -v "$PWD:/data" zlskidmore/megadepth:1.2.0 \
  megadepth /data/sample.bam --bigwig --threads 4 --prefix /data/sample

# Mean BigWig signal over BED intervals.
docker run --rm -v "$PWD:/data" zlskidmore/megadepth:1.2.0 \
  megadepth /data/sample.all.bw --annotation /data/regions.bed \
  --op mean --prefix /data/sample-mean --no-annotation-stdout

# CRAM: supply the matching reference and its FASTA index.
docker run --rm -v "$PWD:/data" zlskidmore/megadepth:1.2.0 \
  megadepth /data/sample.cram --fasta /data/reference.fa \
  --annotation /data/regions.bed --prefix /data/sample-cram \
  --no-annotation-stdout
```

Keep BAM/CRAM indexes alongside the input files for sparse region queries. BED coordinates are zero-based, half-open. With `--annotation` and the default sum operation, `sample.annotation.tsv` contains interval coverage sums, not mean depth; use `--op mean` for means. `--auc` writes `sample.auc.tsv`, and `--bigwig` writes `sample.all.bw`.

For the optimized BigWig interval path in 1.2.0, sort BED regions with `LC_ALL=C sort -k1,1 -k2,2n regions.bed > regions.sorted.bed`. Unsorted regions use a slower fallback; `--unsorted` explicitly requests that path. Consult upstream documentation when choosing duplicate/secondary-alignment filters and overlapping-mate behavior to match your analysis. MegaDepth uses chromosome-sized coverage arrays for BAM/CRAM analysis, so allow appropriate memory for large chromosomes.

## Links

- [Upstream MegaDepth source and documentation](https://github.com/ChristopherWilks/megadepth)
- [Release 1.2.0](https://github.com/ChristopherWilks/megadepth/releases/tag/1.2.0)
- [bio-containers MegaDepth directory](https://github.com/zlskidmore/bio-containers/tree/main/megadepth) (available after adding these files)
- [Zachary Skidmore](https://zlskidmore.github.io)

