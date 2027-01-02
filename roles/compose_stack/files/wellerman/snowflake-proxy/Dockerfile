# Cross-compiles the Snowflake proxy for wellerman (armv7). Upstream publishes
# amd64/arm64 only. Build on warrig, no emulation needed (pure Go, FROM scratch):
#   docker buildx build --platform linux/arm/v7 -t snowflake-proxy:v2.15.5-armv7 --load .
#   docker save snowflake-proxy:v2.15.5-armv7 | ssh pirate@wellerman docker load
# To upgrade, bump the version here, in the commands above and in
# docker-compose.yml, build and load, then run configure_compose_snowflake_proxy.yml.
FROM --platform=$BUILDPLATFORM golang:1.26 AS build
RUN git clone --depth 1 --branch v2.15.5 https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/snowflake.git /src
WORKDIR /src/proxy
RUN CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7 go build -ldflags '-w -s' -o /proxy .

FROM scratch
COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=build /proxy /bin/proxy
ENTRYPOINT ["/bin/proxy"]
