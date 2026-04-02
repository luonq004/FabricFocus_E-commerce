# Use Node.js 20 Alpine as base image
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Copy package.json and package-lock.json first
COPY package*.json ./

# Install dependencies (only production if needed, but everything is in dependencies here)
RUN npm install

# Copy the rest of the application code
COPY . .

# Set default environment variables
ENV PORT=8081
ENV NODE_ENV=production

# Expose the port the app runs on
EXPOSE 8081

# Start the application
CMD ["npm", "start"]
