FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG VITE_API_URL
RUN test -n "$VITE_API_URL" && npm run build

FROM node:22-alpine
WORKDIR /app
RUN npm install --global serve@14
COPY --from=build /app/dist ./dist
CMD ["sh", "-c", "exec serve -s dist -l tcp://0.0.0.0:${PORT:-8080}"]
