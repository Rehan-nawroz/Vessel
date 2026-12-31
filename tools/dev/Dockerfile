FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
    clang lld curl ca-certificates xz-utils git python3 \
    qemu-system-x86 qemu-utils e2fsprogs cpio xvfb xterm libx11-6 libxtst6 libx11-dev libxtst-dev x11-utils \
    && rm -rf /var/lib/apt/lists/*
RUN curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh -o /tmp/install.sh \
    && sh /tmp/install.sh \
    && ln -s /root/.blood/bin/blood /usr/local/bin/blood
RUN blood --version
WORKDIR /work
