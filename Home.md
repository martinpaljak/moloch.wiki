# Build nfdump
- `./configure --with-pic`

# Build moloch
Debian dependencies for yara and maxmminddb

- `mkdir -p capture/nfdump && touch capture/nfdump/config.h`
- `autoreconf --verbose --install`
- `LIBS="-lyara -lbz2" PCAP_LIBS=/usr/lib/x86_64-linux-gnu/libpcap.a ./configure --without-yara --with-nfdump=../nfdump`
