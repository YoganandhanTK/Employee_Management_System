# Stage 1: Build the Vite React app
FROM node:20-alpine AS build
WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./
RUN npm ci

# Copy the rest of the frontend source code and build
COPY . .
RUN npm run build

# Stage 2: Serve the built static files with Nginx
FROM nginx:alpine

# Copy custom Nginx config for React Router (SPA) support
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy the Vite build output ('dist') to Nginx
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]