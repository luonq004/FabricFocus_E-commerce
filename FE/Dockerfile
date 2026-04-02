# Stage 1: Build stage
FROM node:20-alpine AS build

# Set working directory
WORKDIR /app

# Copy package.json and package-lock.json first to cache layers
COPY package*.json ./

# Install dependencies (use npm ci for reproducible builds in CI/CD)
RUN npm install

# Copy the rest of the application code
COPY . .

# Build the application
RUN npm run build

# Stage 2: Production stage
FROM nginx:stable-alpine

# Copy the build output from the build stage to Nginx content directory
COPY --from=build /app/dist /usr/share/nginx/html

# Replace default nginx configuration with our custom one for SPA routing
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Expose port 80
EXPOSE 80

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]
