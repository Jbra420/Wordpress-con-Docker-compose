# Informe de práctica: Despliegue de WordPress y MySQL con Docker Compose

| | |
|---|---|
| **Estudiante** | Juan Bravo |
| **Asignatura** | Tendencias Tecnológicas |
| **Docente** | Marco Guaman |
| **Fecha** | 1 de diciembre de 2026 |

---

## 1. Objetivo

Desplegar un sitio WordPress usando Docker Compose, con dos contenedores (uno para WordPress y otro para MySQL) que se comunican por una red propia y guardan su información en volúmenes, de modo que los datos no se pierdan al apagar o eliminar los contenedores.

## 2. Herramientas utilizadas

| Herramienta | Versión |
|---|---|
| Sistema operativo | macOS |
| Docker Engine | 29.1.2 |
| Docker Compose | v2.40.3 |
| Imagen de base de datos | `mysql:8.0` |
| Imagen de WordPress | `wordpress:latest` (WordPress 7.1.5, Apache 2.4 + PHP 8.3) |
| Navegador | Google Chrome |

## 3. Análisis previo

Antes de escribir el archivo pensé en qué necesita cada pieza:

- **MySQL** necesita una contraseña de root, una base de datos creada para WordPress y un usuario con permisos sobre ella. Todo esto se le pasa con variables de entorno.
- **WordPress** necesita saber *dónde* está la base de datos (host y puerto), *cuál* es la base y *con qué usuario* entrar. Las credenciales deben coincidir con las de MySQL.
- Para que se encuentren, ambos contenedores van en la **misma red**. Dentro de una red de Docker, cada servicio se puede llamar por su nombre, así que WordPress se conecta a `db:3306` sin conocer ninguna IP.
- Para no perder información se necesitan **dos volúmenes**: uno para `/var/lib/mysql` (los datos de la BD) y otro para `/var/www/html` (archivos de WordPress: temas, plugins, imágenes subidas).
- WordPress no debe arrancar antes de que MySQL esté listo; si no, falla la primera conexión. Por eso añadí un `healthcheck` a MySQL y una condición `service_healthy` en WordPress.
- Las contraseñas las dejé en un archivo `.env` aparte para no escribirlas directamente en el `docker-compose.yml`.

## 4. Estructura del proyecto

```
Practica-WordPress-Docker-Compose/
├── .env                    # credenciales de MySQL (no se sube al repositorio)
├── .env.example            # plantilla del .env
├── .gitignore
├── docker-compose.yml      # definición de servicios, red y volúmenes
├── INFORME.md              # este informe
├── README.md
└── capturas/               # evidencias de cada paso
```

Para reproducir la práctica después de clonar el repositorio:

```bash
cp .env.example .env
docker compose up -d
```

![Estructura del proyecto](capturas/01-estructura-proyecto.png)

## 5. Desarrollo

### 5.1 Creación del archivo `docker-compose.yml`

Este es el archivo completo. Define dos servicios (`db` y `wordpress`), una red (`red_wordpress`) y dos volúmenes (`db_data` y `wp_data`).

```yaml
services:

  # ---------- Base de datos ----------
  db:
    image: mysql:8.0
    container_name: wp_mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql          # persistencia de la BD
    networks:
      - red_wordpress
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-p${MYSQL_ROOT_PASSWORD}"]
      interval: 10s
      timeout: 5s
      retries: 10

  # ---------- WordPress ----------
  wordpress:
    image: wordpress:latest
    container_name: wp_app
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy      # espera a que MySQL esté listo
    ports:
      - "8080:80"                       # http://localhost:8080
    environment:
      WORDPRESS_DB_HOST: db:3306        # nombre del servicio = hostname en la red
      WORDPRESS_DB_NAME: ${MYSQL_DATABASE}
      WORDPRESS_DB_USER: ${MYSQL_USER}
      WORDPRESS_DB_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - wp_data:/var/www/html           # persistencia de archivos de WordPress
    networks:
      - red_wordpress

networks:
  red_wordpress:
    driver: bridge

volumes:
  db_data:
  wp_data:
```

![Contenido del docker-compose.yml](capturas/02-docker-compose-yml.png)

### 5.2 Configuración del servicio MySQL

En el servicio `db` se definen las credenciales de acceso mediante variables de entorno que se leen del archivo `.env`:

| Variable | Para qué sirve |
|---|---|
| `MYSQL_ROOT_PASSWORD` | Contraseña del usuario administrador `root` |
| `MYSQL_DATABASE` | Base de datos que se crea al iniciar (`wordpress_db`) |
| `MYSQL_USER` | Usuario que usará WordPress (`wp_usuario`) |
| `MYSQL_PASSWORD` | Contraseña de ese usuario |

El puerto 3306 **no** se publica hacia el equipo: solo WordPress necesita llegar a la base y lo hace por la red interna, lo cual es más seguro.

![Archivo .env con las credenciales](capturas/03-variables-entorno.png)

### 5.3 Configuración del servicio WordPress

WordPress recibe los parámetros de conexión con variables que empiezan por `WORDPRESS_DB_`. El valor importante es `WORDPRESS_DB_HOST: db:3306`: `db` es el nombre del servicio de MySQL y Docker lo resuelve automáticamente a la IP del contenedor. El puerto 80 del contenedor se publica en el 8080 del equipo para abrirlo en el navegador.

### 5.4 Red para la comunicación entre servicios

Se definió la red `red_wordpress` con driver `bridge`. Los dos servicios están conectados a ella, por eso pueden verse entre sí, mientras que quedan aislados de otros contenedores que no estén en esa red.

### 5.5 Volúmenes para la persistencia

| Volumen | Ruta en el contenedor | Qué guarda |
|---|---|---|
| `db_data` | `/var/lib/mysql` | Tablas y datos de MySQL |
| `wp_data` | `/var/www/html` | Núcleo de WordPress, temas, plugins y archivos subidos |

### 5.6 Ejecución con Docker Compose

Desde la carpeta del proyecto ejecuté:

```bash
docker compose up -d
```

Docker creó la red, los dos volúmenes y los contenedores. Se ve que WordPress espera a que MySQL esté **Healthy** antes de arrancar, gracias al `healthcheck`.

![docker compose up -d](capturas/04-docker-compose-up.png)

Luego comprobé el estado con `docker compose ps`: los dos contenedores están en ejecución, MySQL aparece como `healthy` y WordPress expone el puerto `8080->80`.

![docker compose ps](capturas/05-docker-compose-ps.png)

### 5.7 Verificación de la red, los volúmenes y la comunicación

Se confirma que existe la red `red_wordpress`, que ambos contenedores tienen una IP dentro de ella y que se crearon los dos volúmenes:

![Red y volúmenes](capturas/06-red-y-volumenes.png)

Para comprobar la comunicación:

1. Desde el contenedor de WordPress, el nombre `db` se resuelve a la IP del contenedor de MySQL (`172.21.0.2`).
2. Con el usuario `wp_usuario` se entra a MySQL y aparece la base `wordpress_db`.
3. `curl` a `http://localhost:8080` responde Apache/PHP con una redirección a la página de instalación.

![Comunicación entre WordPress y MySQL](capturas/07-comunicacion-wordpress-mysql.png)

### 5.8 Verificación desde el navegador e instalación de WordPress

Al abrir `http://localhost:8080` aparece el asistente de instalación, que pide el idioma. Elegí **Español**.

![Selección de idioma](capturas/08-wordpress-seleccion-idioma.png)

Llené los datos del sitio: título, usuario administrador, contraseña y correo. No pidió datos de la base de datos porque ya los recibió del `docker-compose.yml`, lo que confirma que la conexión con MySQL funciona.

![Formulario de instalación](capturas/09-wordpress-formulario-instalacion.png)

La instalación terminó correctamente:

![Instalación exitosa](capturas/10-wordpress-instalacion-exitosa.png)

### 5.9 Acceso al panel de administración

Entré por `http://localhost:8080/wp-login.php` con el usuario creado:

![Inicio de sesión](capturas/11-wordpress-login.png)

Y llegué al **Escritorio** del panel de administración:

![Panel de administración](capturas/12-panel-administracion.png)

El sitio público también carga con el título configurado:

![Sitio público](capturas/13-sitio-publico.png)

### 5.10 Prueba de persistencia

Para comprobar que los volúmenes realmente funcionan, eliminé los contenedores y la red con `docker compose down` (sin la opción `-v`, así que los volúmenes se conservan) y los volví a crear con `docker compose up -d`. Al consultar la base de datos, el título del sitio y el usuario `admin_practica` siguen ahí: no hubo que reinstalar nada.

![Prueba de persistencia](capturas/14-prueba-persistencia.png)

## 6. Comandos útiles

| Comando | Qué hace |
|---|---|
| `docker compose up -d` | Crea y arranca los servicios en segundo plano |
| `docker compose ps` | Muestra el estado de los contenedores |
| `docker compose logs -f wordpress` | Muestra los registros de WordPress en vivo |
| `docker compose down` | Detiene y elimina contenedores y red (conserva los volúmenes) |
| `docker compose down -v` | Lo mismo, pero **borra también los volúmenes** (se pierden los datos) |

## 7. Problemas encontrados y cómo los resolví

- **Docker no estaba corriendo.** Al primer intento salió `Cannot connect to the Docker daemon`. Bastó con abrir Docker Desktop y esperar a que el motor iniciara.
- **WordPress arrancando antes que MySQL.** Es un error típico con `depends_on` simple, porque solo espera a que el contenedor *inicie*, no a que la base esté lista. Lo evité con un `healthcheck` en MySQL y `condition: service_healthy`.

## 8. Conclusiones

- Docker Compose permite levantar una aplicación de varios servicios con un solo archivo y un solo comando, y que cualquiera la reproduzca igual en otro equipo.
- Las variables de entorno son la forma de conectar los servicios: las credenciales de WordPress tienen que coincidir con las que se definen en MySQL.
- La red definida por el usuario da resolución de nombres automática, por eso basta con escribir `db` como host.
- Los volúmenes separan los datos del ciclo de vida del contenedor; se pudo borrar y recrear todo sin perder el sitio.
- El `healthcheck` mejora la confiabilidad del arranque.

## 9. Referencias

- Documentación de Docker Compose: <https://docs.docker.com/compose/>
- Imagen oficial de WordPress: <https://hub.docker.com/_/wordpress>
- Imagen oficial de MySQL: <https://hub.docker.com/_/mysql>
