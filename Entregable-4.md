***
# **Árbol de variabilidad**

> Pendiente subir árbol actualizado

![](https://docs.google.com/drawings/d/XXX/pub?w=960&h=720)

***
# **Diagramas de Software actualizados (características comunes)**

## **Diagrama de Clases**

![](https://docs.google.com/drawings/d/1pNOzqMZcTAqH7Z8ly5hjXXz2YdtT3PQPjiTMCk3P1o4/pub?w=961&h=680)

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

> Pendiente documentar interfaz Angular directorio de servicios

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

> Pendiente documentar interfaz directorio de servicios

## **Diagrama de Despliegue**

![](https://docs.google.com/drawings/d/1C7AK9PErFI3BbvtUr3IahsQ-k43Yq_1yofdZr-a6rKA/pub?w=769&h=515)

***
# **Estrategia de Despliegue**

## **Cliente**

Layout: Bootstrap

Vistas: AngularJS

## **Servidor**

Controladores: Play Framework

Modelos: Modelo de dominio 

Persistencia: JPA con BD SQLite

***
# **Implementación de variabilidad (pendiente)**

## **Escenario**

Estrategia: XXXX

Justificación: YYY

## **Otro escenario**

Estrategia: XXXX

Justificación: YYY