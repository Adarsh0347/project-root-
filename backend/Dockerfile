FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build
RUN npm install -g typescript

FROM node:20-alpine

WORKDIR /app

COPY --from=builder /app .

CMD ["node", "dist/index.js"]

# Stage 2: Lightweight production image
FROM node:20-alpine

WORKDIR /app

COPY --from=builder /app ./

EXPOSE 5000

CMD ["npm", "start"]



