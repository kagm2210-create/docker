
# Documentacion docker

- Version instalada de docker
```docker --version```

- Ver la informacion general de docker
``docker info``

# Imagen
- Descargar una imagen
```docker pull [nombre imagen: version]```
```docker pull mysql:8:0```

- Ver listado de imagenes
```docker images```

- Eliminar una imagen
```docker rmi [nombre/id]```
```docker rmi mysql```

- Construir una imagen desde un docker file
```docker build -t [nombre] .```
```docker build -t mi_imagen .```

# Contenedores
- Crear y ejecutar un contenedor
```docker run -d --name [nombre contenedor] -p [host:contenedor] [nombre imagen]```
```docker run -d --name mi_contenedor -p 3000:3306 mysql:8.0 nginx```

- Listar contenedores en ejecucion
```docker ps```

- Listar contenedores
```docker ps -a```

- Detener un contenedor
```docker stop [nombre/id]```
```docker stop mi_contenedor```

- Eliminar un contenedor (detenido)
```docker rm [nombre/id]```
```docker rm mi_contenedor```

- Eliminar forzando su detencion
```docker rm -f [dombre/id]```

- Iniciar un contentenedor 
```docker start [nombre/id]```

- Reiniciar contenedor
```docker restart [nombre/id]```


- Limpia todo lo que no se este usando (imagenes sin usar y contenedores detenidos)
```docker system prune```

# Docker compose
- Levantar servicios definidos en el docker-compose.yml
```docker compose up -d```

- Detener los servicios
```docker compose down```
