FROM node:20-alpine

WORKDIR /app

# Copy package files first (better caching)
COPY package*.json ./

# Install only production dependencies
RUN npm install --production

# Copy application code
COPY . .

EXPOSE 3000

CMD ["npm", "start"]
