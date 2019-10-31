Cuando un retiro no se evidencia en gestión de turnos de la estación, será necesario hacer validaciones antes de generar ajustes, a continuación le mostramos una receta completa para solucionar éste inconveniente:

## Antes de comenzar...
1. Asegúrese de conocer la IP de acceso local a la Via y a la Estación, en caso de no conocerla consulte con su técnico de confianza en F2X.
2. Genere una conexión con la IP de acceso local, para esto utilice herramientas de uso facil, le recomendamos usar TeamViewer, si usted no sabe cómo conectarse con la herramienta mencionada  acceda acceda a la siguiente [receta.](ejemplolink.com) .
3. Asegúrese de conocer cualquier usuario con acceso al portal web de T10 de lo contrario solicítelo con su técnico F2X de confianza. 
4. Valide previamente que el retiro si esté ausente en la estación
5. Asegúrese de tener instalados los medios de POSTMAN.

## ¿Como sincronizar los retiros?

1. Utilizando los medios de postman accediendo a la URL _http:// IP:puerto/Api/Numero de Vía/AyudanteSincronizador/Retiro/ID o numero del retiro_

   * Ejemplo: `http://10.0.144.11:9097/Api/V1/AyudanteSincronizador/Retiro/1001100002870`

_Si la sesión ya fue pre-liquidada se debe volver a preliquidar, por lo que se debe eliminar el retiro creado en la pre-liquidación que es de tipo EST y colocar el estado de la sesión en 20._

## ¿Como saber que ya sincronizaron los retiros de la Via a la Estación?

1. Genere una conexión a la Base de Datos de la estación.
2. Una vez generada la conexión con la base de datos de la estación involucrada, por favor seleccione la carpeta **_Databases_**

   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571952855/DB2_xf4k0m.png)

3. Una vez se desplieguen las diferentes bases de datos que contiene la estación, dé clic derecho sobre la base de datos  `T10_VIA_MOD_PEAJE` para desplegar el siguiente menú de acciones:

   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571953333/DB3_vsoi8b.png)

4. Seleccione la opción `New query` o `Nueva consulta`

5. Al ejecutar el punto anterior, podrá visualizar en pantalla un espacio en blanco asi:

![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,w_200,g_face/v1571953790/DB4_w97qxd.png)

   * A continuación te mostramos la consulta que deberá copiar y pegar en su query en blanco, para validar si la sincronización del retiro fue exitoso. 

` -------------------------------------------------------------------- `

` -- Consulta para verificar. ` 

` -------------------------------------------------------------------- `

` declare @trocodigo as decimal`

`declare @viaId as decimal`

`set @trocodigo = 102019100114`

`set @viaId = 10081`

`select ret.* from trRetiro ret join trsesion ses on ret.SesCodigo = ses.SesCodigo where ret.TroCodigo = @trocodigo and ses.ViaId = @viaId`

`select ret.* from [10.0.36.81].[T10_VIA_MOD_PEAJE].dbo.trRetiro ret join [10.0.36.81].[T10_VIA_MOD_PEAJE].dbo.trsesion ses on ret.SesCodigo = ses.SesCodigo where ret.TroCodigo = @trocodigo and ses.ViaId = @viaId`

   * Tenga en cuenta que las IP de la consulta deben ser cambiadas por las de la Via, que `@trocodigo` y `@viaId` declarados anteriormente son sólo ejemplares y que  para su consulta propia deberá introducir el código del arqueo y el de la vía respectivamente.

6. Si el paso anterior mostró los resultados esperados, la sesión afectada por el retiro que no sincronizó podrá ser re liquidada y por ende deberá ser eliminado el retiro que no sincronizó correctamente.

  * Para lo anterior deberá realizar nuevamente los puntos 1,2,3 y 4 (De la actual sección) para copiar y pegar siguiente consulta.

   `delete trRetiro where retcodigo = 100000015056`
   `update trSesion set estado = 20 where SesCodigo = 1008100002650`

     * Tenga en cuenta que _retcodigo_ y  _SesCodigo_ corresponden a los códigos del Retiro y la sesión (Respectivamente) anteriormente liquidados con el retiro erroneo.

![Imagen](https://cdn.icon-icons.com/icons2/281/PNG/256/Pizza-icon_30282.png)



