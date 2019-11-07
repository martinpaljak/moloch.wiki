# Build nfdump
- `./configure --with-pic`

# Build moloch
The core: `./configure --with-nfdump=path/to/nfdump/build`

- Trick nfdump headers
  - `mkdir -p capture/nfdump && touch capture/nfdump/config.h`
- re-generate autoconf (if no `./bootstrap.sh`)
  - `autoreconf --verbose --install --force`
- To work with debian dependencies for yara and maxmminddb
  - `LIBS="-lyara -lbz2" PCAP_LIBS=/usr/lib/x86_64-linux-gnu/libpcap.a ./configure --without-yara --with-nfdump=../nfdump`
