# Image nginx:alpine choisie pour sa légèreté (~23 MB)
# et parce qu'elle embarque Nginx, le serveur web de référence pour servir
# des fichiers statiques avec de hautes performances.
FROM nginx:alpine

# Supprimer la conf Nginx par défaut et la remplacer par la nôtre
# qui configure le proxy_pass vers le backend
RUN rm /etc/nginx/conf.d/default.conf
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copier les fichiers statiques dans le répertoire servi par Nginx
COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
