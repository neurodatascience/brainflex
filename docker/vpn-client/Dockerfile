# WireGuard VPN client for a Fed-BioMed node
#
# Adapted from Fed-BioMed (Apache-2.0):
# https://github.com/fedbiomed/fedbiomed/blob/v6.4.1/envs/vpn/docker/base/build_files/Dockerfile

# temporary builder image for boringtun (userspace implementation of wireguard)
FROM rust:1.100.1-slim-bookworm@sha256:47145dcd375f5f2a29b245a79009b5a341c6001cf42e9bff5f5e5ab9f4abf16a AS builder

RUN cargo install --locked --bin boringtun --version =0.4.0 boringtun

# runtime image: wireguard and network tools
FROM debian:bookworm-slim@sha256:99c0b25c46d0214d5a2091092e7908907dcaecd6a962cde0ac700acee222b6f3

RUN apt-get update && \
    apt-get install -y --no-install-recommends wireguard-tools iproute2 iputils-ping bash vim net-tools procps && \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /usr/local/cargo/bin/boringtun /usr/bin/

COPY entrypoint.bash entrypoint_functions.bash /
RUN chmod +x /entrypoint.bash

ENTRYPOINT ["/entrypoint.bash"]
