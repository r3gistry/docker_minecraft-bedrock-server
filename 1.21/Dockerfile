FROM ubuntu:noble

LABEL maintainer="R3GISTRY"
LABEL description="Minecraft-Bedrock-Server in Docker."

WORKDIR /tmp/

ADD \
https://www.minecraft.net/bedrockdedicatedserver/bin-linux/bedrock-server-1.21.121.1.zip \
.

RUN \
apt-get update \
&& apt-get -y --no-install-recommends install libcurl4t64 libssl3t64 unzip \
&& rm -rf /var/lib/apt/lists/* \
&& unzip bedrock-server-1.21.121.1.zip \
&& mkdir /usr/local/minecraft-bedrock-server/ \
&& mv bedrock_server /usr/local/minecraft-bedrock-server/minecraft-bedrock-server \
&& chmod +x /usr/local/minecraft-bedrock-server/minecraft-bedrock-server \
&& rm -r * \
&& apt-get -y --auto-remove purge unzip

VOLUME ["/mnt/minecraft-bedrock-server/"]

ENTRYPOINT ["/usr/local/minecraft-bedrock-server/minecraft-bedrock-server"]
