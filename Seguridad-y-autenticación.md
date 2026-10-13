## 1. Descripción general

HouseKarma utiliza **Spring Security y JSON Web Tokens (JWT)** para gestionar la autenticación y proteger los recursos de la API REST.

El sistema permite registrar usuarios e iniciar sesión mediante credenciales. Tras una autenticación correcta, el backend genera un token JWT que el cliente puede utilizar para realizar peticiones a los endpoints protegidos.

La configuración de seguridad se encuentra principalmente en el paquete `auth/` y en la clase `config/SecurityConfig.java`.

## 2. Componentes principales

| Componente | Responsabilidad |
|---|---|
| `SecurityConfig` | Configura la cadena de filtros, las rutas públicas y la política de sesiones. |
| `AuthController` | Expone el endpoint de autenticación. |
| `AuthService` | Comprueba las credenciales y solicita la generación del token. |
| `JwtService` | Genera, firma, analiza y valida los tokens JWT. |
| `JwtAuthenticationFilter` | Extrae el token de la petición y establece la autenticación cuando es válido. |
| `PasswordEncoder` | Utiliza BCrypt para comprobar las contraseñas. |
| `GlobalExceptionHandler` | Centraliza el tratamiento de excepciones de la aplicación. |

## 3. Flujo de inicio de sesión

El proceso de autenticación sigue estos pasos:

1. El cliente envía el correo electrónico y la contraseña al endpoint de login.
2. `AuthService` busca al usuario mediante su correo electrónico.
3. El servicio comprueba la contraseña con `PasswordEncoder.matches()`.
4. Si las credenciales son correctas, `JwtService` genera un token firmado.
5. La respuesta de autenticación incluye el token, el correo electrónico y el rol del usuario.
6. El cliente utiliza el token en las peticiones posteriores que requieran autenticación.

Si el usuario no existe o la contraseña no coincide, el servicio lanza una excepción de credenciales inválidas.

## 4. Token JWT

La clase `JwtService` utiliza la biblioteca JJWT para generar y validar tokens.

El token contiene:

- **Subject:** correo electrónico del usuario.
- **Claim `rol`:** rol del usuario.
- **Fecha de emisión:** momento en que se genera el token.
- **Fecha de expiración:** momento a partir del cual deja de ser válido.
- **Firma:** permite comprobar la integridad del token.

La expiración predeterminada definida en el servicio es de `3600000` milisegundos, equivalente a una hora, si no se proporciona otro valor mediante la propiedad correspondiente.

La clave se obtiene de la propiedad `jwt.secret`, se interpreta como Base64 y se utiliza para construir la clave criptográfica de firma.

**Importante:** la clave debe mantenerse fuera del repositorio y configurarse correctamente en cada entorno. El nombre de la propiedad utilizada por el código es `jwt.secret`; no debe confundirse con otros nombres de variables que puedan aparecer en archivos de configuración o ejemplos.

## 5. Envío del token

Las peticiones a los endpoints protegidos deben incluir la cabecera HTTP:

```http
Authorization: Bearer <TOKEN_JWT>
```

El filtro `JwtAuthenticationFilter`:

1. Lee la cabecera `Authorization`.
2. Comprueba que contiene el prefijo `Bearer `.
3. Extrae el token.
4. Comprueba su validez mediante `JwtService`.
5. Obtiene el correo electrónico del token.
6. Busca al usuario en el repositorio.
7. Si el usuario existe, establece la autenticación en el contexto de seguridad de Spring.

Si no hay token, el filtro continúa la cadena de filtros. La decisión de permitir o rechazar la petición corresponde a las reglas de autorización configuradas en Spring Security.

## 6. Rutas públicas y protegidas

La configuración de `SecurityConfig` permite el acceso sin autenticación a estas operaciones:

| Método HTTP | Ruta | Acceso |
|---|---|---|
| `POST` | `/api/usuarios` | Público, registro. |
| `POST` | `/api/auth/login` | Público, inicio de sesión. |

La configuración establece que **cualquier otra petición requiere autenticación**.

Esto no significa que todos los roles tengan ya permisos diferenciados para cada operación. En la configuración revisada, la regla general exige autenticación, pero no se observan reglas específicas por rol mediante `hasRole()` o `hasAuthority()`.

El filtro incorpora la autoridad `ROLE_` seguida del nombre del rol del usuario. La existencia de esa autoridad no implica por sí sola que cada endpoint tenga autorización por rol configurada.

## 7. Contraseñas y BCrypt

El proyecto declara un `PasswordEncoder` basado en `BCryptPasswordEncoder`.

Durante el inicio de sesión, `AuthService` compara la contraseña recibida con el valor almacenado mediante `passwordEncoder.matches()`.

Buenas prácticas:

- No almacenar contraseñas en texto plano.
- No devolver contraseñas en las respuestas de la API.
- No registrar contraseñas ni tokens completos en los logs.
- Mantener las credenciales fuera del control de versiones.
- Evitar compartir tokens válidos en capturas o documentación pública.

## 8. Sesiones y CSRF

La configuración utiliza `SessionCreationPolicy.STATELESS`, por lo que Spring Security no utiliza sesiones HTTP para mantener la autenticación entre peticiones.

La configuración también desactiva la protección CSRF. Esta decisión debe evaluarse junto con el mecanismo de autenticación y la forma en que el frontend almacena y envía el token.

La política sin sesiones no elimina la necesidad de proteger los tokens ni de revisar las medidas de seguridad del navegador.

## 9. CORS e integración con Angular

En la configuración que incluye CORS, el origen permitido para el frontend local es:

```text
http://localhost:4200
```

Se permiten los métodos `GET`, `POST`, `PUT`, `PATCH`, `DELETE` y `OPTIONS`, y las cabeceras `Authorization` y `Content-Type`.

La configuración establece `allowCredentials(false)`.

Antes de desplegar el frontend, será necesario revisar los orígenes permitidos para los entornos de producción. No debe asumirse que el dominio de despliegue ya está autorizado.

## 10. Comprobaciones de seguridad

Las pruebas de autenticación y autorización deberían verificar, como mínimo:

- Inicio de sesión con credenciales correctas.
- Rechazo de credenciales incorrectas.
- Acceso a endpoints protegidos con un token válido.
- Rechazo de peticiones protegidas sin autenticación.
- Rechazo de tokens inválidos o caducados.
- Comportamiento cuando el usuario asociado al token ya no existe.
- Funcionamiento de CORS desde el origen del frontend.

Los resultados concretos deben documentarse a partir de las pruebas automatizadas y las peticiones realizadas con Postman.

## 11. Mejoras y aspectos pendientes de revisar

La autenticación es una parte del sistema de seguridad, pero no cubre por sí sola todas las necesidades de HouseKarma.

Conviene revisar y documentar posteriormente:

- Autorización específica por rol (`INQUILINO`, `CASERO` y `ADMIN`).
- Permisos sobre los recursos propios de cada usuario.
- Gestión de tokens y estrategia de cierre de sesión.
- Almacenamiento seguro del token en Angular.
- Configuración CORS por entorno.
- Gestión y rotación de secretos.
- Políticas de consentimiento y protección de datos para las futuras valoraciones mutuas.

Estos puntos no deben considerarse implementados hasta que exista una configuración y una verificación que los respalden.

## 12. Documentación relacionada

- [Arquitectura del backend](Arquitectura-del-backend)
- [Dependencias](Dependencias)
- [Base de datos](Base-de-datos)
- [API y endpoints](API-y-endpoints)
- [Pruebas e integración](Pruebas-e-integracion)
- [Integración frontend-backend](Integracion-frontend-backend)