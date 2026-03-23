FROM nginx:1.24-alpine

# Install curl for healthchecks, bash, openssl for initial certs, and nss-tools for mkcert
RUN apk add --no-cache curl bash nss-tools openssl

# Install mkcert from binary release
RUN curl -fsSL "https://dl.filippo.io/mkcert/latest?for=linux/amd64" -o /usr/local/bin/mkcert \
    && chmod +x /usr/local/bin/mkcert

# Create certs directory and generate a self-signed cert so Nginx can start before mkcert runs
RUN mkdir -p /etc/nginx/certs \
    && openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
       -keyout /etc/nginx/certs/nginx.key \
       -out /etc/nginx/certs/nginx.crt \
       -subj "/C=US/ST=Dev/L=Docker/O=Laravel/CN=localhost"

# Copy the Nginx configuration for Laravel
COPY conf/default.conf /etc/nginx/conf.d/default.conf

WORKDIR /var/www/html
