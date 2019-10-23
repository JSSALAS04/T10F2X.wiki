Para activar permisos de reportes de manera local será necesario comprobar la conexión a Internet y tener los siguientes items:

## Antes de comenzar...
1. Asegurese de conocer la IP de acceso local, en caso de no conocerla consulte con su técnico de confianza en F2X.
2. Genere una conexión con la IP de acceso local utilice herramientas de uso facil, le recomendamos usar TeamViewer, si usted no sabe cómo conectarse con la herramienta mencionada  acceda acceda a la siguiente [receta.](ejemplolink.com) .
3. Asegurese de conocer las credenciales de acceso al servidor local, en caso de no conocerlas consulte con su técnico de confianza en F2X.
4. Valide si ya existe el dominio y el usuario correspondiente. 
    * Si aún no sabe como validar el item anterior acceda a la siguiente receta [receta](EjemplorecetaWeb.com)

## ¿Como generar los permisos?

1. Diríjase a la barra de búsqueda de su navegador y ejecute la URL en el orden: _**IP de la maquina Virtual /Nombre Asignado por defecto por Reporting server.**_

   * Ejemplo: _**`http://10.0.126.89/Reports_SQLEXPRESS`**_.

2. El acceso a la URL deberá autenticarse con las credenciales de  ingreso a la maquina virtual. Para esto requerirá un Usuario y una contraseña conocidas previamente.

   * En caso de no obtener respuesta por su navegador de preferencia, intente otra alternativa de navegadores.

1. Valide que su configuración de Reporting server cuente con las carpetas _**T10**_ y _**T10hist**_
     * Si aún no sabe como configurar su reporting server, acceda a la siguiente [receta.](ejemplolink.com)  

3. Dé clic derecho sobre la carpeta _**T10**_ y seleccione la opción _**"Administrar"**_.

4. Seleccione la opción _**"Seguridad"**_ ubicada a lado izquierdo de la pantalla.

5. Seleccione la opción  ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,g_face,w_200/v1571785074/opcion_reporting_aeyesd.jpg)
  para desplegar el campo de búsqueda de usuarios y los check box de peticiones.

6. En el campo de busqueda ingrese el nombre del dominio, seguido un backslash y luego el nombre del usuario.

    * EJEMPLO: _`F2X\AdminReportes`_

7. Seleccione la opción ![IMAGEN 2](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571785318/opcion_reporting2_othncc.jpg) y dé clic en guardar.

![Imagen](https://cdn.icon-icons.com/icons2/281/PNG/256/Pizza-icon_30282.png)

8. Realice nuevamente los pasos 3,4,5,6 y 7 para la carpeta _**T10hist**_.


_No olvide que ésta receta puede utilizarla en cualquier estación o CCO._

## ¿Ya podemos generar reportes?

Para validar si un usuario ya puede generar reportes puede comprobar 

1. En una nueva pestaña del navegador diríjase a la barra de búsqueda y ejecute la URL en el orden: _**IP de la maquina Virtual:Puerto de red asignado/#/login**_

   * **Ejemplo:** `http://10.0.126.89:4200/#/login` 

2. En el panel derecho seleccione el panel de _"Peajes"_

![IMAGEN 10](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,w_200,g_face/v1571847780/opcion_reporting4_hg36zo.jpg)

luego dé clic en la opción _"Reportes"_

![IMAGEN 5](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,w_200,g_face/v1571847994/opcion_reporting4_ug1doc.jpg)  

y genere cualquier reporte de las listas desplegables.

_Si al final del procedimiento se evidencia un mensaje de error, por favor comuníquese con su técnico de confianza en F2X._
