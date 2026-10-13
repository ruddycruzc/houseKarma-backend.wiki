<html>
<body>
<!--StartFragment--><html><h2><span>1. Objetivo</span></h2><p><span>Esta página documenta los endpoints REST identificados en el backend de HouseKarma, desarrollado con Spring Boot. Sirve como referencia para realizar peticiones desde Angular, probar la API con Postman y comprobar los datos persistidos en MySQL mediante DBeaver.</span></p><h2><span>2. Configuración general</span></h2><ul><li><p><strong><span>Base URL local:</span></strong><span> </span><code><span>http://localhost:8080</span></code></p></li><li><p><strong><span>Formato de intercambio:</span></strong><span> JSON</span></p></li><li><p><strong><span>Prefijo de las rutas:</span></strong><span> </span><code><span>/api</span></code></p></li><li><p><strong><span>Validación:</span></strong><span> los endpoints de registro utilizan </span><code><span>@Valid</span></code><span> para validar los datos de entrada.</span></p></li></ul><p><span>La URL base debe ajustarse si la aplicación se ejecuta en otro puerto o entorno.</span></p><h2><span>3. Endpoints disponibles</span></h2>
Método | Endpoint | Descripción
-- | -- | --
POST | /api/auth/login | Iniciar sesión
POST | /api/usuarios | Registrar un usuario
GET | /api/usuarios/buscar?email={email} | Buscar un usuario por email
POST | /api/viviendas | Registrar una vivienda
GET | /api/viviendas | Listar viviendas
GET | /api/viviendas/{id} | Consultar una vivienda por ID

<p><span>Las rutas anteriores corresponden a los controladores identificados. La disponibilidad de una ruta no implica que todas las funcionalidades del flujo de alquiler estén implementadas.</span></p><h2><span>4. Autenticación</span></h2><h3><span>POST </span><code><span>/api/auth/login</span></code></h3><p><span>Permite autenticar a un usuario mediante su email y contraseña. El backend comprueba las credenciales y devuelve un token JWT junto con el email y el rol.</span></p><p><strong><span>Cuerpo de la petición:</span></strong></p><pre><code><span>{
  "email": "ana@example.com",
  "password": "contraseña-de-prueba"
}</span></code></pre><p><strong><span>Respuesta esperada: </span></strong><code><strong><span>200 OK</span></strong></code></p><pre><code><span>{
  "token": "&lt;jwt&gt;",
  "email": "ana@example.com",
  "rol": "INQUILINO"
}</span></code></pre><p><span>El valor del token es ilustrativo. Debe utilizarse el token real devuelto por el backend.</span></p><p><strong><span>Validaciones identificadas:</span></strong></p><ul><li><p><span>El email es obligatorio y debe tener un formato válido.</span></p></li><li><p><span>La contraseña es obligatoria.</span></p></li></ul><p><strong><span>Seguridad:</span></strong><span> las rutas protegidas deben recibir el token en la cabecera </span><code><span>Authorization</span></code><span> con el formato </span><code><span>Bearer &lt;token&gt;</span></code><span>.</span></p><h2><span>5. Usuarios</span></h2><h3><span>POST </span><code><span>/api/usuarios</span></code></h3><p><span>Registra un usuario y devuelve sus datos principales.</span></p><p><strong><span>Cuerpo de la petición:</span></strong></p><pre><code><span>{
  "nombre": "Ana",
  "apellidos": "García López",
  "email": "ana@example.com",
  "confirmarEmail": "ana@example.com",
  "password": "contraseña-de-prueba",
  "confirmarPassword": "contraseña-de-prueba",
  "telefono": "600123456",
  "rol": "INQUILINO"
}</span></code></pre><p><strong><span>Respuesta esperada: </span></strong><code><strong><span>201 Created</span></strong></code></p><pre><code><span>{
  "id": 1,
  "nombre": "Ana",
  "apellidos": "García López",
  "email": "ana@example.com",
  "telefono": "600123456",
  "avatar": null,
  "rol": "INQUILINO"
}</span></code></pre><p><strong><span>Validaciones identificadas:</span></strong></p><ul><li><p><span>Nombre y apellidos obligatorios.</span></p></li><li><p><span>Email obligatorio y con formato válido.</span></p></li><li><p><span>Confirmación del email y de la contraseña.</span></p></li><li><p><span>Contraseña de entre 8 y 72 caracteres.</span></p></li><li><p><span>Teléfono opcional, con un máximo de 20 caracteres.</span></p></li><li><p><span>Rol obligatorio: </span><code><span>INQUILINO</span></code><span> o </span><code><span>CASERO</span></code><span>.</span></p></li><li><p><span>Las confirmaciones deben coincidir.</span></p></li></ul><p><span>El ejemplo es ilustrativo. No deben utilizarse credenciales reales en la documentación ni en repositorios públicos.</span></p><h3><span>GET </span><code><span>/api/usuarios/buscar?email={email}</span></code></h3><p><span>Busca un usuario por su dirección de correo electrónico.</span></p><p><strong><span>Ejemplo de petición:</span></strong></p><pre><code><span>GET /api/usuarios/buscar?email=ana@example.com</span></code></pre><p><strong><span>Respuesta esperada: </span></strong><code><strong><span>200 OK</span></strong></code></p><pre><code><span>{
  "nombre": "Ana",
  "apellidos": "García López",
  "avatar": null,
  "rol": "INQUILINO",
  "email": "ana@example.com"
}</span></code></pre><p><span>La respuesta corresponde al DTO </span><code><span>UsuarioPerfilResponse</span></code><span>. No incluye el identificador ni el teléfono.</span></p><h2><span>6. Viviendas</span></h2><h3><span>POST </span><code><span>/api/viviendas</span></code></h3><p><span>Registra una vivienda con sus datos de dirección.</span></p><p><strong><span>Cuerpo de la petición:</span></strong></p><pre><code><span>{
  "direccion": "Calle Corrida",
  "numero": "10",
  "complemento": "2B",
  "localidad": "Gijón",
  "codigoPostal": "33206",
  "provincia": "Asturias"
}</span></code></pre><p><strong><span>Respuesta esperada: </span></strong><code><strong><span>201 Created</span></strong></code></p><pre><code><span>{
  "id": 1,
  "direccion": "Calle Corrida",
  "numero": "10",
  "complemento": "2B",
  "localidad": "Gijón",
  "codigoPostal": "33206",
  "provincia": "Asturias",
  "fechaRegistro": "2026-10-12T18:30:00"
}</span></code></pre><p><strong><span>Validaciones identificadas:</span></strong></p><ul><li><p><span>Dirección, número, localidad, código postal y provincia obligatorios.</span></p></li><li><p><span>Código postal de cinco dígitos.</span></p></li><li><p><span>El complemento es opcional.</span></p></li><li><p><span>Se aplican límites de longitud a los campos de texto.</span></p></li></ul><p><span>La respuesta muestra la estructura del DTO </span><code><span>ViviendaResponse</span></code><span>. La fecha es un ejemplo y no representa necesariamente el valor de una ejecución real.</span></p><h3><span>GET </span><code><span>/api/viviendas</span></code></h3><p><span>Devuelve la lista de viviendas registradas.</span></p><p><strong><span>Respuesta esperada: </span></strong><code><strong><span>200 OK</span></strong></code></p><pre><code><span>[
  {
    "id": 1,
    "direccion": "Calle Corrida",
    "numero": "10",
    "complemento": "2B",
    "localidad": "Gijón",
    "codigoPostal": "33206",
    "provincia": "Asturias",
    "fechaRegistro": "2026-10-12T18:30:00"
  }
]</span></code></pre><p><span>El ejemplo representa una lista con un único elemento. Si no existen viviendas, la lista puede estar vacía.</span></p><h3><span>GET </span><code><span>/api/viviendas/{id}</span></code></h3><p><span>Busca una vivienda mediante su identificador.</span></p><p><strong><span>Ejemplo de petición:</span></strong></p><pre><code><span>GET /api/viviendas/1</span></code></pre><p><strong><span>Respuesta esperada si existe la vivienda: </span></strong><code><strong><span>200 OK</span></strong></code></p><p><span>El cuerpo contiene un objeto con la estructura de </span><code><span>ViviendaResponse</span></code><span>.</span></p><p><span>Si el identificador no corresponde a una vivienda existente, la consulta puede devolver un error. En una prueba anterior se obtuvo </span><code><span>404 Not Found</span></code><span> para el ID utilizado, pero no se confirmó que ese registro existiera.</span></p><h2><span>7. Autorización y cabeceras</span></h2><p><span>Para las peticiones que requieren autenticación, se debe enviar:</span></p><pre><code><span>Authorization: Bearer &lt;jwt&gt;
Content-Type: application/json</span></code></pre><p><span>Según la configuración de seguridad identificada, el registro de usuarios (</span><code><span>POST /api/usuarios</span></code><span>) y el login (</span><code><span>POST /api/auth/login</span></code><span>) son públicos. El resto de las rutas requiere autenticación.</span></p><p><span>La autenticación y la autorización por rol son conceptos diferentes: que el backend identifique el rol de un usuario no significa, por sí solo, que cada endpoint tenga restricciones específicas para </span><code><span>INQUILINO</span></code><span>, </span><code><span>CASERO</span></code><span> o </span><code><span>ADMIN</span></code><span>.</span></p><h2><span>8. Pruebas con Postman</span></h2><p><span>Para comprobar los endpoints:</span></p><ol start="1"><li><p><span>Iniciar MySQL mediante Docker Compose.</span></p></li><li><p><span>Arrancar el backend Spring Boot.</span></p></li><li><p><span>Crear una petición en Postman con el método y la URL correspondientes.</span></p></li><li><p><span>Seleccionar </span><code><span>Body → raw → JSON</span></code><span> cuando el endpoint reciba un cuerpo.</span></p></li><li><p><span>Añadir el token JWT en </span><code><span>Authorization → Bearer Token</span></code><span> cuando sea necesario.</span></p></li><li><p><span>Enviar la petición y revisar el código HTTP y el cuerpo de respuesta.</span></p></li><li><p><span>Consultar en DBeaver si los datos se han persistido correctamente.</span></p></li></ol><p><span>En las pruebas realizadas anteriormente se obtuvo </span><code><span>200 OK</span></code><span> para el login y para </span><code><span>GET /api/viviendas</span></code><span>. Estos resultados corresponden a esas ejecuciones concretas, no a una certificación de todos los casos posibles.</span></p><h2><span>9. Funcionalidades pendientes de documentar</span></h2><p><span>En el estado del backend revisado no se ha identificado un controlador REST de </span><code><span>ExperienciaAlquiler</span></code><span> que permita documentar sus endpoints.</span></p><p><span>Por tanto, todavía no se deben presentar como disponibles rutas para:</span></p><ul><li><p><span>Registrar una experiencia de alquiler.</span></p></li><li><p><span>Confirmar una experiencia por las partes.</span></p></li><li><p><span>Finalizar o cancelar una experiencia mediante la API.</span></p></li><li><p><span>Enviar valoraciones o calcular reputaciones.</span></p></li></ul><p><span>La existencia de la entidad o del repositorio no demuestra que estas operaciones estén accesibles mediante endpoints REST.</span></p><h2><span>10. Mantenimiento de esta documentación</span></h2><p><span>Cada vez que se añada o modifique un endpoint, actualizar esta página comprobando:</span></p><ul><li><p><span>Método HTTP y ruta.</span></p></li><li><p><span>DTO de entrada y validaciones.</span></p></li><li><p><span>DTO de respuesta.</span></p></li><li><p><span>Códigos HTTP reales.</span></p></li><li><p><span>Requisitos de autenticación y autorización.</span></p></li><li><p><span>Pruebas realizadas en Postman.</span></p></li><li><p><span>Persistencia de los datos comprobada en MySQL.</span></p></li></ul><p><span>La documentación debe reflejar el código vigente del repositorio, no únicamente las funcionalidades previstas para el MVP.</span></p></body></html><!--EndFragment-->
</body>
</html>