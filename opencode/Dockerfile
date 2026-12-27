# Base Image
FROM ubuntu:24.04

# Install dependencies
RUN apt-get update
RUN apt-get install -y \
        sudo \
        curl \
        iputils-ping \
        curl \
        tcpdump \
        iproute2 \
        traceroute \
        dnsutils \
        wget \
        speedtest-cli \
        fping \
        iperf3 \
        btop \
        nano \
        build-essential \
        pkg-config \
        libssl-dev \
        git \
        unzip \
        xdg-utils \
        bash-completion
RUN apt-get autoremove -y

# install uv
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

# create/update ubuntu user with 1000:1000
RUN groupadd -f -g 1000 ubuntu && \
    id -u ubuntu >/dev/null 2>&1 || useradd -m -u 1000 -g 1000 ubuntu -s /bin/bash ubuntu && \
    echo "ubuntu ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers
USER ubuntu
ENV HOME=/home/ubuntu
WORKDIR /home/ubuntu

# Install Opencode
RUN curl -fsSL https://opencode.ai/install | bash -s -- --version 2.6.7
USER root
RUN cp /home/ubuntu/.opencode/bin/opencode /usr/local/bin/opencode && \
    mkdir -p /home/ubuntu/.local/share/opencode && \
    chown -R ubuntu:ubuntu /home/ubuntu/.local /home/ubuntu/.opencode
USER ubuntu
ENV PATH="/home/ubuntu/.opencode/bin:/home/ubuntu/.local/bin:${PATH}"

# Pre-create mount parent dirs as ubuntu, otherwise Docker creates them as root
RUN mkdir -p /home/ubuntu/.config/opencode \
             /home/ubuntu/.local/share/uv \
             /home/ubuntu/.local/state \
             /home/ubuntu/repos \
             /home/ubuntu/.cache/opencode \
             /home/ubuntu/.cache/uv

ENTRYPOINT ["/bin/bash"]
CMD ["-c", "sleep infinity"]
