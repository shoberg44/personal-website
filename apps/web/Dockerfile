# installs basic linux + node
FROM node:22-alpine AS dev
WORKDIR /app

# install dependencies
COPY package*.json ./
RUN npm ci
COPY . .
EXPOSE 5173
# CMD runs once built
CMD ["npm", "run", "dev"]

# Build stage (copies dev files)
FROM dev AS build
# RUN runs while building
RUN npm run build
# Production stage
FROM nginx:alpine AS prod
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80