
***
# **Diagrama de Variabilidad**

![](https://docs.google.com/drawings/d/1MG3u6aNPonNHuO6zcKwxeE4fCFBGwhMyj41gyl3Kv4M/pub?w=960&h=720)


***
# **Análisis de Variabilidad**

![](https://docs.google.com/drawings/d/1VpJGmc1Zw9tU3Vs-MIVxeQYWSglAfWKFqxUkmEeqhGM/pub?w=960&h=720) 

***
# **Casos de Uso**

## **Actores**

* Ciclista - segmento de mercado Usuario final
* Prestador de servicios - segmento de mercado Intermediario

## **Subsistemas y Casos de uso**

### **1. Directorio de Servicios ``<<kernel>>``**
_Este módulo permite la centralización de los servicios de interés para los ciclistas, y la solicitud de los mismos._

![](https://docs.google.com/drawings/d/1n_PGUQ4QktD4oh8gyR-VMy12eT-lE8llokhrgWzCr64/pub?w=960&h=720)

 + **Registrar categorías de servicios ``<<kernel>>``**: con este módulo se diferenciará que categorías de los diferentes productos en la plataforma y\o tienda.

 + **Visualizar servicios disponibles ``<<kernel>>``**: un ciclista puede visualizar el detalle de un servicio prestado por un proveedor. Incluye descripción del servicio, proveedor, horario de atención, ubicación, y precio.

 + **Registrar ``<<optional>>``**: (incluir información de tarifas, horarios)  El proveedor de servicios es el encargado de registrar su negocio y asociarlo con su perfil de usuario.

 + **Visualizar información del proveedor ``<<kernel>>``**: dará una lista de que proveedores y los nombres de cada uno, pero sin detalles. 

 + **Solicitar servicio de un proveedor (eg. emergencia médica, despinchado de llanta) ``<<optional>>``**: el ciclista toma la decisión de contactar al proveedor pidiendo el servicio; se requiere que el proveedor esté activo.

 + **Calificar servicio ``<<optional>>``**: un ciclista puede calificar el servicio prestado por un proveedor.


### **2. Perfil ``<<kernel>>``**
_La parte social consta del registro e inclusión de usuario sin importar que sean ciclistas o proveedores de servicios. Al acceder individualmente a sus perfiles los usuarios tienen acceso a funcionalidades._

![](https://docs.google.com/drawings/d/1K9QUudMBF1WBaI1k02ihFoIIIilqjlKZ-VJwy4pbjSw/pub?w=960&h=720)

 + **Registrar ``<<kernel>>``**: sin importar el tipo de usuario (ciclista o proveedor) debe registrar un perfil en la plataforma que incluye como mínimo un correo electrónico y una contraseña.

 + **Iniciar sesión ``<<kernel>>``**: es la forma con la cual el usuario puede acceder desde diferentes dispositivos, asociar su perfil y acceder a los servicios exclusivos para usuarios registrados.

 + **Ingresar información del perfil de usuario ``<<optional>>``**: permite ingresar información adicional del usuario como género, fecha de nacimiento, nombres, entre otros.

 + **Editar información del perfil de usuario ``<<optional>>``**: permite editar la información del usuario que haya sido ingresada previamente. 

 + **Actualizar experiencia de usuario ``<<optional>>``**: se define una experiencia de usuario basado en un valor que se calcula por aportes del usuario a la plataforma, continuidad de uso, creación de eventos, y distancias recorridas.

 + **Visualizar información de perfil ``<<kernel>>``**: cada usuario podrá visualizar información de su propio perfil.


### **3. Planeación de Rutas ``<<kernel>>``**
_El usuario es capaz de ir de A a B utilizando una ruta recomendada por la aplicación._

![](https://docs.google.com/drawings/d/1epBK57Orkz-htWxpGh5TZ4pZegIUH3mU3mNMshEcJ9E/pub?w=960&h=720)

 + **Calcular ruta más corta dado un punto de origen y uno de destino ``<<kernel>>``**: calcula la ruta más corta usando todas las vías disponibles, tanto ciclorrutas como calles y avenidas.

 + **Visualizar ubicación actual del ciclista ``<<kernel>>``**: ubica al ciclista en el mapa de la ciudad dada su posición actual.

 + **Visualizar zonas peligrosas por accidentalidad o robos ``<<kernel>>``**: muestra en el mapa lugares donde los demás usuarios han reportado eventos de inseguridad o mala infraestructura.

 + **Visualizar centros de servicio ``<<kernel>>``**: muestra en el mapa lugares donde se encuentran servicio de montallantas, talleres, tiendas de accesorios para bicicletas, entre otros. Resalta los centros de servicio de acuerdo a la ubicación del ciclista y su cercanía con la ruta actual.

 + **Crear evento de accidente o robo ``<<optional>>``**: permite crear un evento de accidente o robo para demarcar las zonas inseguras de la ciudad.


### **4. Comunicación ``<<optional>>``**
Módulo encargado de establecer una comunicación por chat entre uno o varios usuarios.

![](https://docs.google.com/drawings/d/154tGbTfRSTEa0F3Ib_D98x33fD6Ia8QIRatDpAVdaiw/pub?w=960&h=720)

 + **Enviar mensaje a un usuario ``<<kernel>>``**: permite el envío de mensajes por chat a un usuario registrado en el sistema y en los contactos del remitente.

 + **Recibir mensaje de un usuario ``<<kernel>>``**: permite la recepción de mensajes por chat de un usuario registrado en el sistema y en los contactos del remitente.

 + **Enviar mensaje a un grupo ``<<optional>>``**: permite el envío de mensajes por chat a un grupo de usuarios registrados en el sistema y parte de uno de los grupos de desplazamiento.

 + **Recibir mensaje de un grupo ``<<optional>>``**: permite la recepción de mensajes por chat a un grupo de usuarios registrados en el sistema y parte de uno de los grupos de desplazamiento.


### **5. Historial de Viajes ``<<optional>>``**
_Se encarga de de toda la administración individual de los registros en varios aspectos._

![](https://docs.google.com/drawings/d/1hyf7A39RxfOngTMiTkT21I9DXKEPKPztUjyRYyBzF04/pub?w=960&h=720)

 + **Almacenar información de viaje ``<<kernel>>``**: almacena viaje en el historial con información punto de origen, punto de destino, distancia, tiempo, paradas, calorías, clima

 + **Visualizar listado de viajes del historial ``<<kernel>>``**: lista todos los viajes almacenados en el historial de viajes.

 + **Visualizar detalle de un viaje del historial ``<<kernel>>``**: permite visualizar toda la información asociada a un viaje almacenado en el historial de viajes.

 + **Eliminar uno o varios viajes del listado ``<<kernel>>``**: elimina uno o varios viajes del historial de viajes del usuario.

 + **Generar reporte ``<<optional>>``**: genera un reporte semanal o mensual con información de distancia total, distancia promedio por día, tiempo total, tiempo promedio por día, paradas totales, paradas promedio por día, calorías totales, calorías promedio por día, puntos de origen y puntos de destino.


### **6. Desplazamiento Grupal ``<<optional>>``**
_Área encargada de administrar eventos relacionados con varios usuarios, desde su creación hasta la modificación._

![](https://docs.google.com/drawings/d/1Pr1nZt96UNzs8X4Or49Aws4jJrfo7OX9qARDXkYQrZo/pub?w=960&h=720)

 + **Crear evento de desplazamiento en grupo ``<<kernel>>``**: crea evento de desplazamiento en grupo con información de frecuencia, hora de salida, y puntos de origen y destino.

 + **Editar evento de desplazamiento en grupo ``<<kernel>>``**: permite editar la información de un evento de desplazamiento en grupo.

 + **Eliminar evento de desplazamiento en grupo ``<<kernel>>``**: permite eliminar un evento de desplazamiento en grupo.

 + **Agregar usuario existente a evento ``<<kernel>>``**: agrega un nuevo usuario registrado en el sistema y contacto del creador del evento.

 + **Eliminar usuario de evento ``<<kernel>>``**: permite eliminar un usuario registrado previamente en el evento.

 + **Aceptar asistencia al evento ``<<kernel>>``**: permite que un usuario invitado a un evento acepte la invitación al mismo para confirmar su asistencia.

 + **Rechazar asistencia al evento ``<<optional>>``**: permite que un usuario invitado a un evento rechace la invitación al mismo para confirmar su asistencia.

 + **Generar recordatorio de evento de desplazamiento en grupo ``<<optional>>``**: crea un recordatorio de asistencia a un evento de desplazamiento grupal


### **7. Alquiler de Bicicletas ``<<optional>>``**
_Área encargada de administrar eventos relacionados con varios usuarios, desde su creación hasta la modificación._

![](https://docs.google.com/drawings/d/1fRYYzljejEe_xmfb5rac7vORiVCQC0j9CYNg4oBcqWs/pub?w=960&h=720)

 + **Registrar ``<<kernel>>``**: (incluir información de tarifas, horarios, puntos de alquiler y entrega). El proveedor de servicios es el encargado de registrar su negocio y asociarlo con su perfil de usuario.

 + **Visualizar ubicación de proveedores ``<<kernel>>``**: Un ciclista puede visualizar el detalle de un servicio prestado por un proveedor. Incluye descripción del servicio, proveedor, horario de atención, ubicación, y precio.


 + **Visualizar información del proveedor ``<<kernel>>``**: Dará una lista de que proveedores y los nombres de cada uno, pero sin detalles.

 + **Registrar alquiler de bicicleta ``<<kernel>>``**: El proveedor alquilará únicamente a aquellos usuarios que estén registrados en la plataforma.


 + **Registrar entrega de bicicleta ``<<kernel>>``**: permite eliminar un usuario registrado previamente en el evento.

 + **Visualizar información de la bicicleta ``<<kernel>>``**: El ciclista verá las opciones de la bicicletas que hay en el local.


### **8. Integración con Redes Sociales ``<<optional>>``**
_Este componente permite integrar las aplicaciones con información de usuario de redes sociales._

![](https://docs.google.com/drawings/d/18a5s-ykSTI26qr1PicywffzSEVBSdVMxuizDANGl1iQ/pub?w=960&h=720)

 + **Sincronizar información de perfil con cuenta de red social ``<<kernel>>``**:  Al sincronizar las cuentas el usuario proveerá información como correo electronico, nombre

 + **Publicar eventos por la red social ``<<optional>>``**: Tendrá la opción de que al registrar eventos también pueda compartirlos en redes sociales.


### **9. Configurador de bicicletas ``<<optional>>``**
_Un usuario será capaz de configurar una bicicleta según su gusto. Adicionalmente, es el medio por el cual un prestador de servicio puede monetizar._

![](https://docs.google.com/drawings/d/1lNFBseX2Mkf3o4lfZKkL8WtePsQR_1Y0w-DfKzwPkdQ/pub?w=960&h=720)

 + **Definir categorías de componentes de bicicleta ``<<kernel>>``**: Como ejemplo; partes de bicicleta, adiciones, como faros y insumos personales como casco.

 + **Seleccionar producto ``<<kernel>>``**: El ciclista tendrá la opción de seleccionar piezas por separado o un producto total.


 + **Registrar producto ``<<kernel>>``**:   El proveedor será quien debe registrar todos los productos (bicicletas completas); se debe asociar a una categoría


 + **Pagar producto online ``<<optional>>``**:  El ciclista tendrá la opción de pagarlo en línea o presencialmente.


 + **Registrar envío de producto  ``<<optional>>``**:  requiere que el ciclista compre el producto en línea, Luego se dará la opción de enviarlo al lugar acordado con el ciclista o que el pase por el producto a la tienda directamente.

***
# **Diagramas de Clases, Componentes y Despliegue (Características Comunes)**

## **Diagrama de Clases**

![](https://docs.google.com/drawings/d/1QTfufFzUvqD7x96wRIhVnykq8T0dMKlepwIIdslYI18/pub?w=960&h=720)

## **Diagrama de Componentes**

![](https://docs.google.com/drawings/d/1q4f_j4w9fIEsGa1z6NI9eP_tMUJ0KvXE2udKuq49Drc/pub?w=959&h=506)

## **Diagrama de Despliegue**

![](https://docs.google.com/drawings/d/1a63E0PXKl4WV--kMzSSArHZFJxMdzaMIjCuY00_iiuE/pub?w=960&h=720)

***

# **Relación de casos de uso con actores**

<table border = 1>
   <theader>
      <tr>
         <td>
            <b>SUBSISTEMAS & CASOS DE USO</b>
         </td>
         <td>
            <b>CICLISTA</b>
         </td>
         <td>
            <b>PRESTADOR DE SERVICIOS</b>
         </td>
         <td>
            <b>SISTEMA</b>
         </td>
      </tr>
   </theader>
   <tbody>
      <tr>
         <td colspan="4">
            <b>DIRECTORIO DE SERVICIOS</b>
         </td>
      </tr>
      <tr>
         <td>
            Registrar categorías de servicios
         </td>
         <td align="center"></td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Visualizar servicios disponibles
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Visualizar información del proveedor
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Solicitar servicio de un proveedor
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Registrar proveedor en la plataforma
         </td>
         <td align="center"></td>
         <td align="center">√</td>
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
         <td colspan="4">
            <b>PERFIL</b>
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
            Iniciar sesión
         </td>
         <td align="center">√</td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Ingresar información del perfil de usuario
         </td>
         <td align="center">√</td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Editar información del perfil de usuario
         </td>
         <td align="center">√</td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Actualizar experiencia de usuario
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
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td colspan="4">
            <b>PLANEACIÓN DE RUTAS</b>
         </td>
      </tr>
      <tr>
         <td>
            Calcular ruta más corta dado un punto de origen y uno de destino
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
            Visualizar zonas peligrosas por accidentalidad o robos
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
            Crear evento de accidente o robo
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td colspan="4">
            <b>COMUNICACIÓN</b>
         </td>
      </tr>
      <tr>
         <td>
            Enviar mensaje a un usuario
         </td>
         <td align="center">√</td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Recibir mensaje de un usuario
         </td>
         <td align="center">√</td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Enviar mensaje a un grupo
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Recibir mensaje de un grupo
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td colspan="4">
            <b>HISTORIAL DE VIAJES</b>
         </td>
      </tr>
      <tr>
         <td>
            Almacenar información de viaje
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Visualizar listado de viajes del historial
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Visualizar detalle de un viaje del historial
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Eliminar uno o varios viajes del listado
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Generar reporte
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td colspan="4">
            <b>DESPLAZAMIENTO GRUPAL</b>
         </td>
      </tr>
      <tr>
         <td>
            Crear evento de desplazamiento grupal
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Editar evento de desplazamiento en grupo
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Eliminar evento de desplazamiento en grupo
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Agregar usuario existente a evento
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Eliminar usuario de evento 
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Aceptar asistencia al evento
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Rechazar asistencia al evento
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Generar recordatorio de evento de desplazamiento en grupo 
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center">√</td>
      </tr>
      <tr>
         <td colspan="4">
            <b>ALQUILER DE BICICLETAS</b>
         </td>
      </tr>
      <tr>
         <td>
            Registrar
         </td>
         <td align="center"></td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Visualizar ubicación de proveedores
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Visualizar información del proveedor
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Registrar alquiler de bicicleta
         </td>
         <td align="center"></td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Registrar entrega de bicicleta 
         </td>
         <td align="center"></td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Visualizar información de la bicicleta 
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td colspan="4">
            <b>INTEGRACIÓN CON REDES SOCIALES</b>
         </td>
      </tr>
      <tr>
         <td>
            Sincronizar información de perfil con cuenta de red social 
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Publicar eventos por la red social
         </td>
         <td align="center">√</td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td colspan="4">
            <b>CONFIGURADOR DE BICICLETAS</b>
         </td>
      </tr>
      <tr>
         <td>
            Definir categorías de componentes de bicicleta
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Seleccionar producto
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Registrar producto
         </td>
         <td align="center"></td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Pagar producto online
         </td>
         <td align="center">√</td>
         <td align="center"></td>
         <td align="center"></td>
      </tr>
      <tr>
         <td>
            Registrar envío de producto
         </td>
         <td align="center"></td>
         <td align="center">√</td>
         <td align="center"></td>
      </tr>
   </tbody>
</table>