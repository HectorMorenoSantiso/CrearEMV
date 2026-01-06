# EMV Java con Docker Compose

Este proyecto define un Entorno Mínimo Viable (EMV) para el desarrollo de aplicaciones Java
utilizando Docker Compose.

## Requisitos previos

- Docker instalado
- Docker Compose instalado
- Git

## Estructura del proyecto

.
├── docker-compose.yml
├── README.md
└── webapps/
    └── ROOT/
        └── index.jsp

## Configuración inicial

1. Clonar el repositorio:
   git clone https://github.com/usuario/emv-java-docker.git

2. Acceder al directorio:
   cd emv-java-docker

3. Crear la carpeta webapps si no existe:
   mkdir -p webapps/ROOT

4. Crear un archivo index.jsp de prueba:
   <html>
   <body>
     <h1>Hola Mundo desde Tomcat en Docker</h1>
   </body>
   </html>

## Arranque del entorno

docker-compose up -d

## Parada del entorno

docker-compose down

## Acceso a los servicios

- Aplicación web:
  http://localhost:8080

- Base de datos PostgreSQL:
  Host: localhost
  Puerto: 5432
  Base de datos: emvdb
  Usuario: emvuser
  Contraseña: emvpass

## Notas

Los datos de PostgreSQL se almacenan en un volumen Docker para garantizar persistencia.
