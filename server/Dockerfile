FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --chown=node:node . .
USER node 
ENV NODE_ENV=production
ENV PORT=5001
EXPOSE 5001
CMD ["npm","start"]