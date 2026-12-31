FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive
# clang-19 is required by pkg/ui on Linux: its shader header uses C23 `#embed`, which clang 18 cannot preprocess.
RUN apt-get update && apt-get install -y --no-install-recommends \
    clang-19 lld-19 clang lld curl ca-certificates xz-utils git python3 \
    qemu-system-x86 qemu-utils e2fsprogs cpio xvfb xterm libx11-6 libxtst6 libx11-dev libxtst-dev x11-utils \
    x11-apps netpbm \
    libwayland-dev libxkbcommon-dev libxkbcommon-x11-dev libxcb1-dev libxcb-randr0-dev libdbus-1-dev \
    libfreetype-dev libharfbuzz-dev libfontconfig-dev libvulkan-dev libvulkan1 mesa-vulkan-drivers \
    && rm -rf /var/lib/apt/lists/*
# wgpu-native: the native window host pkg/ui links on Linux (libwgpu_native.so + webgpu headers).
RUN curl -fsSL -o /tmp/wgpu.zip https://github.com/gfx-rs/wgpu-native/releases/download/v29.0.1.1/wgpu-linux-x86_64-release.zip \
    && python3 -m zipfile -e /tmp/wgpu.zip /tmp/wgpu \
    && mkdir -p /usr/local/include/webgpu \
    && cp /tmp/wgpu/include/webgpu/*.h /usr/local/include/webgpu/ \
    && cp /tmp/wgpu/lib/libwgpu_native.so /usr/local/lib/ \
    && ldconfig \
    && rm -rf /tmp/wgpu /tmp/wgpu.zip
ENV BLOOD_CC=/usr/bin/clang-19
RUN curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh -o /tmp/install.sh \
    && sh /tmp/install.sh \
    && ln -s /root/.blood/bin/blood /usr/local/bin/blood
RUN blood --version
WORKDIR /work
