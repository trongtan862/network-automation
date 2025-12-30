FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV PIP_NO_CACHE_DIR=1

RUN apt-get update &&     apt-get install -y       python3       python3-pip       openssh-client       git       ca-certificates &&     rm -rf /var/lib/apt/lists/*

RUN python3 -m pip install --upgrade pip

COPY requirements.txt /tmp/requirements.txt
COPY requirements.yml /tmp/requirements.yml

RUN pip install -r /tmp/requirements.txt

RUN ansible-galaxy collection install -r /tmp/requirements.yml

WORKDIR /work
CMD ["/bin/bash"]
