FROM node:18-alpine
WORKDIR /usr/src/app
COPY package*.json ./

ENV NODE_OPTIONS=--openssl-legacy-provider

RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]