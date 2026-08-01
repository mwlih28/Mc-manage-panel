# node:20-slim, pinned by digest so a compromised/retagged upstream image
# can't silently change what CI builds and ships.
FROM node:25-slim@sha256:81db02c4b671288a03915da9534dbd54f96d0e7c24d80ccc54f5b36b2e684370
RUN apt-get update -y && apt-get install -y openssl ca-certificates && rm -rf /var/lib/apt/lists/*
WORKDIR /app

COPY package.json ./
RUN npm install --no-fund --no-audit

COPY . .
RUN ./node_modules/.bin/prisma generate
RUN npm run build

EXPOSE 3001
CMD ["sh", "-c", "./node_modules/.bin/prisma db push --accept-data-loss && node dist/index.js"]
