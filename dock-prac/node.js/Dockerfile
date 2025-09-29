FROM node:24-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --only=production

COPY . .

RUN addgroup -S student && adduser -S yash -G student \
    && chown -R yash:student /app

USER yash

EXPOSE 3000

CMD [ "node", "server.js" ]
