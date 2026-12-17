FROM node:20-alpine AS builder

RUN apk add --no-cache git
WORKDIR /app
RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp.git .

WORKDIR /app/frontend
RUN sed -i "s|http://127.0.0.1:8000|http://localhost/api|g" src/app/core/auth.ts
RUN npm ci && npm run build && \
    mkdir -p /out && \
    if [ -d dist/*/browser ]; then cp -r dist/*/browser/* /out/; else cp -r dist/*/* /out/; fi

FROM nginx:alpine-slim
COPY --from=builder /out/ /usr/share/nginx/html/
RUN printf 'server {\n  listen 80;\n  root /usr/share/nginx/html;\n  index index.html;\n  location / { try_files $uri $uri/ /index.html; }\n}\n' > /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]