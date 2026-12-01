# Etapa 1: Construcción de producción de React
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json yarn.lock* ./
RUN yarn install --frozen-lockfile || npm install
COPY . .
RUN yarn build || npm run build

# Etapa 2: Servidor web Nginx para SPA
FROM nginx:alpine
COPY --from=builder /app/build /usr/share/nginx/html
RUN printf 'server {\n listen 80;\n location / {\n  root /usr/share/nginx/html;\n  index index.html;\n  try_files $uri $uri/ /index.html;\n }\n}\n' > /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
