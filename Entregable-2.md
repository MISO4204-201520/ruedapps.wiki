
***
# **Casos de Uso**

## **Actores**

* Ciclista - segmento de mercado Usuario final
* Prestador de servicios - segmento de mercado Intermediario
 
## **Subsitemas y Casos de uso**

### **1. Información y planeación de rutas**

_La presentación de información de rutas para ciclistas es el servicio base para conseguir nuevos usuarios_

  + **Buscar ruta más corta dado un punto de origen y uno de destino**
    + Encontrar la ruta más corta usando todas las vías disponibles, tanto ciclorrutas como calles y avenidas

  + **Buscar ruta más segura dado un punto de origen y uno de destino**
    + Encontrar la ruta más corta usando solamente ciclorrutas (si es posible) y evitando zonas peligrosas

  + **Visualizar ubicación actual del ciclista**
    + Ubicar al ciclista en el mapa de la ciudad

  + **Visualizar zonas peligrosas por accidentalidad y robos**
    + Mostrar en el mapa lugares donde los demás usuarios han reportado eventos de inseguridad o mala infraestructura

  + **Visualizar centros de servicio**
    + Mostrar en el mapa el lugar donde se encuentran lugares como montallantas, talleres, tiendas de accesorios para bicicletas. Resaltar los centros de servicio de acuerdo a la ubicación del ciclista y su cercanía con la ruta actual

  + **Consultar eventos registrados por otros usuarios**
    + Mostrar en el mapa lugares donde se presenten situaciones como hueco y desniveles en la vía, accidentalidad, peligro. También mostrar eventos climáticos.

  + **Registrar evento**
    + Reportar una ubicación con un evento de interés para los ciclistas, como los mencionados en el CU anterior. Sólo disponible para usuarios registrados.

+ **Diagrama**

![](https://lh3.googleusercontent.com/tJYgKAI50dZmOpwXPcvZSHA2vwi_TvDWgAtGyMbwnXigrNCHSxZ1svWoY3ULiTW3WqSLW7g2H7jWyf4=w1256-h608-rw)

***
### **2. Directorio de servicios**

_Este módulo permite la centralización de los servicios de interés para los ciclistas, y la solicitud de los mismos_

  + **Solicitar servicio**
    + Un ciclista puede solicitar un servicio de un proveedor (eg. despinchado de llanta, emergencia médica).       
    + Requiere que el proveedor se encuentre activo en la plataforma.

  + **Visualizar servicio** 
    + Un ciclista puede visualizar el detalle de un servicio prestado por un proveedor. 
    + Incluye descripción del servicio, proveedor, horario de atención, ubicación, y precio.

  + **Buscar servicio**
    + Un ciclista puede buscar un servicio dado un criterio de búsqueda. Así, se debe especificar el servicio requerido, y de manera opcional el proveedor de preferencia, y la ubicación.

  + **Listar servicios**
    + Un ciclista puede listar todos los servicios ofrecidos por la plataforma. Se hace el ordenamiento por servicio, con posibilidad de organizar los elementos por ubicación del proveedor respecto a la ubicación del ciclista.

  + **Registrarse**
    + El proveedor debe registrarse previamente en la plataforma para exponer sus servicios. Debe ingresar nombre del proveedor, categoría de servicio, descripción del servicio, horario de atención, ubicación, y precio.

  + **Iniciar sesión**
    + El proveedor puede iniciar sesión en la plataforma para prestar sus servicios a la comunidad de ciclistas.

  + **Aceptar solicitud**
    + Un proveedor puede aceptar la solicitud efectuada por un ciclista. Debe hacer el trámite respectivo en su negocio.

+ **Diagrama**

![](https://lh6.googleusercontent.com/3elJLI_jv6tVjVBKCq8jcm-PVAVtZz6RMyUNg-XCEC1-PUlmD3OzFeVpK955IwzQv-m-9IDWz6EmfgQ=w1256-h608-rw)

***
### **3. Perfil de usuario**

  _El perfil de usuario es de vital importancia dentro de la aplicación, para poder realizar un seguimiento de las actividades de cada individuo, que son de interés a los proveedores de servicios_

  + **Registrar usuario individual(obligatorio)**
    + Sin importar el tipo de usuario - ciclista ó proveedor - debe registrar un perfil en la plataforma. Es la forma como TISobreRuedas podrá obtener información de sus usuarios y de cómo ellos se desempeñan en cuanto a recorridos o promocionandose (proveedores de servicios)

  + **Iniciar sesión(obligatorio)**
    + Es la forma con la cual el usuario puede acceder desde diferentes dispositivos, asociar su perfil y acceder a los servicios exclusivos para usuarios registrados.

  + **Registrar contacto de emergencia(Opcional)**
    + En está funcionalidad se quiere dar la opción de comunicar algún tipo de anomalía a un contacto escogido por el mismo usuario

  + **Llamar a contacto de emergencia(Opcional)**
    + Al tener algún tipo de percance el usuario podrá realizar una llamada con un boton sin marcar ningún número.

  + **Actualizar experiencia de usuario(Opcional) (basado en aportes a la plataforma, continuidad de uso, creación de eventos, y distancias recorridas)**
    + Con base en los datos que los usuarios aportan a la plataforma se irán recomendando que tipo de cosas los usuarios podrían dar información sobre eventos cerca de la zona sobre la cual transita o descuentos de tiendas que estén cerca.

  + **Visualizar información de perfil (obligatorio)**
    + Cada usuario tendrá acceso a editar su perfil y a visualizar información de otros perfiles, como nombre y tipo de usuario.

+ **Diagrama**

![](https://lh5.googleusercontent.com/L4cybZMwyuTdymo0tOvx1zev9sMI9R4rPJPXh7-Ayb3b_yDlv3jCnt5i9aFhb_dYXbg9wMO-b-mAX9g=w1256-h608-rw)

***
### **4. Servicio de recogida**

_Considerado como un servicio que depende de la movilidad, el servicio de recogida permite a los ciclistas solicitar un vehículo automotor que los desplace a un destino de la ciudad junto con su bicicleta._

  + **Solicitar servicio**
    + Un ciclista puede solicitar un servicio de recogida (para él y su bicicleta).

  + **Calificar servicio** 
    + Un ciclista puede calificar el servicio de recogida prestado por el proveedor después de llegar a su destino.

  + **Registrarse**
    + El proveedor debe registrarse previamente en la plataforma para exponer sus servicios. Registra nombre de la persona, placas del carro, y modelo del carro.

  + **Iniciar sesión** 
    + El proveedor puede iniciar sesión en la plataforma para prestar sus servicios a la comunidad de ciclistas.

  + **Aceptar servicio**
     + Un proveedor puede aceptar la solicitud efectuada por un ciclista. Se muestran las solicitudes por cercanía.

  + **Cambiar estado**
    + Un proveedor puede cambiar su estado de disponible a ocupado, o viceversa.

+ **Diagrama**

![](https://lh4.googleusercontent.com/Wmx_2Aw2ZFgRl9KCFONvoFFBopV-bgdL6Zb569x1ImctoMovtXZACtd5oaqKJuicfoxmWPgNT6bl378=w1256-h608-rw)

***
### **5. Planeación de desplazamientos grupales**

_Este módulo permite la administración de las actividades de desplazamientos grupales entre los usuarios ciclistas de la aplicación._

  + **Crear evento grupal de desplazamiento (obligatorio)**
    + Permite crear un evento asociado a una actividad de desplazamiento grupal, para esto el actor ingresa al sistema selecciona la opción crear evento grupal, ingresa la información de fecha y hora inicio, punto de destino, puntos de origen y usuarios invitados al evento. Una vez ingresados los datos requeridos el actor selecciona “Crear Evento”, el evento es creado en el sistema y se envía una notificación a los usuarios invitados.

  + **Registrar / retirar  usuario a evento de desplazamiento en grupo (obligatorio)**
    + Permite al actor registrarse o retirarse de un evento de desplazamiento grupal, para esto el actor ingresa al sistema, selecciona la opción de eventos grupales, el sistema muestra la lista de eventos disponibles para registrarse / retirarse, el actor selecciona el evento, se muestran los detalle del evento seleccionado, si el usuario ya se encuentra registrado aparece la opción de retiro de lo contrario aparece la opción de registro, el actor selecciona la opción disponible.

  + **Aceptar/rechazar asistencia a evento de desplazamiento en grupo (obligatorio)**
    + Permite al actor aceptar o rechazar la invitación a participar en un evento grupal de desplazamiento, para esto el actor ingresa al sistema, selecciona la opción de ver invitaciones pendientes, el sistema muestra una la lista con esta información, el actor selecciona la invitación que desea aceptar o rechazar, se despliegan los detalles de la invitación, el actor selecciona la opción de rechazar o aceptar invitación.

  + **Crear recordatorio de evento de desplazamiento en grupo (opcional)**
    + Permite al actor crear una alerta recordatoria relacionada a un evento de desplazamiento grupal, estas alertas son de tipo “push” enviadas al dispositivo movil del actor, para configurar las alertas, el actor ingresa al sistema, selecciona la opciòn de alerta a eventos de desplazamiento, el sistema muestra la lista de eventos a los cuales el actor está inscrito, el actor selecciona el evento para el cual desea crear la alerta de recordatorio, el sistema solicita el número de horas de antelación y la periodicidad de las alertas, después de ingresar la información requerida, el actor selecciona generar recordatorio. El sistema de forma automática envìa las notificaciones programadas al dispositivo movil del actor.

+ **Diagrama**

![](https://lh4.googleusercontent.com/UJLVfD8Os2SlyvZ5Fw7Qy7llpLmSUC84RCoZUZMmRfY-4nmtz5pq6XTVo3hqD3ZXLawrz0feAgobGs4=w1256-h608-rw)

***
<table>
   <tbody>
      <tr>
         <td>
            Subsistemas y casos de uso
         </td>
         <td>
            Ciclista
         </td>
         <td>
            Prestador de servicios
         </td>
      </tr>
      <tr>
         <td colspan="3">
            Información y Planeación de Rutas
         </td>
      </tr>
      <tr>
         <td>
            Buscar ruta más corta
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Buscar ruta más segura
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Ver ubicación actual
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Ver zonas peligrosas
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Ver centros de servicio
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Consultar eventos reportados
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Registrar evento
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td colspan="3">
            Planeación de Desplazamientos Grupales
         </td>
      </tr>
      <tr>
         <td>
            Crear evento grupal de desplazamiento
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Registrar / retirar  usuario a evento de desplazamiento
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Aceptar/rechazar asistencia a evento de desplazamiento en grupo
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Crear recordatorio de evento de desplazamiento en grupo
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td colspan="3">
            Perfil de Usuario
         </td>
      </tr>
      <tr>
         <td>
            Registrar usuario individualmente
         </td>
         <td align="center">√</td>
         <td align="center">√</td>
      </tr>
      <tr>
         <td>
            Visualizar información de perfil
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Iniciar sesión
         </td>
         <td align="center">√</td>
         <td align="center">√</td>
      </tr>
      <tr>
         <td>
            Registrar a contacto de emergencia
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Llamar a contacto de emergencia
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Actualizar Experiencia de usuario
         </td>
         <td align="center">√</td>
         <td align="center">√</td>
      </tr>
      <tr>
         <td colspan="3">
            Directorio de Servicios
         </td>
      </tr>
      <tr>
         <td>
            Solicitar servicio
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Visualizar servicio
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Buscar servicio
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Listar servicios
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Aceptar solicitud
         </td>
         <td align="center"></td>
         <td align="center">√</td>
      </tr>
      <tr>
         <td colspan="3">
            Servicio de Recogida
         </td>
      </tr>
      <tr>
         <td>
            Solicitar servicio
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Calificar servicio
         </td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Aceptar servicio
         </td>
         <td align="center"></td>
         <td align="center">√</td>
      </tr>
      <tr>
         <td>
            Cambiar servicio
         </td>
         <td align="center"></td>
         <td align="center">√</td>
      </tr>
   </tbody>
</table>