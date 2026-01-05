# 1. Use the official Node.js image
FROM node:20-alpine

# 2. Set the directory inside the container
WORKDIR /app

# 3. Copy package files and install dependencies
COPY package*.json ./
RUN npm install

# 4. Copy the rest of your app code
COPY . .

# 5. Build the Next.js app
RUN npm run build

EXPOSE 6071

# Tell Next.js to start on that port
CMD ["npm", "start", "--", "-p", "6071"]