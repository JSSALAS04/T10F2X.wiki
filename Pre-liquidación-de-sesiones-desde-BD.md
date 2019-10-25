Cuando una sesión no ha sincronizado su pre liquidación con la estación, es posible que no permita cerrar el turno. Para resolver lo anterior será necesario ejecutar un Script para el cierre desde BD.

## Antes de comenzar...
1. Asegúrese de conocer la IP de acceso local de la vía y la estación, en caso de no conocerla consulte con su técnico de confianza en F2X.
2. Asegúrese de conocer las credenciales de acceso y genere una conexión a la base de datos de la vía y la estación involucrada.
    * Si aún no sabe como validar el item anterior acceda a la siguiente receta [receta](EjemplorecetaWeb.com)
3. Asegúrese de conocer el número de la sesión que no se ha pre liquidado, si aún no sabe como consultarla por favor diríjase a la siguiente [receta](EjemplorecetaWeb.com)

## ¿Como preliquidar la sesión?
1. Una vez generada la conexión con la base de datos de la estación o la vía involucrada, por favor seleccione la carpeta **_Databases_**
   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571952855/DB2_xf4k0m.png)
2. Una vez se desplieguen las diferentes bases de datos que contienen Via o Estación, dé clic derecho sobre la base de datos  `T10_VIA_MOD_PEAJE` de estación o Via para desplegar el siguiente menú de opciones:

   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571953333/DB3_vsoi8b.png)

3. Seleccione la opción `New query` o `Nueva consulta`

4. Al ejecutar el punto anterior, podrá visualizar en pantalla un espacio en blanco asi:
   
   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,w_200,g_face/v1571953790/DB4_w97qxd.png)

   * A continuación le mostraremos el Script almacenado que ejecuta la preliquidación entre Via y estación:

   `declare @sesCodigo as numeric (13,0)=1007100002647`

    `update trsesion`

    `set`

    `Estado = 20,`

    `FechaLiquidacion = (select FechaInicio from trSesion where`

    `SesCodigo in (@sesCodigo)),`

    `NumeroTransacciones = (select count (*) from`

    `trTransaccion where SesCodigo = @sesCodigo)`

    `where`

    `SesCodigo = @sesCodigo`


    `INSERT INTO [dbo].[trArqueo]`

    `([ArqCodigo],[FechaHora],[FechaHoraCorte],[ValorCaja],[FpgId],[Sobrante],[Faltante],[Sobrante_Audit],[Faltante_Audit], `

    `[UsrCodigo_Recaudador],[UsrCodigo_Supervisor],[ValorTabulado],[ValorSobranteAcumulado],[ValorFaltanteAcumulado],` 

    `[ValorRetirosEnPeriodo],[Estado],[ValorCajaArqueoAnterior],[SesCodigo],[Tipo],[TroCodigo])`

    `VALUES`

    `((select max(ArqCodigo)+1 from [trArqueo]),getdate(),getdate(),0,1,0,0,0,0,`

    `(select UsrCodigo from trSesion where sescodigo = @sesCodigo),`

    `(select UsrCodigo from trSesion where sescodigo = @sesCodigo),`

    `(select sum(Valor_Tabulado) from trTransaccion,`

    `where sescodigo = @sesCodigo and Tipo = &#39;TA&#39;),0,0,0,10,0,@sesCodigo,&#39;FIN&#39;,(select TroCodigo from trSesion where sescodigo = @sesCodigo))`

    `GO`   

   * Por favor tenga en cuenta que el valor **_1007100002647 _** la sentencia  **`declare @sesCodigo as numeric (13,0)=1007100002647`** ubicada en la primer linea del SCRIPT, es sólo un ejemplo, en Éste espacio usted deberá sobrescribir el número de la sesión que no ha pre liquidado.

   * Seleccione todo el código anterior y pulze las teclas **_Ctrl+C_** o también puede dar clic derecho sobre la 
   selección del texto y seleccionar la opción **_Copiar_**

 ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1572033380/Sesi%C3%B3n_2_hk9q7u.png)

5. Diríjase al gestor de Base de Datos de la vía y/o estación y en la consulta en blanco previamente abierta, pegue el texto anteriormente copiado, al realizar éste paso podrá visualizar algo similar a esto:

 ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,w_200,g_face/v1572033231/Sesi%C3%B3n_1_ea75hl.png)

   * Si no sabe cómo pegar un texto por favor pulze las teclas **_Ctrl+V_** o también puede dar clic derecho sobre la 
      consulta en blanco y seleccionar la opción **_Pegar_** o **_Paste_** del menú de opciones.
     
   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1571955696/DB7_wynnql.png)

6. Luego diríjase a la barra de opciones (Ubicada en la parte superior de la pantalla) de SQL server y dé clic de en el botón **_Execute_** o **_Ejecutar_**.

   ![Imagen print](https://res.cloudinary.com/djb5dkbyj/image/upload/v1572033548/Sesi%C3%B3n_3_ezkjhx.png)

## ¿Cómo saber si ya sincronizaron las transacciones?

1. En una nueva pestaña del navegador diríjase a la barra de búsqueda y ejecute la URL en el orden: _**IP de la maquina Virtual:Puerto de red asignado/#/login**_

   * **Ejemplo:** `http://10.0.126.89:4200/#/login` 

2. En el panel derecho seleccione el panel de _"Peajes"_

![IMAGEN 10](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,w_200,g_face/v1571847780/opcion_reporting4_hg36zo.jpg)

luego dé clic en la opción _"Gestión turno"_

![IMAGEN 5](https://res.cloudinary.com/djb5dkbyj/image/upload/c_thumb,w_200,g_face/v1571957102/DB9_qrcjv2.png)  

por último dé clic en la opción  _"Panel Auditoria"_ o _"Panel Auditoria turno"_ y filtre por el/los codigos de las transacciones que no habían sincronizado antes de ejecutar esta receta.

![Imagen](https://cdn.icon-icons.com/icons2/281/PNG/256/Pizza-icon_30282.png)

_Recuerde que el script deberá ejecutarse en Vía y Estación ._
