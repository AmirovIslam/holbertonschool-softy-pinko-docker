# Nginx-in ən son versiyasını istifadə edirik
FROM nginx:latest

# Veb saytımızın fayllarını Docker imajına kopyalayırıq
COPY ./softy-pinko-front-end /var/www/html/softy-pinko-front-end

# Nginx konfiqurasiya faylını Docker imajına kopyalayırıq
COPY ./softy-pinko-front-end.conf /etc/nginx/conf.d/default.conf