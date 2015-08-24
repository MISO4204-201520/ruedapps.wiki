# **Casos de Uso**

## **Actores**

* Ciclista - segmento de mercado Usuario final
* Prestador de servicios - segmento de mercado Intermediario
 
## **Obligatorios**

**1. Información y planeación de rutas**

_La presentación de información de rutas para ciclistas es el servicio base para conseguir nuevos usuarios_

  + Buscar ruta más corta dado un punto de origen y uno de destino
    + Encontrar la ruta más corta usando todas las vías disponibles, tanto ciclorrutas como calles y avenidas

  + Buscar ruta más segura dado un punto de origen y uno de destino
    + Encontrar la ruta más corta usando solamente ciclorrutas (si es posible) y evitando zonas peligrosas

  + Visualizar ubicación actual del ciclista
    + Ubicar al ciclista en el mapa de la ciudad

  + Visualizar zonas peligrosas por accidentalidad y robos
    + Mostrar en el mapa lugares donde los demás usuarios han reportado eventos de inseguridad o mala infraestructura

  + Visualizar centros de servicio 
    + Mostrar en el mapa el lugar donde se encuentran lugares como montallantas, talleres, tiendas de accesorios para bicicletas. Resaltar los centros de servicio de acuerdo a la ubicación del ciclista y su cercanía con la ruta actual

  + Consultar eventos registrados por otros usuarios 
    + Mostrar en el mapa lugares donde se presenten situaciones como hueco y desniveles en la vía, accidentalidad, peligro. También mostrar eventos climáticos.

  + Registrar evento
    + Reportar una ubicación con un evento de interés para los ciclistas, como los mencionados en el CU anterior. Sólo disponible para usuarios registrados.

+ **Diagrama**

![](https://drive.google.com/open?id=0B0mdh-8lnZhAOGdibWNMUVN2V2M)

**2. Directorio de servicios**

_Este módulo permite la centralización de los servicios de interés para los ciclistas, y la solicitud de los mismos_

  + Solicitar servicio
    + Un ciclista puede solicitar un servicio de un proveedor (eg. despinchado de llanta, emergencia médica).       
    + Requiere que el proveedor se encuentre activo en la plataforma.

  + Visualizar servicio 
    + Un ciclista puede visualizar el detalle de un servicio prestado por un proveedor. 
    + Incluye descripción del servicio, proveedor, horario de atención, ubicación, y precio.

  + Buscar servicio
    + Un ciclista puede buscar un servicio dado un criterio de búsqueda. Así, se debe especificar el servicio requerido, y de manera opcional el proveedor de preferencia, y la ubicación.

  + Listar servicios
    + Un ciclista puede listar todos los servicios ofrecidos por la plataforma. Se hace el ordenamiento por servicio, con posibilidad de organizar los elementos por ubicación del proveedor respecto a la ubicación del ciclista.

  + Registrarse
    + El proveedor debe registrarse previamente en la plataforma para exponer sus servicios. Debe ingresar nombre del proveedor, categoría de servicio, descripción del servicio, horario de atención, ubicación, y precio.

  + Iniciar sesión
    + El proveedor puede iniciar sesión en la plataforma para prestar sus servicios a la comunidad de ciclistas.

  + Aceptar solicitud
    + Un proveedor puede aceptar la solicitud efectuada por un ciclista. Debe hacer el trámite respectivo en su negocio.

+ **Diagrama**

**3. Perfil de usuario**

  _El perfil de usuario es de vital importancia dentro de la aplicación, para poder realizar un seguimiento de las actividades de cada individuo, que son de interés a los proveedores de servicios_

 

## Opcionales