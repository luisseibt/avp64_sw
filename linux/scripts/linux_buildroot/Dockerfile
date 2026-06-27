FROM ubuntu:24.04
WORKDIR /app
RUN apt-get update && apt-get -y install \
    build-essential \
    libncurses-dev \
    file \
    wget \
    cpio \
    python3 \
    unzip \
    rsync \
    bc \
    git \
    libssl-dev \
    device-tree-compiler

# Die ARM-Toolchain wurde hier gelöscht!

ENTRYPOINT ["/app/docker_entrypoint.sh"]