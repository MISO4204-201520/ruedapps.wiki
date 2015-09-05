
***
# **Casos de Uso**

## **Actores**

* Ciclista - segmento de mercado Usuario final
* Prestador de servicios - segmento de mercado Intermediario

***
## **Subsistemas y Casos de uso**

### **1. Información y planeación de rutas** ``<<kernel>>``

_La presentación de información de rutas para ciclistas es el servicio base para conseguir nuevos usuarios_

  + **Buscar ruta más corta dado un punto de origen y uno de destino** ``<<kernel>>``
    + Encontrar la ruta más corta usando todas las vías disponibles, tanto ciclorrutas como calles y avenidas

  + **Buscar ruta más segura dado un punto de origen y uno de destino** ``<<kernel>>``
    + Encontrar la ruta más corta usando solamente ciclorrutas (si es posible) y evitando zonas peligrosas

  + **Visualizar ubicación actual del ciclista** ``<<kernel>>``
    + Ubicar al ciclista en el mapa de la ciudad

  + **Visualizar zonas peligrosas por accidentalidad y robos** ``<<kernel>>``
    + Mostrar en el mapa lugares donde los demás usuarios han reportado eventos de inseguridad o mala infraestructura

  + **Visualizar centros de servicio** ``<<kernel>>``
    + Mostrar en el mapa el lugar donde se encuentran lugares como montallantas, talleres, tiendas de accesorios para bicicletas. Resaltar los centros de servicio de acuerdo a la ubicación del ciclista y su cercanía con la ruta actual

  + **Consultar eventos registrados por otros usuarios** ``<<kernel>>``
    + Mostrar en el mapa lugares donde se presenten situaciones como hueco y desniveles en la vía, accidentalidad, peligro. También mostrar eventos climáticos.

  + **Registrar evento** ``<<opcional>>``
    + Reportar una ubicación con un evento de interés para los ciclistas, como los mencionados en el CU anterior. Sólo disponible para usuarios registrados.

+ **Diagrama**

![](https://docs.google.com/drawings/d/159xhX8VcWkLw_K2pplouBMLbKS7yKjNp6GvYOSIjewg/pub?w=960&h=720)
***
### **2. Directorio de servicios** ``<<kernel>>``

_Este módulo permite la centralización de los servicios de interés para los ciclistas, y la solicitud de los mismos_

  + **Solicitar servicio** ``<<opcional>>``
    + Un ciclista puede solicitar un servicio de un proveedor (eg. despinchado de llanta, emergencia médica).       
    + Requiere que el proveedor se encuentre activo en la plataforma.

  + **Visualizar servicio** ``<<opcional>>``
    + Un ciclista puede visualizar el detalle de un servicio prestado por un proveedor. 
    + Incluye descripción del servicio, proveedor, horario de atención, ubicación, y precio.

  + **Buscar servicio** ``<<opcional>>``
    + Un ciclista puede buscar un servicio dado un criterio de búsqueda. Así, se debe especificar el servicio requerido, y de manera opcional el proveedor de preferencia, y la ubicación.

  + **Listar servicios** ``<<opcional>>``
    + Un ciclista puede listar todos los servicios ofrecidos por la plataforma. Se hace el ordenamiento por servicio, con posibilidad de organizar los elementos por ubicación del proveedor respecto a la ubicación del ciclista.

  + **Registrar** ``<<kernel>>``
    + El proveedor debe registrarse previamente en la plataforma para exponer sus servicios. Debe ingresar nombre del proveedor, categoría de servicio, descripción del servicio, horario de atención, ubicación, y precio.

  + **Iniciar sesión** ``<<kernel>>``
    + El proveedor puede iniciar sesión en la plataforma para prestar sus servicios a la comunidad de ciclistas.

  + **Aceptar solicitud** ``<<kernel>>``
    + Un proveedor puede aceptar la solicitud efectuada por un ciclista. Debe hacer el trámite respectivo en su negocio.

+ **Diagrama**

![](https://docs.google.com/drawings/d/1tdXghTMs31ytIdk7ZGvc0_oB4ZhA6tT9Ato6pqQMWHU/pub?w=960&h=720)
***
### **3. Perfil de usuario** ``<<kernel>>``

  _El perfil de usuario es de vital importancia dentro de la aplicación, para poder realizar un seguimiento de las actividades de cada individuo, que son de interés a los proveedores de servicios_

  + **Registrar** ``<<kernel>>``
    + Sin importar el tipo de usuario - ciclista ó proveedor - debe registrar un perfil en la plataforma. Es la forma como TISobreRuedas podrá obtener información de sus usuarios y de cómo ellos se desempeñan en cuanto a recorridos o promocionandose (proveedores de servicios)

  + **Iniciar sesión** ``<<kernel>>``
    + Es la forma con la cual el usuario puede acceder desde diferentes dispositivos, asociar su perfil y acceder a los servicios exclusivos para usuarios registrados.

  + **Visualizar información de perfil** ``<<kernel>>``
    + Cada usuario tendrá acceso a editar su perfil y a visualizar información de otros perfiles, como nombre y tipo de usuario.

  + **Registrar contacto de emergencia** ``<<optional>>``
    + En está funcionalidad se quiere dar la opción de comunicar algún tipo de anomalía a un contacto escogido por el mismo usuario

  + **Llamar a contacto de emergencia** ``<<optional>>``
    + Al tener algún tipo de percance el usuario podrá realizar una llamada con un boton sin marcar ningún número.

  + **Actualizar experiencia de usuario (basado en aportes a la plataforma, continuidad de uso, creación de eventos, y distancias recorridas)** ``<<optional>>``
    + Con base en los datos que los usuarios aportan a la plataforma se irán recomendando que tipo de cosas los usuarios podrían dar información sobre eventos cerca de la zona sobre la cual transita o descuentos de tiendas que estén cerca.

+ **Diagrama**

![](https://docs.google.com/drawings/d/1xeQK5jPwkgAJ3wjnFDqC8aWAkWdvSRo34TBjeUvhYXs/pub?w=960&h=720)
***
### **4. Servicio de recogida** ``<<optional>>``

_Considerado como un servicio que depende de la movilidad, el servicio de recogida permite a los ciclistas solicitar un vehículo automotor que los desplace a un destino de la ciudad junto con su bicicleta._

  + **Solicitar servicio** ``<<optional>>``
    + Un ciclista puede solicitar un servicio de recogida (para él y su bicicleta).

  + **Calificar servicio**  ``<<optional>>``
    + Un ciclista puede calificar el servicio de recogida prestado por el proveedor después de llegar a su destino.

  + **Iniciar sesión** ``<<kernel>>``
    + El proveedor puede iniciar sesión en la plataforma para prestar sus servicios a la comunidad de ciclistas.

  + **Aceptar servicio** ``<<kernel>>``
     + Un proveedor puede aceptar la solicitud efectuada por un ciclista. Se muestran las solicitudes por cercanía.

  + **Cambiar estado** ``<<kernel>>``
    + Un proveedor puede cambiar su estado de disponible a ocupado, o viceversa.

  + **Registrar** ``<<kernel>>``
    + El proveedor debe registrarse previamente en la plataforma para exponer sus servicios. Registra nombre de la persona, placas del carro, y modelo del carro.

+ **Diagrama**

![](https://docs.google.com/drawings/d/15lHl-Jutm2W27TOPm7YTf2KQ-LJR-j4Puw_ODMpbOvk/pub?w=960&h=720)
***
### **5. Planeación de desplazamientos grupales** ``<<optional>>``

_Este módulo permite la administración de las actividades de desplazamientos grupales entre los usuarios ciclistas de la aplicación._

  + **Crear evento grupal de desplazamiento** ``<<kernel>>``
    + Permite crear un evento asociado a una actividad de desplazamiento grupal, para esto el actor ingresa al sistema selecciona la opción crear evento grupal, ingresa la información de fecha y hora inicio, punto de destino, puntos de origen y usuarios invitados al evento. Una vez ingresados los datos requeridos el actor selecciona “Crear Evento”, el evento es creado en el sistema y se envía una notificación a los usuarios invitados.

  + **Registrar/retirar usuario a evento de desplazamiento en grupo** ``<<kernel>>``
    + Permite al actor registrarse o retirarse de un evento de desplazamiento grupal, para esto el actor ingresa al sistema, selecciona la opción de eventos grupales, el sistema muestra la lista de eventos disponibles para registrarse / retirarse, el actor selecciona el evento, se muestran los detalle del evento seleccionado, si el usuario ya se encuentra registrado aparece la opción de retiro de lo contrario aparece la opción de registro, el actor selecciona la opción disponible.

  + **Aceptar/rechazar asistencia a evento de desplazamiento en grupo** ``<<kernel>>``
    + Permite al actor aceptar o rechazar la invitación a participar en un evento grupal de desplazamiento, para esto el actor ingresa al sistema, selecciona la opción de ver invitaciones pendientes, el sistema muestra una la lista con esta información, el actor selecciona la invitación que desea aceptar o rechazar, se despliegan los detalles de la invitación, el actor selecciona la opción de rechazar o aceptar invitación.

  + **Programar recordatorio de evento de desplazamiento en grupo** ``<<optional>>``
    + Permite al actor crear una alerta recordatoria relacionada a un evento de desplazamiento grupal, estas alertas son de tipo “push” enviadas al dispositivo móvil del actor, para configurar las alertas, el actor ingresa al sistema, selecciona la opción de alerta a eventos de desplazamiento, el sistema muestra la lista de eventos a los cuales el actor está inscrito, el actor selecciona el evento para el cual desea crear la alerta de recordatorio, el sistema solicita el número de horas de antelación y la periodicidad de las alertas, después de ingresar la información requerida, el actor selecciona generar recordatorio.

  + **Enviar recordatorio de evento de desplazamiento en grupo** ``<<optional>>``
    + El sistema de forma automática envía las notificaciones programadas al dispositivo móvil del actor.

+ **Diagrama**

![](https://docs.google.com/drawings/d/1cYDLOCnegCMLnBV0Ao8jYJ4c6seMJXRSLMjhUeo0UIw/pub?w=960&h=720)
***
<table>
   <tbody>
      <tr>
         <td>
            SUBSISTEMAS & CASOS DE USO
         </td>
         <td>
            CICLISTA
         </td>
         <td>
            PRESTADOR DE SERVICIOS
         </td>
         <td>
            SISTEMA
         </td>
      </tr>
      <tr>
         <td colspan="4">
            INFORMACIÓN Y PLANEACIÓN DE RUTAS
         </td>
      </tr>
      <tr>
         <td>
            Buscar ruta más corta dado un punto de origen y uno de destino
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>         
      </tr>
      <tr>
         <td>
            Buscar ruta más segura dado un punto de origen y uno de destino
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Visualizar ubicación actual del ciclista
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Visualizar zonas peligrosas por accidentalidad y robos
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Visualizar centros de servicio
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Consultar eventos registrados por otros usuarios
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Registrar evento
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td colspan="4">
            PLANEACIÓN DE DESPLAZAMIENTOS GRUPALES
         </td>
      </tr>
      <tr>
         <td>
            Crear evento grupal de desplazamiento
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Registrar/retirar usuario a evento de desplazamiento en grupo
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Aceptar/rechazar asistencia a evento de desplazamiento en grupo
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Crear recordatorio de evento de desplazamiento en grupo
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center">√</td>
      </tr>
      <tr>
         <td colspan="4">
            PERFIL DE USUARIOS
         </td>
      </tr>
      <tr>
         <td>
            Registrar
         </td>
         <td align="center">√</td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Visualizar información de perfil
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Iniciar sesión
         </td>
         <td align="center">√</td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Registrar a contacto de emergencia
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Llamar a contacto de emergencia
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Actualizar Experiencia de usuario
         </td>
         <td align="center">√</td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td colspan="4">
           DIRECTORIO DE SERVICIOS
         </td>
      </tr>
      <tr>
         <td>
            Solicitar servicio
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Visualizar servicio
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Buscar servicio
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Listar servicios
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Aceptar solicitud
         </td>
         <td align="center"></td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td colspan="4">
            SERVICIO DE RECOGIDA
         </td>
      </tr>
      <tr>
         <td>
            Solicitar servicio
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Calificar servicio
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Registar
         </td>
         <td align="center"></td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Iniciar sesión   
         </td>
         <td align="center">√</td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Aceptar servicio
         </td>
         <td align="center"></td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Cambiar servicio
         </td>
         <td align="center"></td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
   </tbody>
</table>