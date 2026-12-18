FROM node:24.23.0-bookworm-slim

WORKDIR /usr/src/app

# OS パッケージを最新にする
RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/*

# Install node modules (package-lock.json のとおりに入れる。本番の依存のみ)
COPY package*.json ./
RUN npm ci --omit=dev

# Copy
COPY . ./

# Start a container with this line.
ENTRYPOINT [ ":" ]
