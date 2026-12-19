# Sequoia

[Sequoia](https://github.com/TimCoorens/Sequoia) reconstructs phylogenetic trees from somatic mutations in clonal samples. This image adds Sequoia [29a62df](https://github.com/TimCoorens/Sequoia/tree/29a62df263be2962db08d3511997d812cdeb6110), Bioconda’s MPBoot 1.2 package (reports 1.1.1) and treemut 1.2 to `zlskidmore/r-bioc-cran:4.5.3`. The image tag uses the upstream commit. The bundled MPBoot binary requires Linux AMD64 with AVX.

## Build

From the `sequoia` directory, run

```bash
docker buildx build --platform linux/amd64 \
  -t zlskidmore/sequoia:29a62df -t zlskidmore/sequoia:latest --push .
```

Use `--load` in place of `--push` for a local build.

## Run

```bash
docker run --rm --platform linux/amd64 zlskidmore/sequoia:29a62df build_phylogeny.R -h

# Run from the directory containing the upstream example matrices.
docker run --rm --platform linux/amd64 -v "$PWD:/data" \
  zlskidmore/sequoia:29a62df build_phylogeny.R \
  -r PD45567_NR.tsv -v PD45567_NV.tsv -i PD45567 -o results/
```

Use `-r` for total depth and `-v` for variant-supporting reads. Alternatively, replace both with `-c PD45567.snp.tsv.gz` for cgpVAF input. The working directory is `/data`. Keep the trailing slash on the output directory because Sequoia appends filenames directly. MPBoot is on `PATH`.

## Docker Hub

[zlskidmore/sequoia](https://hub.docker.com/r/zlskidmore/sequoia)
