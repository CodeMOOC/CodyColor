
FROM node:24-alpine

WORKDIR /usr/src/app

# Install dependencies
COPY package*.json ./
RUN npm ci --omit=dev

# Install app
COPY . ./

# Run Node
CMD ["npm", "start"]
