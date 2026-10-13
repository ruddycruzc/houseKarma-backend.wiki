## 1. Descripción general

HouseKarma utiliza Docker Compose para ejecutar MySQL en un contenedor, facilitando la preparación del entorno de desarrollo y evitando tener que instalar el servidor de base de datos directamente en el sistema operativo.

La configuración de los servicios se encuentra en el archivo `compose.yaml`, situado en la raíz del repositorio del backend.

## 2. Requisitos previos

Antes de ejecutar los comandos, comprueba que tienes:

- Docker Desktop instalado y en ejecución.
- El repositorio del backend descargado.
- El archivo `compose.yaml` configurado.
- Las variables de entorno necesarias definidas localmente.

## 3. Estructura de la configuración

El archivo `compose.yaml` define los servicios y parámetros necesarios para levantar el entorno de contenedores.

En HouseKarma, el servicio de base de datos utiliza MySQL 8.0. La configuración debe especificar correctamente la imagen, los puertos, las credenciales y, si corresponde, los volúmenes persistentes.

No se deben incluir contraseñas reales directamente en el archivo versionado.

## 4. Arrancar el contenedor

Desde la raíz del backend, ejecuta:

```bash
docker compose up -d
```

El parámetro `-d` inicia los servicios en segundo plano, dejando libre la terminal.

## 5. Comprobar el estado

Para comprobar qué contenedores están en ejecución:

```bash
docker ps
```

El contenedor de MySQL utilizado en el entorno de desarrollo se identifica como `housekarma-mysql`.

Para consultar también los contenedores detenidos:

```bash
docker ps -a
```

## 6. Consultar los registros

Si MySQL no arranca o el backend no consigue conectarse, consulta los registros del contenedor:

```bash
docker logs housekarma-mysql
```

Para seguir los registros mientras se producen nuevos mensajes:

```bash
docker logs -f housekarma-mysql
```

Para dejar de seguirlos, pulsa `Ctrl + C`. Esto no detiene el contenedor.

## 7. Detener los servicios

Para detener los servicios definidos en el archivo Compose:

```bash
docker compose stop
```

Para detenerlos y eliminar los contenedores creados por Compose:

```bash
docker compose down
```

**Importante:** `docker compose down` no elimina los volúmenes nombrados salvo que se indique expresamente. Antes de eliminar volúmenes, comprueba si contienen datos que necesitas conservar.

## 8. Conexión con el backend

El backend de Spring Boot necesita una URL JDBC válida y las credenciales correspondientes para conectarse a MySQL.

En el entorno local, comprueba:

- Que el contenedor de MySQL está en ejecución.
- Que el puerto configurado coincide con el publicado por Docker.
- Que la base de datos y el usuario existen.
- Que las credenciales coinciden entre la configuración de MySQL y la del backend.
- Que Spring Boot utiliza el perfil y las variables de entorno esperados.

Si el backend se ejecuta directamente en el ordenador, la conexión suele utilizar el puerto publicado en la máquina anfitriona. Si se ejecuta dentro de otro contenedor, la dirección de conexión puede ser diferente.

## 9. Comprobaciones con DBeaver

DBeaver permite inspeccionar la base de datos mientras MySQL se ejecuta en Docker.

Para revisar la conexión local, utiliza los valores que correspondan a tu configuración:

- **Motor:** MySQL.
- **Host:** `localhost`, si el puerto está publicado en la máquina anfitriona.
- **Puerto:** `3306`, según la configuración local documentada.
- **Base de datos:** la definida en la configuración del proyecto.
- **Usuario y contraseña:** los configurados localmente.

Una vez establecida la conexión, puedes comprobar las tablas, consultar datos y revisar el historial de migraciones de Flyway.

## 10. Problemas habituales

| Problema | Comprobación recomendada |
|---|---|
| Docker no está disponible | Verificar que Docker Desktop está iniciado. |
| El contenedor se detiene | Consultar `docker logs housekarma-mysql`. |
| El puerto está ocupado | Comprobar si otro servicio utiliza el puerto `3306`. |
| Error de autenticación | Revisar las credenciales configuradas. |
| El backend no conecta con MySQL | Verificar la URL JDBC, el puerto y la dirección del servidor. |
| No aparecen los datos anteriores | Revisar la configuración de volúmenes y confirmar que se está utilizando el contenedor correcto. |

## 11. Documentación relacionada

- [Archivos locales y configuración](Archivos-locales-y-configuracion)
- [Base de datos](Base-de-datos)
- [Seguridad y autenticación](Seguridad-y-autenticacion)
- [Pruebas e integración](Pruebas-e-integracion)