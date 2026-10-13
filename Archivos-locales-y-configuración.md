## 1. Descripción general

Esta página recoge los requisitos y los pasos necesarios para preparar el entorno local de desarrollo de **HouseKarma**, ejecutar la base de datos y arrancar el backend.

## 2. Requisitos previos

Antes de iniciar el proyecto, comprueba que tienes instaladas las siguientes herramientas:

- **Java 21:** ejecución de la aplicación.
- **Maven Wrapper:** incluido en el repositorio para construir y ejecutar el proyecto.
- **Docker Desktop:** ejecución de MySQL mediante contenedores.
- **Git:** clonación del repositorio y gestión del código.
- **DBeaver:** inspección y consulta de la base de datos.
- **Postman:** envío de peticiones y comprobación de la API REST.

## 3. Clonar el repositorio

Clona el repositorio del backend y accede a su directorio raíz:

```bash
git clone https://github.com/ruddycruzc/houseKarma-backend.git
cd houseKarma-backend
```


## 4. Configuración de variables de entorno

HouseKarma necesita una configuración local para conectar el backend con MySQL y gestionar los parámetros de seguridad.

Los archivos de configuración de Spring Boot se encuentran en:

```text
src/main/resources/
├── application.properties
├── application-dev.properties
└── application-prod.properties
```

El proyecto también incluye `compose.yaml` en la raíz del repositorio para configurar los servicios de Docker Compose.

### Buenas prácticas

- No publiques contraseñas, claves JWT ni otras credenciales reales.
- Mantén los secretos locales fuera del control de versiones.
- Si utilizas un archivo `.env`, añade su nombre a `.gitignore`.
- Comprueba cómo se cargan las variables de entorno y cómo se referencian desde Spring Boot y Docker Compose.
- No compartas configuraciones de producción con el entorno de desarrollo.

**Importante:** Docker Compose puede utilizar un archivo `.env` para interpolar variables del archivo `compose.yaml`, pero eso no significa que Spring Boot cargue automáticamente ese mismo archivo. La conexión entre ambos debe estar configurada expresamente.

## 5. Arrancar MySQL con Docker

El proyecto utiliza MySQL 8.0 y dispone de un archivo `compose.yaml`.

Desde la raíz del backend, ejecuta:

```bash
docker compose up -d
```

Comprueba que el contenedor está funcionando:

```bash
docker ps
```

El entorno local documentado utiliza el contenedor `housekarma-mysql` y publica el puerto `3306` del contenedor en el puerto `3306` de la máquina anfitriona.

Si el contenedor no arranca, consulta sus registros:

```bash
docker logs housekarma-mysql
```

No elimines el contenedor ni sus volúmenes para resolver un problema sin comprobar antes si contienen datos que necesitas conservar.

## 6. Ejecutar el backend

Una vez disponible MySQL y configurada la conexión, puedes ejecutar Spring Boot mediante Maven Wrapper.

**Windows, desde Git Bash:**

```bash
./mvnw spring-boot:run
```

**Windows, desde CMD o PowerShell:**

```powershell
.\mvnw.cmd spring-boot:run
```

**Linux o macOS:**

```bash
./mvnw spring-boot:run
```

Para detener la aplicación, utiliza `Ctrl + C` en la terminal donde se está ejecutando.

La aplicación utiliza el puerto `8080` en la configuración local documentada. Antes de probar la API, confirma en los registros que Spring Boot ha arrancado correctamente y que la conexión con la base de datos se ha establecido.

## 7. Base de datos y migraciones

Flyway gestiona la evolución del esquema de MySQL mediante migraciones versionadas.

Los scripts se encuentran en:

```text
src/main/resources/db/migration/
```

Las migraciones presentes en el repositorio son:

- `V1__create_usuario.sql`
- `V2__create_vivienda_and_experiencia_alquiler.sql`
- `V3__add_casero_to_vivienda.sql`

Al iniciar la aplicación, Flyway puede aplicar las migraciones pendientes según la configuración del proyecto.

Puedes utilizar DBeaver para comprobar la estructura de la base de datos, las tablas creadas y el historial de migraciones.

## 8. Comprobaciones iniciales

Antes de empezar a probar los endpoints, verifica lo siguiente:

- [ ] Docker está iniciado.
- [ ] El contenedor MySQL está en ejecución.
- [ ] La base de datos y las credenciales configuradas coinciden con las del backend.
- [ ] Spring Boot arranca sin errores.
- [ ] Flyway completa las migraciones pendientes.
- [ ] La API responde a una petición de prueba desde Postman.

## 9. Resolución de problemas

| Problema | Qué comprobar |
|---|---|
| Docker no inicia MySQL | Estado del contenedor y registros con `docker logs housekarma-mysql`. |
| Error de conexión con MySQL | Puerto, nombre de la base de datos, usuario, contraseña y URL JDBC. |
| Spring Boot no arranca | Registros de la aplicación, configuración activa y variables necesarias. |
| Error durante las migraciones | Mensaje de Flyway, versión de la migración y estado del esquema. |
| Las variables no se reconocen | Nombre de la variable, lugar donde se define y mecanismo utilizado para cargarla. |
| El puerto está ocupado | Comprueba si otro proceso utiliza el puerto `3306` o `8080`. |

## 10. Documentación relacionada

- [Arquitectura del backend](Arquitectura-del-backend)
- [Docker](Docker)
- [Base de datos](Base-de-datos)
- [Seguridad y autenticación](Seguridad-y-autenticacion)
- [Pruebas e integración](Pruebas-e-integracion)