#instructions of making docker image
#folders are creted as app in working in container
#copy the files as package.json and  package-lock.json files
#RUN npm ci --omit=dev to do -intall the depenceides to the backend when building the image 
FROM node:24-bookworm-slim

WORKDIR /app 

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

ENV NODE_ENV=production

EXPOSE 5000

CMD ["node", "server.js"]
