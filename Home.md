## Build nfdump
- `./configure --with-pic`

## Build moloch
The core: `./configure --with-nfdump=path/to/nfdump/build`

- Trick nfdump headers
  - `mkdir -p capture/nfdump && touch capture/nfdump/config.h`
- re-generate autoconf (if no `./bootstrap.sh`)
  - `autoreconf --verbose --install --force`
- To work with debian dependencies for yara and maxminddb
  - `LIBS="-lyara -lbz2" PCAP_LIBS=/usr/lib/x86_64-linux-gnu/libpcap.a ./configure --without-yara --with-nfdump=../nfdump`

# Use
`moloch-capture -N <same argument as nfdump -R> -t <sometag>`

From moloch `bpf` is used to filter flows and plugins can be used as usual (WISE)

## Dockerfile
```
FROM debian:buster
RUN apt-get update && apt-get install -qq \
 libpcap-dev \
 libtool \
 autoconf \
 automake \
 pkg-config \
 flex \
 bison \
 libbz2-dev \
 build-essential \
 uuid-dev \
 git \
 libglib2.0-dev \
 libyaml-dev \
 libpcre3-dev \
 libyara-dev \
 libmaxminddb-dev \
 libcurl4-openssl-dev

RUN git clone https://github.com/phaag/nfdump
RUN (cd nfdump && ./bootstrap && ./configure --with-pic && make)
RUN git clone https://github.com/martinpaljak/moloch -b nfdump
RUN (cd moloch && \
mkdir -p capture/nfdump && \
touch capture/nfdump/config.h && \
autoreconf --force --install && \
LIBS="-lyara -lbz2" PCAP_LIBS=/usr/lib/x86_64-linux-gnu/libpcap.a ./configure --without-yara --with-nfdump=../nfdump && \
make)
```