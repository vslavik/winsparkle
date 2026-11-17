#
# Build from top directory:
# docker build -f tools/Dockerfile -t winsparkle-tool .
#

FROM alpine AS build
RUN apk add --no-cache build-base pkgconf libsodium-dev
WORKDIR /src
COPY 3rdparty/argparse/include/ 3rdparty/argparse/include/
COPY 3rdparty/ed25519/src/ 3rdparty/ed25519/src/
COPY include/winsparkle-version.h include/
COPY src/base64.h src/mmap.h src/
COPY tools/Makefile tools/winsparkle-tool.cpp tools/
RUN make -C tools

FROM alpine
RUN apk add --no-cache libstdc++ libsodium
COPY --from=build /src/tools/winsparkle-tool /usr/local/bin/
WORKDIR /work
ENTRYPOINT ["winsparkle-tool"]
