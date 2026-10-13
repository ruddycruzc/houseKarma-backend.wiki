<html>
<body>
<h2><span>1. Objetivo</span></h2><p><span>Esta página documenta cómo conectar el frontend de HouseKarma, desarrollado con Angular 21, con el backend REST desarrollado con Spring Boot.</span></p><p><span>La integración debe permitir que la aplicación consuma los endpoints disponibles, gestione la autenticación mediante JWT y procese correctamente las respuestas y los errores HTTP.</span></p><p><strong><span>Importante:</span></strong><span> los ejemplos de código de esta página son una propuesta de implementación. Deben adaptarse a la estructura real del frontend y verificarse antes de considerarlos integrados.</span></p><h2><span>2. Arquitectura de comunicación</span></h2><p><span>La comunicación sigue este flujo:</span></p><pre><code><span>Componentes Angular
        |
        v
Servicios Angular
        |
        v
HttpClient
        |
        v
API REST Spring Boot
        |
        v
Servicios y repositorios
        |
        v
Base de datos MySQL</span></code></pre><p><span>Cada capa tiene una responsabilidad diferenciada:</span></p><ul><li><p><strong><span>Componentes:</span></strong><span> muestran la información y gestionan las interacciones del usuario.</span></p></li><li><p><strong><span>Servicios Angular:</span></strong><span> centralizan las llamadas HTTP y la lógica de comunicación con la API.</span></p></li><li><p><strong><span>HttpClient:</span></strong><span> realiza las peticiones HTTP.</span></p></li><li><p><strong><span>Controladores Spring Boot:</span></strong><span> reciben las peticiones y devuelven las respuestas.</span></p></li><li><p><strong><span>Servicios y repositorios del backend:</span></strong><span> procesan la lógica de negocio y acceden a los datos.</span></p></li><li><p><strong><span>MySQL:</span></strong><span> almacena la información persistente.</span></p></li></ul><p><span>Esta separación favorece los principios SOLID y DRY, reduce la duplicación de código y facilita las pruebas.</span></p><h2><span>3. Configuración de la URL base</span></h2><p><span>La URL local documentada del backend es:</span></p><pre><code><span>http://localhost:8080</span></code></pre><p><span>Se recomienda centralizar la URL de la API en la configuración de Angular, en lugar de repetirla en cada servicio.</span></p><p><span>Por ejemplo, si el proyecto utiliza archivos de entorno:</span></p><pre><code><span>export const environment = {
  apiUrl: 'http://localhost:8080/api'
};</span></code></pre><p><span>El archivo y su ubicación deben adaptarse a la configuración real del proyecto.</span></p><p><span>En cada entorno deben configurarse los valores correspondientes, evitando modificar manualmente múltiples servicios al cambiar entre desarrollo y producción.</span></p><h2><span>4. Configuración de HttpClient</span></h2><p><span>Angular necesita tener disponible </span><code><span>HttpClient</span></code><span> para realizar las peticiones HTTP.</span></p><p><span>En una aplicación standalone, puede configurarse mediante </span><code><span>provideHttpClient</span></code><span> en la configuración principal de la aplicación:</span></p><pre><code><span>import { provideHttpClient } from '@angular/common/http';

export const appConfig = {
  providers: <span>[
    provideHttpClient()
  ]</span>
};</span></code></pre><p><span>Este fragmento es ilustrativo. Si el proyecto ya proporciona </span><code><span>HttpClient</span></code><span>, no debe añadirse una segunda configuración innecesaria.</span></p><h2><span>5. Servicios para consumir la API</span></h2><p><span>Las llamadas al backend deben centralizarse en servicios Angular. Los componentes no deberían construir manualmente las peticiones HTTP.</span></p><h3><span>5.1. Servicio de viviendas</span></h3><p><span>El backend dispone de los siguientes endpoints identificados para viviendas:</span></p><ul><li><p><code><span>GET /api/viviendas</span></code></p></li><li><p><code><span>GET /api/viviendas/{id}</span></code></p></li><li><p><code><span>POST /api/viviendas</span></code></p></li></ul><p><span>Un ejemplo de servicio para consultar la lista sería:</span></p><pre><code><span>import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable } from 'rxjs';
import { environment } from '../../environments/environment';

export interface Vivienda {
  id: number;
  direccion: string;
  numero: string;
  complemento: string | null;
  localidad: string;
  codigoPostal: string;
  provincia: string;
  fechaRegistro: string;
}

@Injectable({
  providedIn: 'root'
})
export class ViviendaService {
  private readonly http = inject(HttpClient);
  private readonly apiUrl = `${environment.apiUrl}/viviendas`;

  listarTodas(): Observable&lt;Vivienda[]&gt; {
    return this.http.get&lt;Vivienda[]&gt;(this.apiUrl);
  }

  buscarPorId(id: number): Observable&lt;Vivienda&gt; {
    return this.http.get&lt;Vivienda&gt;(`${this.apiUrl}/${id}`);
  }
}</span></code></pre><p><span>La ruta de importación de </span><code><span>environment</span></code><span> debe ajustarse a la estructura del frontend. La interfaz </span><code><span>Vivienda</span></code><span> representa los campos identificados en </span><code><span>ViviendaResponse</span></code><span>; el tratamiento de valores nulos y fechas debe contrastarse con las respuestas reales.</span></p><h3><span>5.2. Consumo desde un componente</span></h3><p><span>Un componente puede utilizar el servicio para solicitar los datos:</span></p><pre><code><span>import { Component, inject } from '@angular/core';
import { ViviendaService } from './vivienda.service';

@Component({
  selector: 'app-viviendas',
  standalone: true,
  template: `
    &lt;h2&gt;Viviendas&lt;/h2&gt;

    @if (error) {
      &lt;p&gt;No se pudieron cargar las viviendas.&lt;/p&gt;
    } @else if (viviendas.length === 0) {
      &lt;p&gt;No hay viviendas para mostrar.&lt;/p&gt;
    } @else {
      @for (vivienda of viviendas; track vivienda.id) {
        &lt;article&gt;
          &lt;h3&gt;{{ vivienda.direccion }}, {{ vivienda.numero }}&lt;/h3&gt;
          &lt;p&gt;{{ vivienda.localidad }}&lt;/p&gt;
        &lt;/article&gt;
      }
    }
  `
})
export class ViviendasComponent {
  private readonly viviendaService = inject(ViviendaService);

  viviendas = [];
  error = false;

  ngOnInit(): void {
    this.viviendaService.listarTodas().subscribe({
      next: (resultado) =&gt; {
        this.viviendas = resultado;
        this.error = false;
      },
      error: () =&gt; {
        this.error = true;
      }
    });
  }
}</span></code></pre><p><span>Este ejemplo muestra la idea general y requiere los ajustes de tipado y estructura necesarios para compilar dentro del proyecto real. En la implementación definitiva, conviene definir el tipo de </span><code><span>viviendas</span></code><span> explícitamente y contemplar el estado de carga.</span></p><h2><span>6. Integración del login y JWT</span></h2><p><span>El endpoint de autenticación identificado es:</span></p><pre><code><span>POST /api/auth/login</span></code></pre><p><span>El backend recibe un email y una contraseña y devuelve un objeto con las propiedades </span><code><span>token</span></code><span>, </span><code><span>email</span></code><span> y </span><code><span>rol</span></code><span>.</span></p><p><span>La interfaz TypeScript correspondiente puede definirse así:</span></p><pre><code><span>export interface LoginRequest {
  email: string;
  password: string;
}

export interface AuthResponse {
  token: string;
  email: string;
  rol: string;
}</span></code></pre><p><span>El servicio de autenticación debe enviar las credenciales y recibir la respuesta:</span></p><pre><code><span>login(datos: LoginRequest): Observable&lt;AuthResponse&gt; {
  return this.http.post&lt;AuthResponse&gt;(
    `${environment.apiUrl}/auth/login`,
    datos
  );
}</span></code></pre><p><span>Este método debe incorporarse en el servicio de autenticación existente, ajustando las importaciones y dependencias.</span></p><h3><span>Envío del token</span></h3><p><span>Las peticiones que requieran autenticación deben incluir:</span></p><pre><code><span>Authorization: Bearer &lt;TOKEN_JWT&gt;</span></code></pre><p><span>Puede utilizarse un interceptor HTTP de Angular para añadir la cabecera automáticamente a las peticiones protegidas.</span></p><p><span>Antes de implementarlo, debe decidirse cómo se almacenará el token y qué política se aplicará al cerrar sesión. El almacenamiento en </span><code><span>localStorage</span></code><span> no debe asumirse como una decisión ya tomada y presenta riesgos frente a ataques XSS.</span></p><p><span>La caducidad del token también debe gestionarse. Si el backend devuelve </span><code><span>401 Unauthorized</span></code><span>, el frontend debe aplicar el comportamiento definido para una sesión no válida, como solicitar de nuevo el inicio de sesión.</span></p><h2><span>7. CORS y comunicación desde el navegador</span></h2><p><span>Aunque una petición funcione en Postman, el navegador puede bloquearla si la configuración CORS del backend no permite el origen del frontend.</span></p><p><span>Para comprobarlo:</span></p><ol start="1"><li><p><span>Arrancar el backend.</span></p></li><li><p><span>Arrancar Angular.</span></p></li><li><p><span>Abrir la aplicación en el navegador.</span></p></li><li><p><span>Ejecutar una operación que consuma la API.</span></p></li><li><p><span>Revisar las pestañas </span><strong><span>Network</span></strong><span> y </span><strong><span>Console</span></strong><span> de las herramientas de desarrollo.</span></p></li><li><p><span>Comprobar el origen de la petición, la respuesta HTTP y cualquier error CORS.</span></p></li></ol><p><span>El origen debe coincidir con el que realmente utiliza Angular, incluido el protocolo, el dominio y el puerto.</span></p><p><span>La configuración CORS del backend debe verificarse en el código vigente y probarse desde el navegador. No debe considerarse validada únicamente porque Postman pueda acceder a la API.</span></p><h2><span>8. Gestión de errores HTTP</span></h2><p><span>El frontend debe diferenciar los errores según el contexto de la operación.</span></p>
Código HTTP | Interpretación | Tratamiento recomendado
-- | -- | --
400 Bad Request | Datos incorrectos o validación fallida | Mostrar mensajes de validación comprensibles
401 Unauthorized | Falta autenticación válida | Gestionar la sesión y solicitar acceso de nuevo cuando corresponda
403 Forbidden | Acceso denegado | Informar de que la operación no está permitida
404 Not Found | Recurso no encontrado | Mostrar un mensaje apropiado
409 Conflict | Conflicto con el estado existente, por ejemplo una vivienda duplicada si así lo define el backend | Informar del conflicto y permitir corregirlo
500 Internal Server Error | Error interno del servidor | Mostrar un mensaje genérico sin exponer detalles técnicos

<h2><span>11. Buenas prácticas</span></h2><ul><li><p><span>Mantener las llamadas HTTP en servicios Angular.</span></p></li><li><p><span>Evitar duplicar URLs y lógica de comunicación.</span></p></li><li><p><span>Utilizar interfaces TypeScript coherentes con los DTOs del backend.</span></p></li><li><p><span>No almacenar contraseñas ni secretos en el código fuente.</span></p></li><li><p><span>No registrar tokens JWT ni credenciales en la consola.</span></p></li><li><p><span>Separar la lógica de presentación de la comunicación con la API.</span></p></li><li><p><span>Verificar la integración con pruebas automatizadas y manuales.</span></p></li><li><p><span>Mantener la documentación sincronizada con el código real.</span></p></li></ul><p><span>La integración se considerará validada cuando las operaciones se hayan comprobado desde Angular en el navegador, no únicamente mediante pruebas aisladas en Postman.</span></p></body></html><!--EndFragment-->
</body>
</html>