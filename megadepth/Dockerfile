####################################################################
############ Standard Setup ########################################
FROM zlskidmore/bio-base:1.0.0

ARG DEBIAN_FRONTEND=noninteractive

# set the environment variables
ENV MEGADEPTH_VERSION="1.2.0"

# Source archive checksum for the version above
ARG MEGADEPTH_SHA256=d6b7674c644952e48f3a0ab4a54c5285ada9b44374b6e580e215ad9c9a96eaec

# HTSlib is already provided by bio-base.
RUN apt-get update && apt-get install -y --no-install-recommends \
    libbigwig-dev \
    && rm -rf /var/lib/apt/lists/*

####################################################################
############## MegaDepth Install ###################################

WORKDIR /tmp/build

RUN set -eux; \
    curl -fsSL "https://github.com/ChristopherWilks/megadepth/archive/refs/tags/${MEGADEPTH_VERSION}.tar.gz" -o megadepth.tar.gz; \
    echo "${MEGADEPTH_SHA256}  megadepth.tar.gz" | sha256sum -c -; \
    tar -xzf megadepth.tar.gz; \
    cd "megadepth-${MEGADEPTH_VERSION}"; \
    # Avoid -march=native so the image can run on other CPUs of the same architecture.
    g++ -O3 -std=c++11 -pthread \
        -DMEGADEPTH_VERSION="\"${MEGADEPTH_VERSION}\"" \
        megadepth.cpp -o megadepth-built \
        -I/usr/local/include -L/usr/local/lib \
        -Wl,-rpath,/usr/local/lib -lhts -lBigWig -lz -lcurl; \
    install -m 0755 megadepth-built /usr/local/bin/megadepth; \
    mkdir -p /opt/megadepth; \
    cp LICENSE.txt README.md VERSION /opt/megadepth/; \
    cp -r tests /opt/megadepth/; \
    cd /; \
    rm -rf /tmp/build

####################################################################
############ Check Essentials ######################################
RUN megadepth --version && \
    samtools --version && \
    ! ldd /usr/local/bin/megadepth | grep 'not found'

WORKDIR /data

