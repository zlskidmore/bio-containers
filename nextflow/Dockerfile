####################################################################
############ Standard Setup ########################################
FROM zlskidmore/bio-base:1.0.0

ARG DEBIAN_FRONTEND=noninteractive

ENV NEXTFLOW_VERSION=26.10.9

RUN apt-get update && apt-get install -y --no-install-recommends \
    openjdk-21-jre-headless \
    procps \
    && rm -rf /var/lib/apt/lists/*

####################################################################
########### setup nextflow #########################################
RUN set -eux; \
    curl -fsSL -o /usr/local/bin/nextflow \
        "https://github.com/nextflow-io/nextflow/releases/download/v${NEXTFLOW_VERSION}/nextflow-${NEXTFLOW_VERSION}-dist"; \
    echo "cc24eb05d78e9b52c5f786bc679e5d786c78fc2ef27b3cececf64032c5404a1d  /usr/local/bin/nextflow" | sha256sum -c -; \
    chmod 0755 /usr/local/bin/nextflow; \
    nextflow -version

WORKDIR /data
