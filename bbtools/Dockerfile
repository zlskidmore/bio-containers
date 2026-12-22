####################################################################
############ Standard Setup ########################################
ARG BBTOOLS_VERSION=40.07

# Download the same release files once for both architectures.
FROM --platform=$BUILDPLATFORM zlskidmore/bio-base:1.1.0 AS downloads
ARG BBTOOLS_VERSION

WORKDIR /opt/bbtools
RUN set -eux; \
    curl -fsSL --retry 3 -o bbtools.tar.gz \
        "https://github.com/bbushnell/BBTools/archive/refs/tags/v${BBTOOLS_VERSION}.tar.gz"; \
    echo "c338a7b90ec4d765703cda69e6c968437e93bba9a3d6d67b5e16efa96d71460d  bbtools.tar.gz" | sha256sum -c -; \
    tar -xzf bbtools.tar.gz; \
    rm bbtools.tar.gz

WORKDIR /data
RUN set -eux; \
    curl -fsSL --retry 3 -o refseqA48_with_ribo.spectra.gz \
        "https://github.com/bbushnell/BBTools/releases/download/v${BBTOOLS_VERSION}/refseqA48_with_ribo.spectra.gz"; \
    echo "5ad0c0d5f1efe0a6178c284bee235cbaa16f6ec6714653df98c058201a1659dc  refseqA48_with_ribo.spectra.gz" | sha256sum -c -; \
    gunzip refseqA48_with_ribo.spectra.gz

####################################################################
########### setup bbtools ##########################################
FROM zlskidmore/bio-base:1.1.0

ARG DEBIAN_FRONTEND=noninteractive
ARG BBTOOLS_VERSION
ENV BBTOOLS_VERSION=${BBTOOLS_VERSION}
ENV BBTOOLS_HOME=/opt/bbtools
ENV PATH="${BBTOOLS_HOME}/BBTools-${BBTOOLS_VERSION}:${PATH}"

RUN apt-get update && apt-get install -y --no-install-recommends \
    openjdk-17-jre \
    && rm -rf /var/lib/apt/lists/*

COPY --from=downloads /opt/bbtools/ /opt/bbtools/
COPY --from=downloads /data/refseqA48_with_ribo.spectra /data/

WORKDIR /data
