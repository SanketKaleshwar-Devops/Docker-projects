# using base image as NGINX alpine for smaller size 
FROM nginx:stable-alpine3.21

# Remove default NGINX content
RUN rm -rf /usr/share/nginx/html/*

# Copy project files into NGINX's web directory
COPY index.html style.css script.js /usr/share/nginx/html/

# Expose HTTP port
EXPOSE 80

# Default command to run NGINX in the foreground
CMD ["nginx", "-g", "daemon off;"]