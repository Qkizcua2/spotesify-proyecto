# SpotESIfy API — Dockerfile
FROM node:20-alpine

#Creamos el usuario y añadimos curl para el healthcheck
RUN apk add --no-cache curl && adduser -D spotesify

WORKDIR /app

#Optimizamos las capas copiando primero el package.json
COPY package*.json ./
RUN npm install

#Copiamos el resto del código y asignamos los permisos
COPY --chown=spotesify:spotesify . .

#Principio de Menor Privilegio
USER spotesify

EXPOSE 5000
CMD ["npm", "start"]
