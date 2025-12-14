FROM NODE:25-alpine3.22

WORKDIR /app
COPY package*.json ./
#RUN npm ci
RUN npm install
COPY . .
EXPOSE 3000

CMD ["npm", "start"]

#docker build -t jovoh-react:dev .
#docker run -p 3000:3000 jovoh-react:dev
