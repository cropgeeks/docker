FROM debian:trixie-slim

ENV DEBIAN_FRONTEND=noninteractive

# Install Nginx and Lua support
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        libnginx-mod-http-lua \
        libnginx-mod-stream \
        lua-cjson \
        nginx

# Install CrowdSec Nginx bouncer only
RUN curl -fsSL https://install.crowdsec.net | sh && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        crowdsec-nginx-bouncer && \
    rm -rf /var/lib/apt/lists/*

EXPOSE 80 443

STOPSIGNAL SIGQUIT

CMD ["nginx", "-g", "daemon off;"]
