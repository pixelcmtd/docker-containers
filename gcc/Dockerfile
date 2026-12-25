FROM ubuntu:latest AS base

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y --no-install-recommends \
      build-essential \
      libgmp3-dev \
      libmpfr-dev \
      libisl-dev \
      libmpc-dev \
      texinfo \
      bison \
      curl \
      ca-certificates \
      flex \
      xz-utils && \
    rm -rf /var/lib/apt/lists/*

FROM base AS binutils

ARG BINUTILS="ftp://ftp.gnu.org/gnu/binutils/binutils-2.44.tar.xz"
ARG TARGET=aarch64-none-elf

RUN set -uxe; \
    mkdir -p /usr/src/build-binutils /out; \
    cd /usr/src; \
    curl -Lo binutils "$BINUTILS"; \
    tar xf binutils; \
    chown -R root:root binutils-*; \
    chmod -R o-w,g+w binutils-*; \
    cd build-binutils; \
    ../binutils-*/configure --target="$TARGET" --prefix=/usr --program-prefix="$TARGET-" --with-sysroot --disable-nls --disable-werror; \
    make -j"$(nproc)"; \
    make DESTDIR=/out install; \
    cp -a /out/. /; \
    rm -rf /usr/src/*

FROM binutils AS gcc

ARG GCC="ftp://ftp.gnu.org/gnu/gcc/gcc-11.5.0/gcc-11.5.0.tar.xz"
ARG TARGET=aarch64-none-elf

RUN set -uxe; \
    mkdir -p /usr/src/build-gcc /out-gcc; \
    cd /usr/src; \
    curl -Lo gcc "$GCC"; \
    tar xf gcc; \
    chown -R root:root gcc-*; \
    chmod -R o-w,g+w gcc-*; \
    cd build-gcc; \
    ../gcc-*/configure --target="$TARGET" --prefix=/usr --program-prefix="$TARGET-" --disable-nls --enable-languages=c,c++ --without-headers --enable-checking=release; \
    make -j"$(nproc)" all-gcc; \
    make -j"$(nproc)" all-target-libgcc; \
    make DESTDIR=/out-gcc install-gcc; \
    make DESTDIR=/out-gcc install-target-libgcc; \
    rm -rf /usr/src/*

FROM base AS tools

ARG TOOLS="https://github.com/pixelcmtd/tools/archive/refs/heads/master.tar.gz"

RUN set -uxe; \
    mkdir -p /usr/src /out/usr/local/bin; \
    cd /usr/src; \
    curl -Lo tools "$TOOLS"; \
    tar xf tools; \
    cd tools-*; \
    make -C sm; \
    make -C sm PREFIX=/out/usr/local install; \
    make; \
    make PREFIX=/out/usr/local install; \
    rm -rf /usr/src/*

FROM ubuntu:latest AS runtime

RUN DEBIAN_FRONTEND=noninteractive apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get upgrade -y && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      libgmp3-dev \
      libmpfr-dev \
      libisl-dev \
      libmpc-dev && \
    rm -rf /var/lib/apt/lists/*

COPY --from=binutils /out/ /
COPY --from=gcc /out-gcc/ /
COPY --from=tools /out/ /
