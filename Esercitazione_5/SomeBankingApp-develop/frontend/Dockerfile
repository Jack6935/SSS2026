FROM node:20-alpine AS build

RUN apk add --no-cache git

WORKDIR /src
RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp.git repo

WORKDIR /src/repo/frontend
RUN npm ci && npm run build

FROM nginx:alpine
COPY --from=build /src/repo/frontend/dist/*/browser /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]