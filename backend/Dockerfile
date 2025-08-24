# Backend Dockerfile
FROM node:20-alpine

# Set working directory
WORKDIR /usr/src/app

# Copy package files first (better caching)
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy backend source code
COPY . .

# Expose the backend port (example: 5000)
EXPOSE 5000

# Run backend server
CMD ["npm", "start"]
