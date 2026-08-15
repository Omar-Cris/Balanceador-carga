# Balanceador-carga

Se realizo la practica de balanceo de carga con NGINX y Docker.

# Para construir y levantar los servicios:

docker-compose up --build -d

Luego abrir en el navegador la direccion http://localhost:8080 

Refrescar para ver cómo rota entre las tres versiones.

# Verificar contenedores e imágenes:

docker ps
docker images


# Parar y eliminar contenedores (limpieza):

docker-compose down
