La siguiente receta podrá realizarse para reliquidar el arqueo y la sesión del turno con un faltante no real eclusivamente en Accenorte. Para lo anterior será necesario ejecutar un Script en Base de datos.

## Antes de comenzar...
1. Asegúrese de conocer la IP de acceso local a la Via, en caso de no conocerla consulte con su técnico de confianza en F2X.
2. Genere una conexión con la IP de acceso local, para esto utilice herramientas de uso facil, le recomendamos usar TeamViewer, si usted no sabe cómo conectarse con la herramienta mencionada  acceda acceda a la siguiente [receta.](ejemplolink.com) .
3. Asegúrese de conocer las credenciales y un usuario de acceso a la base de datos en Vía.

## ¿Como ajustar el arqueo con el faltante no real?

1. Genere una conexión a la Base de Datos de la estación.
2. Una vez generada la conexión con la base de datos de la estación involucrada, por favor seleccione la carpeta **_Databases_**. 

   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571952855/DB2_xf4k0m.png)

3. Una vez se desplieguen las diferentes bases de datos que contiene la estación, dé clic derecho sobre la base de datos  `T10_VIA_MOD_PEAJE` para desplegar el siguiente menú de acciones:

   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571953333/DB3_vsoi8b.png)``

4. Seleccione la opción `New query` o `Nueva consulta`

5. Al ejecutar el punto anterior, podrá visualizar en pantalla un espacio en blanco asi:

![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,w_200,g_face/v1571953790/DB4_w97qxd.png)

   * A continuación te mostramos la consulta que deberá copiar y pegar en su query en blanco, para validar si la sincronización del retiro fue exitoso. 

`Declare @sescodigo as decimal = 1004100011295`

`Declare @ValorRetirosEnPeriodo as float`

`Declare @ValorTabulado as float`

`Declare @ValorAuditado as float`

`Declare @SobranteFaltanteArqueo as float`

`Declare @ValorCaja as float`

`Declare @ValorTotalRetiros as float`

`Declare @SobranteFaltanteSesionDetalle as float`

`select @ValorTabulado = SUM(Valor_Tabulado) from trTransaccion where SesCodigo = @sescodigo and Tipo = &#39;TA&#39; and FpgId_Tabulado = 1 and Estado &lt;&gt; 30`

`select @ValorRetirosEnPeriodo = SUM(Valor) from trRetiro where SesCodigo = @sescodigo and Estado = 20 and Tipo =` &#39;VIA&#39; `

`select @ValorCaja = ValorCaja from trArqueo where SesCodigo = @sescodigo and Tipo = &#39;FIN&#39; set @SobranteFaltanteArqueo = (@ValorCaja + @ValorRetirosEnPeriodo)-@ValorTabulado IF (@SobranteFaltanteArqueo = 0)`

`BEGIN`

`update trArqueo set ValorRetirosEnPeriodo = @ValorRetirosEnPeriodo, ValorTabulado = @ValorTabulado, Sobrante=0,Faltante=0 where SesCodigo = @sescodigo and Tipo = &#39;FIN&#39; `

`END`

`ELSE IF (@SobranteFaltanteArqueo &lt; 0)`

`BEGIN`

`update trArqueo set ValorRetirosEnPeriodo = @ValorRetirosEnPeriodo, ValorTabulado = @ValorTabulado, Sobrante=0,Faltante=(@SobranteFaltanteArqueo*-1) where SesCodigo = @sescodigo and Tipo = &#39;FIN&#39; `
`END`

`ELSE`}

`BEGIN`

`update trArqueo set ValorRetirosEnPeriodo = @ValorRetirosEnPeriodo, ValorTabulado = @ValorTabulado, Sobrante=@SobranteFaltanteArqueo,Faltante=0 where SesCodigo = @sescodigo and Tipo = &#39;FIN&#39; `

`END`

`select @ValorAuditado = SUM(COALESCE(Valor_auditado,Valor_Tabulado)) from trTransaccion where SesCodigo = @sescodigo and Tipo = &#39;TA&#39; and FpgId_Tabulado = 1 /*efectivo*/ and Estado &lt;&gt; 30 `

`/*anulado*/`

`select @ValorTotalRetiros = SUM(Valor) FROM trRetiro WHERE SesCodigo = @sescodigo AND Estado = 20`

`/*activo*/`

`set @SobranteFaltanteSesionDetalle = @ValorTotalRetiros - @ValorAuditado` 

`--select * from trSesionDetalle where SesCodigo = @sescodigo and Activo = 1 `

    * Tenga en cuenta que si es Sobrante deberá ejecutar 

`--update trSesionDetalle set Faltante = 0, Sobrante=12900 where SedCodigo = 100410001129501`

    * Tenga en cuenta que si es Faltante

`--update trSesionDetalle set Faltante = 0, Sobrante=12900 where SedCodigo = 100410001129501`

`IF (@SobranteFaltanteSesionDetalle = 0)`

`BEGIN`

`update trSesionDetalle set Faltante = 0, Sobrante=0 where SedCodigo = @sescodigo and Activo = 1`

`END`

`ELSE IF (@SobranteFaltanteSesionDetalle &lt; 0)`

`BEGIN`

`update trSesionDetalle set Faltante = (@SobranteFaltanteSesionDetalle*-1), Sobrante=0 where SedCodigo = @sescodigo and Activo = 1`

`END`

`ELSE`

`BEGIN`

`update trSesionDetalle set Faltante = 0, Sobrante=@SobranteFaltanteSesionDetalle where SedCodigo = @sescodigo and Activo = 1`

`END`

6. Tenga en cuenta que _SesCodigo_ corresponde al código de la sesión preliquidados con el faltante no real, para realizar esta receta deberá cambiar el valor del campo por el de la sesión correspondiente.

![Imagen](https://cdn.icon-icons.com/icons2/281/PNG/256/Pizza-icon_30282.png)