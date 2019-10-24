En caso que una transacción se quede represada en la base de datos SINCRO de la vía, es por que posiblemente no cumple criterios de estructura. Hoy mostraremos la manera de sincronizar cuando el campo ausente sea TcmCódigo.

## Antes de comenzar...
1. Asegúrese de conocer la IP de acceso local de la vía, en caso de no conocerla consulte con su técnico de confianza en F2X.
2. Asegúrese de conocer las credenciales de acceso y genere una conexión a la base de datos de la vía involucrada
    * Si aún no sabe como validar el item anterior acceda a la siguiente receta [receta](EjemplorecetaWeb.com)

## ¿Como sincronizar las transacciones?
1. Una vez generada la conexión con la base de datos de la estación o la vía involucrada, por favor seleccione la carpeta **_Databases_**
   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571952855/DB2_xf4k0m.png)
2. Una vez se desplieguen las diferentes bases de datos que contiene la Via, dé clic derecho sobre la base de datos  `T10_VIA_MOD_PEAJE` para desplegar el siguiente menú de acciones:

   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571953333/DB3_vsoi8b.png)
3. Seleccione la opción `New query` o `Nueva consulta`

4. Al ejecutar el punto anterior, podrá visualizar en pantalla un espacio en blanco asi:
   
   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,w_200,g_face/v1571953790/DB4_w97qxd.png)

   * A continuación te mostramos el procedimiento almacenado que ejecuta la sincronización entre Via y estación:

   `-- =============================================`

    `-- Author: JONATHAN DAZA VALLEJO`

    `-- Create date: 2019-09-28`

    `-- Description: PROCEDIMEINTO ALMACENADO PARA`

    `CORREGIR LAS TRANSACCIONES QUE TENGAN TCMID`

    `NULO`

    `-- =============================================`

    `CREATE PROCEDURE Tool_CorregirTransaccionSinTcmId`

    `@traCodigo DECIMAL(15,0)`

    `AS`

    `BEGIN`

    `DECLARE`

    `@TcmCodigo as varchar(20),`

    `@TcmId as int`

    `select @TcmCodigo=TcmCodigo,@TcmId=a.TcmId from trTransaccionDetalle a inner join coTipoCliente b on 
     (a.TcmId=b.TcmId)`
 
    `where TraCodigo=@traCodigo if (isnull(@TcmCodigo,&#39;&#39;)=&#39;&#39;)`

    `begin`

    `print (&#39;no se encontró el tmc codigo par ala transacción&#39;)`

    `return`

    `end`


    `UPDATE trTransaccion set TcmId_Tabulado=@TcmId where TraCodigo=@traCodigo`

    `UPDATE T10_VIA_SINCRO.sincro.siMensaje SET Objeto=REPLACE(Objeto,&#39;&quot;TcmCodigo&quot;:null&#39;, 
    &#39;&quot;TcmCodigo&quot;:&quot;&#39;+ @TcmCodigo+&#39;&quot;&#39;),estado=10 WHERE Estado=20 and Objeto like 
    &#39;%&#39;+@TcmCodigo+&#39;%&#39; `

    `END`

    `GO`

   * Seleccione todo el código anterior y pulze las teclas **_Ctrl+C_** o también puede dar clic derecho sobre la 
   selección del texto y seleccionar la opción **_Copiar_**

 ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571954965/DB5_eeyqvr.png)

5. Diríjase al gestor de Base de Datos de la vía y en la consulta en blanco previamente abierta, pegue el texto anteriormente copiado, al realizar éste paso podrá visualizar algo similar a esto:

 ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571955466/DB6_au3v9s.png)

   * Si no sabe cómo pegar un texto por favor pulze las teclas **_Ctrl+V_** o también puede dar clic derecho sobre la 
      consulta en blanco y seleccionar la opción **_Pegar_** o **_Paste_** del menú de opciones.
     
   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571955696/DB7_wynnql.png)

6. Luego diríjase a la barra de opciones (Ubicada en la parte superior de la pantalla) de SQL server y dé clic de en el botón **_Execute_** o **_Ejecutar_**.

   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571956207/DB8_hosy3x.png)

## ¿Cómo saber si ya sincronizaron las transacciones?

1. En una nueva pestaña del navegador diríjase a la barra de búsqueda y ejecute la URL en el orden: _**IP de la maquina Virtual:Puerto de red asignado/#/login**_

   * **Ejemplo:** `http://10.0.126.89:4200/#/login` 

2. En el panel derecho seleccione el panel de _"Peajes"_

![IMAGEN 10](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,w_200,g_face/v1571847780/opcion_reporting4_hg36zo.jpg)

luego dé clic en la opción _"Gestión turno"_

![IMAGEN 5](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,w_200,g_face/v1571957102/DB9_qrcjv2.png)  

por último dé clic en la opción  _"Panel Auditoria"_ o _"Panel Auditoria turno"_ y filtre por el/los codigos de las transacciones que no habían sincronizado antes de ejecutar esta receta.

![Imagen](https://cdn.icon-icons.com/icons2/281/PNG/256/Pizza-icon_30282.png)

_Este procedimiento almacenado actualiza el JSON y le asocia el TcmCodigo correcto para corregir la transacción._

