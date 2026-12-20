# Context: source/ is the recorded checkout plus the two pinned Meson vendors.
# Build for the target platform. Historical builds can still supply a toolchain.
ARG TOOLCHAIN_IMAGE=ubuntu-toolchain
ARG RUNTIME_IMAGE=ubuntu:24.04@sha256:fe81560990fae86dc4743202b2cb4d3df98d0bcf949173cecef15ce1127ef852

FROM ${RUNTIME_IMAGE} AS ubuntu-toolchain
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        build-essential meson ninja-build pkg-config cmake flex bison git ca-certificates \
        python3 libtalloc-dev libyaml-dev libsctp-dev libc-ares-dev libgnutls28-dev \
        libgcrypt20-dev libssl-dev libmongoc-dev libbson-dev libnghttp2-dev \
        libmicrohttpd-dev libcurl4-gnutls-dev libidn-dev libtins-dev \
    && rm -rf /var/lib/apt/lists/*

FROM ${TOOLCHAIN_IMAGE} AS builder
ARG BUILD_JOBS=4
COPY source/ /src/
WORKDIR /src
RUN meson setup /build --prefix=/opt/open5gs --libdir=lib --buildtype=debugoptimized \
        -Dwerror=false --wrap-mode=nodownload \
    && ninja -C /build -j"${BUILD_JOBS}" \
    && meson test -C /build core crypt unit smf-selection eir-fsm --print-errorlogs \
    && DESTDIR=/runtime meson install -C /build --no-rebuild

FROM ${RUNTIME_IMAGE} AS runtime
ARG REVISION
ARG CODE_SHA256
LABEL org.opencontainers.image.title="Open5GS dynamic DNN - Helm runtime" \
      org.opencontainers.image.source="https://github.com/BMarujo/open5gs_core" \
      org.opencontainers.image.revision="${REVISION}" \
      org.opencontainers.image.version="2.8.0" \
      org.open5gs.source.code-sha256="${CODE_SHA256}" \
      org.open5gs.protocol.profile="TS 29.244 V19.5.0 (scoped MVP)"
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        ca-certificates bash tini iproute2 iptables procps iputils-ping \
        tcpdump tshark curl libtins4.5 libtalloc2 libyaml-0-2 libsctp1 libc-ares2 \
        libgnutls30t64 libgcrypt20 libssl3t64 libmongoc-1.0-0t64 libbson-1.0-0t64 \
        libnghttp2-14 libmicrohttpd12t64 libcurl4t64 libcurl3t64-gnutls libidn12 \
    && rm -rf /var/lib/apt/lists/*
COPY --from=builder /runtime/opt/open5gs/ /opt/open5gs/
COPY entrypoint.sh /usr/local/bin/open5gs-entrypoint
ENV PATH=/opt/open5gs/bin:${PATH}
WORKDIR /opt/open5gs
# The Prometheus CMake subproject uses Ubuntu's multiarch library directory.
RUN groupadd --system --gid 999 open5gs \
    && useradd --system --uid 999 --gid 999 --home-dir /opt/open5gs open5gs \
    && chown -R 999:999 /opt/open5gs \
    && chmod 0755 /usr/local/bin/open5gs-entrypoint \
    && printf '%s\n' /opt/open5gs/lib /opt/open5gs/lib/*-linux-gnu > /etc/ld.so.conf.d/open5gs.conf \
    && ldconfig \
    && for binary in /opt/open5gs/bin/open5gs-*d; do \
         if ! dependencies=$(ldd "${binary}" 2>&1) || printf '%s\n' "$dependencies" | grep -q 'not found'; then \
           printf '%s\n' "$dependencies" >&2; exit 1; \
         fi; \
       done
USER 999:999
# The Gradiant UPF chart supplies privileges and creates its TUN/NAT in an init
# container. Check the rendered securityContext; USER alone does not grant them.
ENTRYPOINT ["/usr/bin/tini", "--", "/usr/local/bin/open5gs-entrypoint"]
CMD ["/bin/bash"]
