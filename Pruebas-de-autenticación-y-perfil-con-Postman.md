## 1. Registro de usuario

- **Método:** `POST`
- **Endpoint:** `/api/usuarios`
- **Resultado esperado:** `201 Created`

Se registra un usuario con rol `INQUILINO`. La respuesta devuelve sus datos de perfil y el identificador asignado por la base de datos, sin exponer la contraseña.

## 2. Inicio de sesión

- **Método:** `POST`
- **Endpoint:** `/api/auth/login`
- **Resultado esperado:** `200 OK`

Se envían el email y la contraseña registrados. La respuesta proporciona el token JWT necesario para acceder a los endpoints protegidos.

## 3. Consulta del perfil autenticado

- **Método:** `GET`
- **Endpoint:** `/api/usuarios/me`
- **Autorización:** Bearer Token
- **Resultado obtenido:** `200 OK`

Con un JWT válido, el backend identifica al usuario autenticado y devuelve su perfil, incluyendo nombre, apellidos, email, teléfono, avatar y rol.

## 4. Acceso sin autenticación

- **Método:** `GET`
- **Endpoint:** `/api/usuarios/me`
- **Autorización:** No Auth
- **Resultado obtenido:** `403 Forbidden`

La petición sin token es rechazada por Spring Security. No se devuelve información privada del usuario.

## Conclusión

Las pruebas verifican el registro, la consulta del perfil autenticado y el bloqueo de acceso sin autenticación en el entorno local de desarrollo.
