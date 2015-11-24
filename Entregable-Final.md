***
# **Árbol de variabilidad**

![](https://docs.google.com/drawings/d/1bF41O2MLx7M-Ic1taPZOCo_V8CkBEJ6qN8NvPalPKqc/pub?w=800&h=898)

***
# **Diagramas de Arquitectura (características comunes)**

## **Diagrama de Clases (modelo de dominio)**

![](https://docs.google.com/drawings/d/13sqsv7ogJrRDEWlgaXP4c57HTO3b4uWAiP6_ysrV17E/pub?w=960&h=720)

## **Diagrama de Componentes**

![](https://docs.google.com/drawings/d/1wFz09blWuT4yebC0AvsXf7GK5XpeuvzB7vByqwc33r4/pub?w=952&h=488)

### **Interfaces Presentación**

#### **perfilController**
* ``void registrar(string nombres, string apellidos, date fechaNacimiento, string sexo, string ciudad, string celular, string correoElectronico, string contrasenia)``
* ``void login(string correoElectronico, string contrasenia)``
* ``void editarPerfil(string perfilNombres, string perfilApellidos, date perfilFechaNacimiento, string perfilSexo, string perfilCiudad, string perfilCelular, string perfilCorreoElectronico, string perfilContrasenia)``

#### **recorridoController**
* ``void guardahistorico(int ciclistaId, int recorridoId, double duracion, date fecha)``
* ``void iniciaRecorrido(ubicacion origen, ubicacion destino)``
* ``void onLocationFound(ubicacion ubicacion)``

#### **mensajeController**
* ``void conectar()``
* ``void desconectar()``
* ``void enviarMensaje(string remitente, string destinatario, string texto)``

#### **directorioServiciosController**
* ``void registrarCategoria(String nombre, String descripcion)``
* ``categorias[] retornarCategorias()``
* ``void seleccionarCategoria(long idCategoria)``
* ``serviciosPorCategoria[] retornarServiciosPorCategoria(long idCategoria)``
* ``void registrarServicio(String nombre, String descripcion, String horario, String precio, String telefono, boolean domicilios, long idCategoria)``

### **Interfaces Negocio**

#### **PerfilKernelController**
* ``Result LoginPost(LoginDTO postForm)``
* ``Result LogOut()``
* ``Result CrearUsuario(Ciclista postForm)``
* ``Result CrearProveedor(Proveedor postForm)``
* ``Result ActualizarUsuario(Ciclista postForm)``
* ``Result<Ciclista> ConsultarUsuarioPorId(long id)``

#### **RutaController**
* ``Result SaveUbicacion(long id)``
* ``Result<int> SaveRuta(Ruta postForm)``
* ``Result<int> SaveRutaRecorrido(Ruta postForm)``
* ``Result<int> SaveRecorrido(Recorrido postForm)``
* ``Result<HistoricoRecorrido> SaveHistoricoRecorrido(HistoricoRecorrido postForm)``
* ``Result ConsultarHistoricoPorId(long id)``
* ``Result<List<historicoRecorridos>> ConsultarHistoricoPorUsuario(long id)``

#### **MensajeController**
* ``Result MensajePost(MensajeDTO postForm)``
* ``WebSocket<JsonNode> MensajeSocket(JsonNode node)``

#### **DirectorioServiciosKernelController**
* ``Result<List<Categoria>> retornarCategorias()``
* ``Result<List<Servicio>> retornarServiciosPorCategoria(long idCategoria)``
* ``Result registrarCategoria()``
* ``Result registrarServicio(long idCategoria)``
* ``Result editarServicio()``
* ``Result eliminarServicio()``

## **Diagrama de Despliegue**

![](https://docs.google.com/drawings/d/1C7AK9PErFI3BbvtUr3IahsQ-k43Yq_1yofdZr-a6rKA/pub?w=769&h=515)

***
# **Estrategia de Despliegue**

## **Distribución de componentes**

La arquitectura del sistema Ruedapps se basa en el patrón MVC (Modelo-Vista-Controlador). En la vista de componentes se puede ver que las vistas y parte de los controladores están en un paquete independiente al del modelo, que por su parte también tiene unos controladores asociados. Y en la vista de despliegue se muestra que el primer paquete se desplegará en el cliente (aplicación Web y móvil), mientras que el segundo estará en el servidor de aplicaciones. 

Con esto se busca distribuir la ejecución del sistema entre el cliente y el servidor, de acuerdo a las capacidades de procesamiento y almacenamiento de cada uno. También se quiere controlar la cantidad de información que viaja entre el cliente y el servidor, teniendo en cuenta las limitaciones de ancho de banda que un dispositivo móvil suele tener.

## **Decisiones de tecnología - cliente**

**Layout: Bootstrap**   
Elegido para construir páginas Web que se puedan adaptar a la pantalla del dispositivo que las presenta (PC, celular o tableta), a partir de controles y hojas de estilo estandarizadas.

**Vistas: AngularJS**   
Se usa para organizar la programación a nivel de cliente. Permite definir controladores que responden a los eventos en las páginas Web y se comunican con el servidor de aplicaciones por medio de operaciones estándar HTTP, usando JSON para enviar y recibir los datos asociados a las operaciones.

**Mapas: OpenStreetMaps**   
Se eligió este proveedor porque no tiene limitaciones de cantidades diarias de acceso, a diferencia de la versión gratuita de Google Maps que sí las tiene.

**Autenticación Redes Sociales: oauth.io**   
Esta plataforma que terceriza la authenticación con diferentes Redes sociales, de donde se encuentra Twitter y Facebook. De esta forma lo unico que se cambia son las URLs con las cuales se accede a información de los usuarios.

## **Decisiones de tecnología - servidor**

**Controladores: Play Framework**   
Basado en Java y Scala, esta plataforma se usa para construir aplicaciones Web de manera rápida y eficiente, evitando el código rutinario y repetitivo propio de la plataforma JEE. Se adapta bien al patrón MVC, y en Ruedapps se usa para implementar los controladores de servidor que interactúan con los controladores de cliente de AngularJS.

**Modelos: Modelo de dominio basado en JPA**   
Se construyó un conjunto de clases que representan la información manejada por el sistema, incluyendo métodos que representan operaciones básicas del modelo, como comprobar y cifrar la contraseña. Se usaron anotaciones de JPA (Java Persistence API) para indicar cómo se debía guardar la información del modelo en un repositorio de datos relacional.

**Persistencia: ORM EBean con base de datos SQLite**   
Para almacenar el modelo en el disco, se usó el componente ORM (Object Relational Mapping) provisto por Play Framework, llamado EBean. Es más sencillo de configurar y operar que Hibernate. Y el motor de base de datos usado es SQLLite, que se basa en archivos y por ello es fácil de utilizar, transportar y mantener.

***
# **Implementación de Variabilidad**

## **Condición sobre Variable**

**Característica:** Varias (énfasis en vistas)

Se usará una variable inicializada en el servidor y transmitida al cliente para activar opciones de menú de acuerdo a la configuración del producto. Las características opcionales que se activarán de esta manera son:

* Rutas
* Planear Recorridos
* Recorridos Programados
* Directorio
* Histórico
* Configurador de Bicicletas
* Mensajes
* Mis Amigos
* Mi Perfil
* Reporte métricas
* Reporte Histórico
* Reporte Rutas

**Justificación:** Se empleará una condición sobre variable para identificar las opciones elegidas en la configuración del producto, con el fin de mostrar funcionalidades adicionales o modificaciones de diseño en la interfaz.

## **Anotaciones**

**Característica:** Funcionalidad opcional del producto: 

* Ingreso con red social
* Publicar en redes sociales
* Gestión de amigos
* Desplazamiento grupal
* Histórico
* Directorio de servicios por categorías
* Sitios de interés
* Alquiler de bicicletas
* Notificaciones

**Justificación:** Con las anotaciones se marca cuál es el código que se debe incluir en el compilado del producto cuando la funcionalidad opcional es elegida durante la configuración. Así se evita que el compilado incluya código que corresponde a funcionalidad opcional no elegida.
## **Servicios**

**Característica:** Reportes

**Justificación:** Para responder a la implementación de distintos reportes se propone hacer uso de una única interfaz que define una serie de parámetros comunes al momento de visualizar reportes. A partir de dicha interfaz se tendrán distintas implementaciones que respondan a los reportes disponibles en la configuración de producto. Con lo anterior será posible implementar cada reporte como un servicio independiente en el backend, que a partir de la interfaz común retorna el resultado propio de cada reporte.

## **Patrones: Decorator**

**Característica:** Desplazamiento - Individual & Grupal

**Justificación:** Dado que el desplazamiento grupal supone el uso de las mismas funcionalidades del desplazamiento individual, y en adición la implementación de nuevos requerimientos que respondan a las necesidades de grupos de ciclistas que desean movilizarse en conjunto, se decidió hacer uso del patrón decorator. De esta manera, se tiene una clase que agrupa las funcionalidades de desplazamientos individuales, y una clase adicional que funciona como un wrapper alrededor de esta donde se definen las funcionalidades de desplazamientos grupales.

## **Patrones: Factory**

**Característica:** Publicación en Redes Sociales - Twitter & Facebook

**Justificación:** Dado que se tienen distintas implementaciones para la publicación de contenidos del sistema en redes sociales, se decidió hacer uso del patrón factory para manejar la creación del componente correspondiente. Para este caso particular se seleccionó el uso de simple factory con el cual se delega la creación de las distintas implementaciones de redes sociales a una única clase. Esta clase creará una u otra solución dependiendo de información de entrada de la configuración suministrada.

Este patrón está implementado en el front-end (Javascript).

## **Patrones: Builder**

**Característica:** Configurador de Bicicletas

**Justificación:** La variabilidad expuesta en el configurador de bicicletas (diferentes bicicletas constituidas por distintas partes) se puede administrar al hacer uso del patrón builder. Con dicho patrón es posible modelar las distintas partes de la bicicleta, y construir el objeto de forma gradual teniendo en cuenta su complejidad estructural. Con el patrón builder se favorece la creación paso a paso del objeto, el manejo de su complejidad en el sistema, y el uso de distintas implementaciones para una misma parte.
***

***
# **Productos Derivados**

## **Producto Básico**
Para el producto básico se seleccionaron 14 features del árbol de variabilidad, procurando hacer una selección mínima de las posibilidades brindadas por la línea de productos. 

![](https://docs.google.com/drawings/d/1kZNqiHoZGGrMAjopjPGN5ZBae74pBpcxP4Jqn1R06GY/pub?w=960&h=720)

## **Producto Intermedio**
Para el producto intermedio se seleccionaron 24 features del árbol de variabilidad. Para esta configuración se incluyeron ciertas características opcionales, así como un par de funcionalidades asociadas a relaciones de tipo "or".

![](https://docs.google.com/drawings/d/1Bfyj4ypW8uWW2Oy611m33ovzDFRLVQ_O9TpjCsZiLdc/pub?w=960&h=720)

## **Producto Avanzado**
Para el producto avanzado se seleccionaron 29 features del árbol de variabilidad. Para esta configuración se procuró incluir todas las funcionalidades posibles a excepción del feature "Notificaciones" con el fin de garantizar escenarios a semejantes a situaciones reales.

![](https://docs.google.com/drawings/d/1y_fPO_pgR9Akj0-X9GdJETSjGLej7z_tdNQc7svLvNM/pub?w=960&h=720)

***
# **Vídeos**

## **Derivación Producto**
<a href="https://youtu.be/S_zBfHKPkzo" target="_blank"><img src="http://img.youtube.com/vi/mJAxaCutKXA/0.jpg" alt="Derivación producto" width="480" height="360" border="10" /></a>

## **Funcionamiento Producto**
<a href="https://youtu.be/McbUsU0IViQ" target="_blank"><img src="http://img.youtube.com/vi/mJAxaCutKXA/0.jpg" alt="Derivación producto" width="480" height="360" border="10" /></a>


## **Funcionamiento Producto**
<a href="https://youtu.be/McbUsU0IViQ" target="_blank"><img src="http://img.youtube.com/vi/mJAxaCutKXA/0.jpg" alt="Derivación producto" width="480" height="360" border="10" /></a>


## **Presentación Final**
<a href="https://docs.google.com/presentation/d/1mVlpkmlxwq3lUuEKBZH_VO3PZE7Aq_IoCfzUNSKYAzI/pub?start=true&loop=false&delayms=3000"><img src="href="https://docs.google.com/presentation/d/1mVlpkmlxwq3lUuEKBZH_VO3PZE7Aq_IoCfzUNSKYAzI/pub?start=true&loop=false&delayms=3000" alt="Derivación producto" width="480" height="360" border="10" /></a>