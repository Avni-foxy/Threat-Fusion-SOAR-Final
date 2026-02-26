FROM node:18-slim

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy your React code
COPY . .

EXPOSE 3000

CMD ["npm", "start"]