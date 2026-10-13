# Arquitectura del backend

## 1. Descripción general

El backend de **HouseKarma** está desarrollado con Java y Spring Boot. Proporciona una API REST para gestionar las operaciones de la aplicación y centraliza la lógica de negocio, el acceso a los datos y la seguridad.

La estructura del proyecto se organiza por módulos funcionales, separando las responsabilidades en diferentes capas para facilitar el mantenimiento, las pruebas y la evolución de la aplicación.

## 2. Tecnologías principales

- **Java 21:** lenguaje de programación.
- **Spring Boot 4.1.1:** framework para desarrollar la aplicación.
- **Maven:** gestión de dependencias y construcción del proyecto.
- **MySQL 8.0:** sistema de gestión de bases de datos.
- **Spring Data JPA:** persistencia y acceso a los datos.
- **Flyway:** gestión de migraciones de la base de datos.
- **Spring Security y JWT:** autenticación y protección de recursos.
- **BCrypt:** tratamiento seguro de las contraseñas.

## 3. Organización del código

El código principal se encuentra en `src/main/java/com/housekarma/housekarma/`.

La aplicación se organiza en los siguientes módulos:

| Módulo | Responsabilidad |
|---|---|
| `auth` | Autenticación, inicio de sesión y gestión de tokens JWT. |
| `usuario` | Gestión de usuarios, registro, perfiles y operaciones relacionadas. |
| `vivienda` | Operaciones relacionadas con las viviendas. |
| `experiencia` | Gestión de experiencias de alquiler. |
| `config` | Configuración de seguridad y tratamiento global de excepciones. |

### Estructura de los módulos funcionales

Los módulos `usuario`, `vivienda` y `experiencia` siguen una organización por capas:

- **`controller/`:** recibe las peticiones HTTP y expone los endpoints de la API.
- **`dto/`:** define los objetos utilizados para recibir y devolver datos.
- **`entity/`:** contiene las entidades del modelo de datos.
- **`repository/`:** concentra el acceso a los datos mediante repositorios.
- **`service/`:** contiene la lógica de negocio y coordina las operaciones.

El módulo `auth` tiene una estructura específica que incluye controladores, DTO, servicios, excepciones y un filtro de autenticación JWT.

## 4. Configuración y recursos

Los recursos de la aplicación se encuentran en `src/main/resources/`.

- `application.properties`: configuración general.
- `application-dev.properties`: configuración del entorno de desarrollo.
- `application-prod.properties`: configuración del entorno de producción.
- `db/migration/`: scripts SQL versionados mediante Flyway.

La configuración efectiva de cada entorno depende del perfil activo y de las propiedades utilizadas al ejecutar la aplicación.

## 5. Migraciones de base de datos

Las migraciones existentes en el repositorio son:

| Migración | Finalidad indicada por el nombre del archivo |
|---|---|
| `V1__create_usuario.sql` | Creación de la estructura inicial de usuarios. |
| `V2__create_vivienda_and_experiencia_alquiler.sql` | Creación de las estructuras de viviendas y experiencias de alquiler. |
| `V3__add_casero_to_vivienda.sql` | Incorporación del casero a la estructura de viviendas. |

Flyway permite versionar los cambios del esquema y mantener un historial de las migraciones ejecutadas.

## 6. Pruebas automatizadas

Las pruebas se encuentran en `src/test/java/com/housekarma/housekarma/` y se organizan siguiendo los módulos principales de la aplicación.

La estructura incluye pruebas relacionadas con autenticación, seguridad, usuarios, viviendas y experiencias de alquiler, entre otras.

Los resultados concretos de ejecución se documentarán en la página **Pruebas e integración**, indicando el comando utilizado y el resultado verificado.

## 7. Criterios de organización

La arquitectura busca mantener separadas las responsabilidades de cada capa y módulo.

- **Separación de responsabilidades:** cada capa tiene una función definida.
- **Reutilización:** los componentes comunes se centralizan cuando corresponde.
- **Mantenibilidad:** los módulos agrupan el código por dominio funcional.
- **Testabilidad:** las pruebas se organizan junto a los módulos que verifican.
- **Evolución progresiva:** las nuevas funcionalidades deben integrarse respetando la organización existente.

## 8. Documentación relacionada

- [Archivos locales y configuración](Archivos-locales-y-configuracion)
- [Base de datos](Base-de-datos)
- [Seguridad y autenticación](Seguridad-y-autenticacion)
- [API y endpoints](API-y-endpoints)
- [Pruebas e integración](Pruebas-e-integracion)