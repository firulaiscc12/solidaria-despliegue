# Despliegue de Fiesta Solidaria en Azure

Proyecto compartido de Entorno Servidor, Diseño y Despliegue: back en Spring Boot y front en Astro, desplegados con Docker y docker-compose en una máquina virtual de Azure.

URL de acceso: `http://IP_PUBLICA` (rellenar con la IP de la máquina virtual).

## Arquitectura

```
Navegador -> Máquina virtual de Azure (Ubuntu + Docker)
               |-- contenedor solidaria-front (nginx, puerto 80)
               |-- contenedor solidaria-back  (Spring, puerto 8080, solo red interna)
                            |
                            v
                  Azure Database for MySQL (base "solidaria")

Azure Container Registry: guarda las imágenes solidaria-back y solidaria-front.
```

- El front es el Astro del grupo (rama `feature/carmen`), compilado a la carpeta `dist` y servido con nginx.
- El back es Spring Boot con Java 25 (rama `develop` del repositorio del back). Su Dockerfile compila el proyecto dentro de Docker.
- La base de datos no es un contenedor: es un servidor MySQL de Azure.
- Las contraseñas van solo en el fichero `.env` de la máquina virtual. No están en el repositorio ni en las imágenes.

## Recursos creados en Azure

| Recurso                  | Nombre                | Configuración                                                     |
| ------------------------ | --------------------- | ----------------------------------------------------------------- |
| Máquina virtual          | (nombre de la VM)     | Ubuntu Server 24.04, clave SSH, regla de entrada TCP 80 permitida |
| Registro de contenedores | (nombre del registro) | Nivel Basic, usuario administrador activado                       |
| Azure Database for MySQL | (nombre del servidor) | Servidor flexible, base de datos `solidaria`                      |

## Contenido de este repositorio

```
front/Dockerfile      imagen del front (nginx con la carpeta dist)
docker-compose.yml    levanta back y front desde el registro
.env.example          plantilla de variables (sin datos reales)
README.md
```

El Dockerfile del back está en el repositorio del back (`solidariaback`).

## Pasos del despliegue

### 1. Compilar el front

```
git clone URL_DEL_REPO_DEL_FRONT
cd frontend_astro
git checkout feature/carmen
npm install
npm run build
```

Copiar la carpeta `dist` generada dentro de `front/`.

### 2. Construir y subir las imágenes

```
git clone https://github.com/fiesta-solidaria/solidariaback.git
cd solidariaback
git checkout develop
docker build -t MIREGISTRO.azurecr.io/solidaria-back:1.0 .
cd ..
docker build -t MIREGISTRO.azurecr.io/solidaria-front:1.0 front
docker login MIREGISTRO.azurecr.io
docker push MIREGISTRO.azurecr.io/solidaria-back:1.0
docker push MIREGISTRO.azurecr.io/solidaria-front:1.0
```

El usuario y la contraseña del login salen de Claves de acceso del registro.

### 3. Crear las tablas de la base de datos

Con MySQL Workbench, conectar con el servidor de Azure, seleccionar la base `solidaria` y ejecutar los scripts del back `schema.sql` y `data.sql` (carpeta `src/main/resources/db/mysql`).

### 4. Preparar la máquina virtual

Entrar por SSH con PuTTY e instalar Docker:

```
sudo apt update
sudo apt install -y docker.io docker-compose-v2
sudo usermod -aG docker $USER
```

Cerrar la sesión y volver a entrar. Después:

```
docker login MIREGISTRO.azurecr.io
mkdir solidaria
cd solidaria
```

Crear en esa carpeta `docker-compose.yml` (copia del de este repositorio) y `.env` a partir de `.env.example`:

| Variable    | Qué es                                                          |
| ----------- | --------------------------------------------------------------- |
| REGISTRY    | Dirección del registro, por ejemplo miregistro.azurecr.io       |
| DB_URL      | Cadena JDBC del servidor MySQL de Azure con la base `solidaria` |
| DB_USERNAME | Usuario de MySQL                                                |
| DB_PASSWORD | Contraseña de MySQL                                             |
| DDL_AUTO    | `validate` (las tablas ya existen por los scripts)              |

### 5. Arrancar y comprobar

```
docker compose up -d
docker compose ps
docker compose logs backend
```

Los dos contenedores deben estar en `Up` y el log del back no debe mostrar errores de conexión con la base de datos. Abrir en el navegador `http://IP_PUBLICA` (con `http`, no `https`).

## Actualizar una versión

Repetir el paso 2 con una etiqueta nueva (por ejemplo `1.1`), cambiar la versión en `docker-compose.yml` y ejecutar en la máquina virtual:

```
docker compose pull
docker compose up -d
```
