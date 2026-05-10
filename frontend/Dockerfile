FROM node:20 AS build

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

EXPOSE 3000

CMD ["sh", "-c", "NUXT_PUBLIC_API_URL=http://strapi:1337 node .output/server/index.mjs"]