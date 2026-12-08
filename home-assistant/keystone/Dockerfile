# Supervisor builds only this wrapper. Keystone and PostgreSQL come from the
# released image for the host platform, which BuildKit sets in TARGETARCH. On
# amd64, that is the Intel image, so Intel GPUs get OpenVINO and VA-API. It
# still runs on other amd64 hosts.
#
# Supervisor passes the app's version from config.yaml as BUILD_VERSION, and
# scripts/release.py keeps it equal to the Keystone release, so each app version
# runs that release's image. Builds outside Supervisor use the latest release.
ARG BUILD_VERSION=latest
FROM ghcr.io/seearms/keystone-aio:${BUILD_VERSION}-intel AS base-amd64
# Intel NPU user-space Level Zero driver and compiler (host kernel provides intel_vpu).
ARG NPU_DRIVER_VERSION=v1.39.1
ARG NPU_DRIVER_ARCHIVE=linux-npu-driver-v1.39.1.20261119-44517102376-ubuntu2404.tar.gz
RUN set -eu; \
    temp_dir=$(mktemp -d); \
    trap 'rm -rf "$temp_dir"' EXIT; \
    install -d -o _apt -m 0755 "$temp_dir"; \
    /usr/lib/apt/apt-helper download-file \
        "https://github.com/intel/linux-npu-driver/releases/download/${NPU_DRIVER_VERSION}/${NPU_DRIVER_ARCHIVE}" \
        "$temp_dir/npu.tar.gz"; \
    tar -xzf "$temp_dir/npu.tar.gz" -C "$temp_dir"; \
    rm -f "$temp_dir"/*-dbgsym_*.deb; \
    apt-get update; \
    apt-get install -y --no-install-recommends "$temp_dir"/*.deb; \
    rm -rf /var/lib/apt/lists/*
FROM ghcr.io/seearms/keystone-aio:${BUILD_VERSION} AS base-arm64
FROM base-${TARGETARCH}

ARG KEYSTONE_REPO=andreivreja/keystone
ARG KEYSTONE_REF=main
ADD https://api.github.com/repos/${KEYSTONE_REPO}/git/refs/heads/${KEYSTONE_REF} /tmp/keystone-ref.json
RUN pip install --no-cache-dir --no-deps --force-reinstall \
    "https://github.com/${KEYSTONE_REPO}/archive/refs/heads/${KEYSTONE_REF}.tar.gz" \
    && rm -f /tmp/keystone-ref.json

RUN mkdir -p /config \
    && (grep -q '/dev/accel/accel\*' /app/docker/aio-entrypoint.sh \
        || sed -i 's|/dev/kfd;|/dev/kfd /dev/accel/accel*;|' /app/docker/aio-entrypoint.sh)

ENV KEYSTONE_CONFIG=/config/config.yaml

COPY run.py /app/ha-run.py
RUN install -d -m 0755 /app/ha-bin \
    && printf '#!/bin/sh\nexec python3 /app/ha-run.py --cli "$@"\n' >/app/ha-bin/keystone \
    && chmod 0755 /app/ha-bin/keystone
ENV PATH=/app/ha-bin:$PATH
ENTRYPOINT ["python3", "/app/ha-run.py"]
