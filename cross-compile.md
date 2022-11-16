## Cross compile for arm
1. Download musl
		arm64 - https://musl.cc/aarch64-linux-musl-cross.tgz
		arm - https://musl.cc/armv7l-linux-musleabihf-cross.tgz
2. Clone repo from github
	```bash
	git clone https://github.com/shafiqsaaidin/badvpn.git
	cd badvpn
	mkdir bin && cd bin
	
	SRCDIR=../ CC='armv7l-linux-musleabihf-gcc' ENDIAN=little \
	LDFLAGS='-static' \
	bash compile-tun2socks.sh
	```