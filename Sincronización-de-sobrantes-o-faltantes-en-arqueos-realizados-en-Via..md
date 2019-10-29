Cuando un sobrante o faltante no se evidencia en la impresión de un arqueo en Via, será necesario hacer validaciones antes de generar ajustes, a continuación le mostramos una receta completa para solucionar éste inconveniente:


## Antes de comenzar...
1. Asegúrese de conocer la IP de acceso local a la Via y a la Estación, en caso de no conocerla consulte con su técnico de confianza en F2X.
2. Genere una conexión con la IP de acceso local utilice herramientas de uso facil, le recomendamos usar TeamViewer, si usted no sabe cómo conectarse con la herramienta mencionada  acceda acceda a la siguiente [receta.](ejemplolink.com) .
3. Asegúrese de conocer cualquier usuario con acceso al portal web de T10 de lo contrario solicítelo con su técnico F2X de confianza. 
4. Valide previamente que el N° de arqueos en Vía sean los mismos de estación.
5. Asegúrese de tener instalado el programa [https://www.getpostman.com/](Descarga Postman aqui.)

## ¿Como sincronizar los Valores del arqueo?
1. Valide que el Servicio de Mensajería ( _F2X.API.Mensajeria 1.0.0.0_) en el carril se esté ejecutando.
   * Para lo anterior, genere una conexión de escritorio con el carril, diríjase a la aplicación de Servicios, pulse la letra F y ubique el servicio mencionado de manera alfabética.

2. Abra el navegador de su preferencia, diríjase a la barra de búsqueda y ejecute la URL en el orden: _**IP de la maquina Virtual de la estación:Puerto de red asignado/#/login**_

   * **Ejemplo:** `http://10.0.126.89:4200/#/login` 

3. En el panel derecho seleccione el panel de _"Peajes"_

![IMAGEN 10](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,w_200,g_face/v1571847780/opcion_reporting4_hg36zo.jpg)

luego dé clic en la opción _"Mantenimiento"_

![IMAGEN 5](https://res.cloudinary.com/djb5dkbyj/image/upload/v1572289252/Arqueo1_pomc4y.png)

seleccione la opción Mensajería y por último seleccione la opción mensajes

![IMAGEN 5](https://res.cloudinary.com/djb5dkbyj/image/upload/v1572289252/Arqueo2_kk64rq.png)

4. En el campo superior derecho seleccione la Via/Carril que no sincronizó los valores del arqueo fin y luego dé clic en el botón **_Buscar_**

![IMAGEN 5](https://res.cloudinary.com/djb5dkbyj/image/upload/v1572289544/Arqueo3_rm137j.png)

5. En pantalla deberá observar los mensajes de la via que aún no han sido sincronizados con la estación, por lo tanto deberá reenviar dichos mensajes con el botón  ![IMAGEN 5](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,w_200,g_face/v1572290030/Areque5_maomew.png).

   * Tenga en cuenta que todos los mensajes no sincronizarán de inmediato, cada uno de ellos tendrá un tiempo promedio y en orden consecutivo.

 * Si no existen mensajes encolados en última opción tendrá que sincronizar con ayuda de la herramienta Postman con la URL _http:// IP:puerto/Api/Numero de Vía/AyudanteSincronizador/Arqueo/ID o numero de la sesión_

   * Ejemplo: `http://10.0.144.11:9097/Api/V1/AyudanteSincronizador/Arqueo/1001100002870`

_Si la sesión ya fue pre-liquidada se debe volver a preliquidar, por lo que se debe eliminar el retiro creado en la pre-liquidación (de tipo EST) y cambiar el estado de la sesión en 20._

## ¿Cómo saber si ya sincronizaron los valores faltantes?

1. Genere una conexión a la Base de Datos de la estación.
2. Una vez generada la conexión con la base de datos de la estación involucrada, por favor seleccione la carpeta **_Databases_**

   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571952855/DB2_xf4k0m.png)

3. Una vez se desplieguen las diferentes bases de datos que contiene la estación, dé clic derecho sobre la base de datos  `T10_VIA_MOD_PEAJE` para desplegar el siguiente menú de acciones:

   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571953333/DB3_vsoi8b.png)

4. Seleccione la opción `New query` o `Nueva consulta`

5. Al ejecutar el punto anterior, podrá visualizar en pantalla un espacio en blanco asi:

![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,w_200,g_face/v1571953790/DB4_w97qxd.png)

   * A continuación te mostramos la consulta que deberá copiar y pegar en su query en blanco, para validar si la sincronización del arqueo fue exitoso. 

`declare @trocodigo as decimal`

`declare @viaId as decimal`

`set @trocodigo = 102019092806`

`set @viaId = 10011`

`select * from trarqueo arq`

`join trsesion ses on arq.SesCodigo = ses.SesCodigo`

`where arq.TroCodigo = @trocodigo and ses.ViaId = @viaId`

`select * from [10.0.144.11].[T10_VIA_MOD_PEAJE].dbo.trarqueo arq join [10.0.144.11].[T10_VIA_MOD_PEAJE].dbo.trsesion ses on arq.SesCodigo = ses.SesCodigo where arq.TroCodigo = @trocodigo and ses.ViaId = @viaId`

   * Tenga en cuenta que las IP de la consulta deben ser cambiadas por las de la Via, que `@trocodigo` y `@viaId` declarados anteriormente son sólo ejemplares y que  para su consulta propia deberá introducir el código del arqueo y el de la vía respectivamente.


![Imagen](https://cdn.icon-icons.com/icons2/281/PNG/256/Pizza-icon_30282.png)


