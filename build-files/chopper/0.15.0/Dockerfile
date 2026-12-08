FROM ubuntu:noble AS app

ARG CHOPPER_VER="0.15.0"

LABEL base.image="ubuntu:noble"
LABEL dockerfile.version="1"
LABEL software="chopper"
LABEL software.version="${CHOPPER_VER}"
LABEL description="Filtering and trimming of Oxford Nanopore long reads"
LABEL website="https://github.com/wdecoster/chopper"
LABEL license="https://github.com/wdecoster/chopper/blob/master/LICENSE"
LABEL maintainer="Arnold Rodriguez"
LABEL maintainer.email="arnold.rodriguezhilario@flhealth.gov"

RUN apt-get update && apt-get install -y --no-install-recommends \
    wget \
    ca-certificates && \
    apt-get autoclean && rm -rf /var/lib/apt/lists/*

RUN wget -q https://github.com/wdecoster/chopper/releases/download/v${CHOPPER_VER}/chopper-linux-musl -O /usr/local/bin/chopper && \
    chmod +x /usr/local/bin/chopper

ENV LC_ALL=C

CMD ["chopper", "--help"]

WORKDIR /data

FROM app AS test

ARG CHOPPER_VER="0.15.0"

WORKDIR /test

RUN chopper --help && chopper --version

RUN wget -q https://raw.githubusercontent.com/wdecoster/chopper/v${CHOPPER_VER}/test-data/other-test.fastq && \
    chopper -q 10 -l 40000 -i other-test.fastq > filtered.fastq && \
    test -s filtered.fastq && \
    echo "reads in: $(( $(wc -l < other-test.fastq) / 4 ))  reads out: $(( $(wc -l < filtered.fastq) / 4 ))"
