## 1. Descripción general

HouseKarma utiliza **MySQL 8.0** como sistema gestor de base de datos y **Flyway** para controlar la evolución del esquema mediante migraciones SQL versionadas.

El modelo actual se organiza alrededor de tres tablas principales:

- `usuario`: almacena los datos de los usuarios registrados.
- `vivienda`: almacena la información de las viviendas.
- `experiencia_alquiler`: registra la relación de alquiler entre una vivienda, un inquilino y un casero.

## 2. Modelo de datos

### Tabla `usuario`

Almacena los datos personales y de acceso de cada usuario.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | BIGINT | Clave primaria autoincremental. |
| `nombre` | VARCHAR(100) | Nombre del usuario. |
| `apellidos` | VARCHAR(150) | Apellidos del usuario. |
| `email` | VARCHAR(255) | Correo electrónico único. |
| `password` | VARCHAR(255) | Contraseña almacenada mediante el mecanismo de codificación de la aplicación. |
| `telefono` | VARCHAR(20) | Teléfono, opcional. |
| `avatar` | VARCHAR(500) | Referencia al avatar, opcional. |
| `rol` | VARCHAR(20) | Rol asignado al usuario. |
| `fecha_registro` | DATETIME | Fecha de registro. |

El correo electrónico tiene una restricción de unicidad para evitar registros duplicados.

### Tabla `vivienda`

Contiene los datos de localización y registro de cada vivienda.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | BIGINT | Clave primaria autoincremental. |
| `direccion` | VARCHAR(255) | Dirección de la vivienda. |
| `numero` | VARCHAR(20) | Número del inmueble. |
| `complemento` | VARCHAR(50) | Complemento de dirección, opcional. |
| `localidad` | VARCHAR(100) | Localidad. |
| `codigo_postal` | VARCHAR(10) | Código postal. |
| `provincia` | VARCHAR(100) | Provincia. |
| `direccion_normalizada` | VARCHAR(500) | Dirección normalizada y única. |
| `fecha_registro` | DATETIME | Fecha de registro, generada por defecto. |
| `casero_id` | BIGINT | Referencia opcional al casero asociado. |

La migración V3 añade `casero_id` como clave foránea hacia `usuario(id)`. El campo admite valores nulos en el esquema actual.

La tabla también incorpora índices para facilitar las consultas por localidad, código postal y casero.

### Tabla `experiencia_alquiler`

Representa una experiencia de alquiler vinculada a una vivienda, un inquilino y un casero.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | BIGINT | Clave primaria autoincremental. |
| `vivienda_id` | BIGINT | Referencia a la vivienda. |
| `inquilino_id` | BIGINT | Referencia al usuario inquilino. |
| `casero_id` | BIGINT | Referencia al usuario casero. |
| `fecha_inicio` | DATE | Fecha de inicio del alquiler. |
| `fecha_fin` | DATE | Fecha de finalización, opcional. |
| `estado` | VARCHAR(30) | Estado de la experiencia. |
| `confirmacion_inquilino` | BOOLEAN | Indica si el inquilino ha confirmado. |
| `confirmacion_casero` | BOOLEAN | Indica si el casero ha confirmado. |
| `fecha_registro` | DATETIME | Fecha de registro, generada por defecto. |

El estado inicial es `PENDIENTE_CONFIRMACION`.

Los estados admitidos por la migración son:

- `PENDIENTE_CONFIRMACION`
- `CONFIRMADA`
- `FINALIZADA`
- `CANCELADA`

El esquema incluye restricciones para impedir que el inquilino y el casero sean el mismo usuario y para evitar una fecha de finalización anterior a la fecha de inicio.

## 3. Relaciones entre tablas

Las claves foráneas definen las siguientes relaciones:

- **Usuario → Vivienda:** un casero puede estar asociado a varias viviendas. La referencia `casero_id` de `vivienda` es opcional.
- **Vivienda → Experiencia de alquiler:** una vivienda puede aparecer en varias experiencias.
- **Usuario → Experiencia de alquiler:** un usuario puede participar como inquilino o como casero en distintas experiencias.

En `experiencia_alquiler`, las referencias a vivienda, inquilino y casero son obligatorias.

## 4. Diagrama de relaciones

```text
USUARIO
  ├──< VIVIENDA
  │      casero_id → usuario.id
  │
  └──< EXPERIENCIA_ALQUILER
            ├── vivienda_id  → vivienda.id
            ├── inquilino_id → usuario.id
            └── casero_id    → usuario.id
```

Las líneas representan referencias mediante claves foráneas. No representan por sí solas todas las reglas de negocio de la aplicación.

## 5. Migraciones con Flyway

Los scripts se encuentran en:

`src/main/resources/db/migration/`

| Migración | Cambio |
|---|---|
| `V1__create_usuario.sql` | Crea la tabla `usuario`. |
| `V2__create_vivienda_and_experiencia_alquiler.sql` | Crea las tablas `vivienda` y `experiencia_alquiler`, con sus restricciones e índices. |
| `V3__add_casero_to_vivienda.sql` | Añade `casero_id` a `vivienda`, su clave foránea y el índice correspondiente. |

Flyway mantiene el historial de cambios aplicados y permite evolucionar el esquema de forma controlada.

**Importante:** una migración ya aplicada en un entorno compartido no debe modificarse sin evaluar sus consecuencias. Para introducir cambios de esquema, normalmente se crea una nueva migración.

## 6. Comprobaciones con DBeaver

DBeaver permite inspeccionar la base de datos utilizada por el backend.

Las comprobaciones recomendadas son:

1. Conectarse a la instancia MySQL correcta.
2. Verificar que existen las tablas `usuario`, `vivienda` y `experiencia_alquiler`.
3. Revisar las claves primarias y foráneas.
4. Comprobar los índices y restricciones.
5. Consultar el historial de migraciones de Flyway, normalmente en `flyway_schema_history`.
6. Verificar que las operaciones realizadas mediante la API se reflejan en la base de datos.

Estas comprobaciones deben registrarse como realizadas únicamente después de ejecutarlas en el entorno correspondiente.

## 7. Consultas útiles

Para consultar la estructura de las tablas:

```sql
DESCRIBE usuario;
DESCRIBE vivienda;
DESCRIBE experiencia_alquiler;
```

Para comprobar las tablas disponibles en la base de datos seleccionada:

```sql
SHOW TABLES;
```

Para revisar las migraciones registradas por Flyway:

```sql
SELECT *
FROM flyway_schema_history
ORDER BY installed_rank;
```

La última consulta presupone que Flyway utiliza el nombre de tabla predeterminado y que la tabla de historial existe en la base de datos seleccionada.

## 8. Evolución del modelo

El esquema documentado refleja las migraciones disponibles actualmente. Cualquier ampliación debe incorporarse mediante nuevas migraciones y mantenerse alineada con las entidades JPA.

Las futuras funcionalidades, como las valoraciones mutuas, las políticas de consentimiento o el chat, no deben considerarse persistidas en la base de datos hasta que exista una implementación verificable.

## 9. Documentación relacionada

- [Arquitectura del backend](Arquitectura-del-backend)
- [Archivos locales y configuración](Archivos-locales-y-configuracion)
- [Docker](Docker)
- [Seguridad y autenticación](Seguridad-y-autenticacion)
- [API y endpoints](API-y-endpoints)
- [Pruebas e integración](Pruebas-e-integracion)