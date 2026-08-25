# Production web server using lightweight Alpine-based Nginx
FROM nginx:alpine

# Remove default nginx static assets and configuration
RUN rm -rf /usr/share/nginx/html/* /etc/nginx/conf.d/default.conf

# Copy custom Nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy project assets to Nginx web root
COPY . /usr/share/nginx/html/

# Expose HTTP port
EXPOSE 80

# Health check to ensure web server is active and serving traffic
HEALTHCHECK --interval=10s --timeout=3s --start-period=3s --retries=3 \
  CMD wget --quiet --tries=1 --spider http://127.0.0.1/ || exit 1

# Start Nginx in foreground
CMD ["nginx", "-g", "daemon off;"]
