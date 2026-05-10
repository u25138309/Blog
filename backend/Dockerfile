FROM node:20 AS build

WORKDIR /app

COPY package*.json ./

RUN npm install --include=optional

COPY . .

RUN npm rebuild sharp

RUN npm run build

EXPOSE 1337

CMD ["npm", "run", "develop"]