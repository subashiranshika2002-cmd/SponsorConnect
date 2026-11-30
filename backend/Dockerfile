#instructions of making docker image
#folders are creted as app in working in container
#copy the files as package.json and  package-lock.json files
#RUN npm ci --omit=dev to do -intall the depenceides to the backend when building the image 


FROM node:24-bookworm-slim AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

FROM node:24-bookworm-slim

RUN apt-get update && apt-get upgrade -y \
    && rm -rf /var/lib/apt/lists/* \
    && rm -rf /usr/local/lib/node_modules/npm \
    && rm -f /usr/local/bin/npm /usr/local/bin/npx

WORKDIR /app

COPY --from=build /app/node_modules ./node_modules

COPY . .

ENV NODE_ENV=production

EXPOSE 5000

CMD ["node", "server.js"]
