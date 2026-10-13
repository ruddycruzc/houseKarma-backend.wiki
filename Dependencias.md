## 1. Descripción general

El backend de **HouseKarma** utiliza Maven para gestionar las dependencias, compilar el código y ejecutar las pruebas automatizadas.

Las dependencias se declaran en el archivo `pom.xml`, situado en la raíz del repositorio. La versión de Java configurada es **21** y el proyecto utiliza **Spring Boot 4.1.1**.

## 2. Dependencias principales

| Dependencia | Uso |
|---|---|
| `spring-boot-starter-webmvc` | Desarrollo de la API HTTP y los controladores REST. |
| `spring-boot-starter-data-jpa` | Persistencia y operaciones con entidades mediante JPA. |
| `mysql-connector-j` | Conexión con MySQL en tiempo de ejecución. |
| `spring-boot-starter-flyway` | Integración de Flyway con Spring Boot. |
| `flyway-mysql` | Soporte de Flyway para MySQL. |
| `spring-boot-starter-validation` | Validación de datos de entrada. |
| `spring-boot-starter-security` | Configuración de seguridad de la aplicación. |
| `spring-boot-starter-security-oauth2-client` | Funcionalidades de cliente OAuth 2.0 y OpenID Connect. |
| `springdoc-openapi-starter-webmvc-ui` | Generación de documentación OpenAPI y una interfaz Swagger UI. |
| `lombok` | Reducción de código repetitivo en Java mediante procesamiento de anotaciones. |

La presencia de una dependencia en `pom.xml` no implica que todas sus funcionalidades estén configuradas o se utilicen actualmente.

## 3. Autenticación mediante JWT

El proyecto incorpora la biblioteca **JJWT**, versión `0.12.6`, mediante tres dependencias:

- `jjwt-api`: API pública para trabajar con tokens JWT.
- `jjwt-impl`: implementación de la biblioteca, incluida en tiempo de ejecución.
- `jjwt-jackson`: integración con Jackson para la serialización y deserialización de datos.

Estas dependencias respaldan la implementación de JWT del backend. La configuración concreta se documenta en la página **Seguridad y autenticación**.

## 4. Dependencias de pruebas

El `pom.xml` incluye las siguientes dependencias con alcance de pruebas:

| Dependencia | Uso |
|---|---|
| `spring-boot-starter-data-jpa-test` | Soporte de pruebas relacionadas con persistencia y JPA. |
| `spring-boot-starter-security-test` | Herramientas de prueba para funcionalidades de seguridad. |
| `spring-boot-starter-webmvc-test` | Soporte de pruebas para la capa web MVC. |

Estas dependencias facilitan la creación de pruebas automatizadas para los controladores, servicios, repositorios y componentes de seguridad.

## 5. Herramientas de desarrollo

Además de las dependencias declaradas en Maven, el flujo de trabajo utiliza herramientas externas:

| Herramienta | Finalidad |
|---|---|
| Java 21 | Ejecución y desarrollo del backend. |
| Maven Wrapper | Ejecución de Maven con la configuración del proyecto. |
| Docker Compose | Gestión del entorno local de MySQL. |
| MySQL 8.0 | Persistencia relacional. |
| Postman | Pruebas manuales de los endpoints HTTP. |
| DBeaver | Inspección de tablas, relaciones y datos. |
| Git y GitHub | Control de versiones y colaboración. |

Estas herramientas no deben confundirse con las librerías que se descargan como dependencias del proyecto.

## 6. Consultar las dependencias

Para revisar las dependencias declaradas, abre `pom.xml`.

También puedes generar un listado de las dependencias resueltas por Maven mediante:

```bash
./mvnw dependency:tree
```

En Windows, desde CMD o PowerShell:

```powershell
.\mvnw.cmd dependency:tree
```

Para comprobar que el proyecto compila y ejecutar las pruebas:

```bash
./mvnw verify
```

El resultado de estos comandos debe comprobarse en el entorno local. La documentación no presupone que una ejecución concreta haya finalizado correctamente.

## 7. Gestión de dependencias

Para mantener el proyecto estable:

- Añadir dependencias únicamente cuando exista una necesidad técnica.
- Revisar la compatibilidad de las versiones antes de actualizar.
- Mantener las dependencias de pruebas con alcance `test` cuando corresponda.
- Evitar duplicar librerías que proporcionen la misma funcionalidad sin una justificación.
- Revisar las vulnerabilidades conocidas y mantener las dependencias actualizadas de forma controlada.

## 8. Documentación relacionada

- [Arquitectura del backend](Arquitectura-del-backend)
- [Archivos locales y configuración](Archivos-locales-y-configuracion)
- [Base de datos](Base-de-datos)
- [Seguridad y autenticación](Seguridad-y-autenticacion)
- [Pruebas e integración](Pruebas-e-integracion)