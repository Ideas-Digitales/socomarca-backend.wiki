Inserta un documento al ERP

# Descripción de los campos del body:

Notas:

*1\. Ϯ indica valor se obtiene desde la modalidad si se omite*

# encabezado `datos.`

| campo | tipo | requerido | descripción |
| --- | --- | --- | --- |
| `empresa` | *{char(2)}* | requerido si se omite `rutEmpresa` | identificador correlativo de la *empresa* en la base de datos. `dbo.CONFIGP.EMPRESA`. |
| `rutEmpresa` | *{char(13)}* | requerido si se omite `empresa` | RUT de la *empresa* `dbo.CONFIGP.RUT` |
| `tido` | *{char(3)}* | siempre | <br><br>Tipo de documento a intsertar. Valores posibles:<br><br><ul><li><p>OCC : Orden de compra</p></li><li><p>GRC : Guía recepción de compra</p></li><li><p>GDV : Guía despacho venta</p></li><li><p>FCC : Factura de compra</p></li><li><p>COV : Cotización</p></li><li><p>NVV : Nota de venta (o nota de pedido)</p></li><li><p>FCV : Factura de venta</p></li><li><p>BLV : Boleta de venta</p></li><li><p>NCV : Nota de crédito</p></li><li><p>FDV : Nota de débito venta</p></li><li><p>GDI: guía de despacho interna</p></li><li><p>GTI: Guía de salida por traslado</p></li><li><p>GRD: Guía recepción de devolución del cliente</p></li><li><p>GRI: Guía de recepción interna</p></li></ul> |
| `folio` | *{char(10)}* | (Ϯ) | \-Folio del documento. Si el documento es emitido por la empresa se debe omitir este campo, de manera que el ERP asigne numeración por modalidad. |
| `sucursalEmpresa` | *{char(3)}* | (Ϯ) | Código de sucursal de la empresa donde se asignará el pedido. `dbo.TABSU.KOSU` |
| `codigoEntidad` | *{char(13)}* | siempre | Código de *entidad* `dbo.MAEEN.KOEN`. Si no coincide con ningún código de *entidad* busca coincidencia por RUT (`dbo.MAEEN.RTEN`) |
| `sucursalEntidad` | *{char(10)}* | si se omite busca sucursal principal | Código de sucursal de la *entidad* `dbo.MAEEN.SUEN` |
| `funcionario` | *{char(10)}* | (Ϯ) | Código del funcionario autor del documento (vendedor) `dbo.TABFU.KOFU` |
| `emailFuncionario` | *{char()}* | (Ϯ) | Email del funcionario (es redundante con `funcionario`, aplica como criterio de búsqueda si el código no se conoce) `dbo.TABFU.EMAIL` |
| `neto` | *{float}* | Si se omite se calcula a partir de la suma del detalle | Valor neto del documento. . `dbo.MAEEDO.VANEDO` |
| `bruto` | *{float}* | Si se omite se calcula a partir de la suma del detalle | Valor bruto del documento. `dbo.MAEEDO.VABRDO` |
| `iva` | *{float}* | Si se omite se calcula a partir de la suma del detalle afecto | Valor del IVA (Perú: IGV) del documento. `dbo.MAEEDO.VAIVDO` |
| `flujoVenta` | *{char(10)}* | opcional | <br><br>Flujo de venta. Permite indicar al ERP si la venta se somete a un flujo documental especial. Valores posibles:<br><br><ul><p></p><li><p>NVVBLV : Indica una nota de venta que debe dar origen a una boleta</p></li><p></p><li><p>NVVFCV : Indica una nota de venta que debe dar origen a una factura</p></li><p></p></ul> |
| `modalidad` | *{char(5)* | requerido si se omiten campos (Ϯ) | Código de la modalidad a usar para obtener datos por defecto. |
| `exento` | *{boolean}* | opcional | Si viene se graba el documento en su variante exenta (si existe) |
| `fechaEmision` | *{date:YYYY-MM-DD}* | opcional | Fecha de emisión del documento (si se omite asume actual) |
| `ordenCompra` | *{char(40)}* | opcional | Anotación órden de compra asociada al documento `dbo.MAEEDOOB.OCDO` |
| `condicionPago` | *{char(40)}* | opcional | Anotación condición de pago pactada `dbo.MAEEDOOB.CPDO` |
| `observacion` | *{char(250)}* | opcional | Anotación libre al documento `dbo.MAEEDOOB.OBDO` |
| `codigoEntidadDespacho` | *{char(13)}* | opcional | Código de *entidad* despacho (si es distinta a la del documento) `dbo.MAEEDO.ENDOFI` |
| `sucursalEntidadDespacho` | *{char(10)}* | requerido si viene `codigoEntidadDespacho` | Código de sucursal de la *entidad* despacho `dbo.MAEEDO.SUENDOFI` |
| `rutContacto` | *{char(13)}* | opcional | RUT de la persona de *contacto* asociado al documento. Administrar contactos con el serivio [`/contactos`](https://documenter.getpostman.com/view/467703/SzYZ2KFx?version=latest) `dbo.MAEEDO.SUENDOFI` |
| `proyecto` | *{char(10)}* | opcional | Código de proyecto asociado al documento `dbo.MAEEDO.PROYECTO` |
| `centroCosto` | *{char(8)}* | (Ϯ) opcional | Código de centro costo del documento `dbo.MAEEDO.LUVTDO` (validación `dbo.TABLUG.LUVT`) |
| `lisactiva` | *{char(8)}* | (Ϯ) opcional | Código de la lista de precio a usar en el detalle `dbo.MAEEDO.LISACTIVA` (validación `'TABPP' + dbo.TABPP.KOLT`) |
| `subtido` | *{char(3)}* | opcional | Código sub-tipo de documento (`IMP`:Importación), (`AJU`:Guía de ajuste de inventario)  `dbo.MAEEDO.SUBTIDO` |
| `texto1` | *{char(80)}* | opcional | Campo observación texto1 `dbo.MAEEDOOB.TEXTO1` |
| `motivo` | *{char(10)}* | opcional | Campo observación motivo `dbo.MAEEDOOB.MOTIVO` |
| `retirador` | *{char(13)}* | opcional | Código del agente retirador de mercadería `dbo.MAEEDOOB.DIENDESP`. Validación: `dbo.TABRETI.KORETI` |
| `placaPatente` | *{char(10)}* | opcional | Placa patente del vehículo retirador de mercadería `dbo.MAEEDOOB.PLACAPAT`. Validación: `dbo.TABPLACA.PLACA` |
| `numeroVencimientos` | *{int}* | opcional | Número de vencimientos (cuotas) del documento `dbo.MAEEDO.NUVEDO`. (si se omite aplican reglas de la entidad) |
| `fechaPrimerVencimiento` | *{date: YYYY-MM-DD}* | opcional | Fecha del primer vencimiento del documento `dbo.MAEEDO.FE01VEDO`. (si se omite aplican reglas de la entidad) |
| `fechaUltimoVencimiento` | *{date: YYYY-MM-DD}* | opcional | Fecha del último vencimiento del documento `dbo.MAEEDO.FEULVEDO`. (si se omite aplican reglas de la entidad) |
| `tipoDespacho` | *{int:1,2}* | opcional | Tipo de despacho (1=normal,2=diferido) `dbo.MAEEDO.DESPACHO` |
| `procentajePie` | *{float}* | opcional | Porcentaje del valor bruto del documento a pagar con fecha de emisión del documento (usar excluyentemente con `valorPie`) `dbo.MAEEDO.POPIDO` |
| `valorPie` | *{float}* | opcional | Valor de la cuota con fecha vencimiento igual a la fecha de emisión del documento (usar excluyentemente con `porcentajePie`) `dbo.MAEEDO.VAPIDO` |
| `fechaEntregaDocumento` | _{date:YYYYMMDD}_ | Fecha esperada de despacho a nivel documento (puede variar por línea) |  |
| `dte` | _{boolean} | Si es *true* indica documento tributario electrónico. Si se omite aplicar reglas de modalidad `dbo.MAEEDO.TIDOELEC` |  |
| `bodegaDestino` | _{char(3)}_ | Código de bodega esperada de recepción del documento (Sólo para documentos tipo GTI) |  |
| `kobo` | _{char(3)}_ | |Código de bodega (sobreescribe a la de la modalidad. Puede ser a su vez sobreescrita por la indicación de bodega en el detalle  |
| `texto1` | _{char(80)} | Texto libre asociado al documento | `dbo.MAEEDOOB.TEXTO1` |
| `texto2` | _{char(80)} | Texto libre asociado al documento | `dbo.MAEEDOOB.TEXTO2` |
| `texto3` | _{char(80)} | Texto libre asociado al documento | `dbo.MAEEDOOB.TEXTO3` |
| `texto4` | _{char(80)} | Texto libre asociado al documento | `dbo.MAEEDOOB.TEXTO4` |
| `texto5` | _{char(80)} | Texto libre asociado al documento | `dbo.MAEEDOOB.TEXTO5` |
| `texto6` | _{char(80)} | Texto libre asociado al documento | `dbo.MAEEDOOB.TEXTO6` |
| `texto7` | _{char(80)} | Texto libre asociado al documento | `dbo.MAEEDOOB.TEXTO7` |

# detalle `datos.lineas[]`

| Campo | tipo | requerido | Descipción |
| --- | --- | --- | --- |
| `codigoProducto` | *{char(13)}* | requerido | Código de producto o servicio `dbo.MAEPR.KOPR` |
| `cantidad` | *{float}* | requerido | Cantidad de venta `dbo.MAEDDO.CAPRCO1` (`dbo.MAEDDO.CAPRCO2` si la `idUnidad` lo indica) |
| `idUnidad` | 1,2 | Si es null asume 1 | Índice de la unidad en que se realiza la transacción (1 o 2) `dbo.MAEDDO.UDTRPR` |
| `precioNetoUnitario` | *{float}* | Si es null utiliza valor lista de precio | Valor neto unitario del producto (antes de descuentos y/o recargos) |
| `precioBrutoUnitario` | *{float}* | Si es null utiliza valor lista de precio | Valor bruto unitario del producto (antes de descuentos y/o recargos) |
| `valorNetoLinea` | *{float}* | si es null utiliza valor lista precio | Valor neto de la línea (después de descuentos y/o recargos) |
| `valorBrutoLinea` | *{float}* | si es null utiliza valor lista precio | Valor bruto de la línea (después de descuentos y/o recargos) |
| `ivaLinea` | *{float}* | Si es null se calcula | Valor IVA de la línea |
| `desc1` | *{float}* | Si es null asume 0 | Porcentaje de descuento 1 |
| `desc2` | *{float}* | Si es null asume 0 | Porcentaje de descuento 2 |
| `desc3` | *{float}* | Si es null asume 0 | Porcentaje de descuento 3 |
| `desc4` | *{float}* | Si es null asume 0 | Porcentaje de descuento 4 |
| `despacho` | *{boolean}* | Si es null aplican reglas de modalidad | Indica si el documento mueve stock en caso de facturas o notas de crédito |
| `idrst` | *{int}* | opcional | ID de la línea sustentatoria (por ejemplo: si el documento es una guía de despacho, acá se referencia la línea de la factura que se está despachando) (alternativamente, puede referenciarse el documento por `tidopa`,`nudopa`,`nulidopa`, |
| `nudopa` | *{char(10)}* | opcional | Folio de la línea sustentatoria (por ejemplo: si el documento es una guía de despacho, acá se referencia la línea de la factura que se está despachando) |
| `tidopa` | *{char(3)}* | opcional | Tipo de documento de la línea sustentatoria (por ejemplo: si el documento es una guía de despacho, acá se referencia la línea de la factura que se está despachando) |
| `nulidopa` | *{char(5)}* | opcional | Número de linea de la línea sustentatoria (por ejemplo: si el documento es una guía de despacho, acá se referencia la línea de la factura que se está despachando) |
| `centroCosto` | *{char(8)}* | (Ϯ) opcional | Código de centro costo de la línea `dbo.MAEDDO.LUVTLIDO` (validación `dbo.TABLUG.LUVT`) |
| `nombreProducto` | *{char(50)}* | opcional | Utilizar este campo sólo si se quiere reemplazar la glosa del producto definida en el maestro por un valor particular para el documento. Si se omite este campo se utiliza el nombre ingresado en el maestro. `dbo.MAEDDO.NOKOPR` |
| `vendedor` | *{char(3)}* | (Ϯ) opcional | Código de vendedor de la línea. Si se omite se usa el funcionario del documento, o el vendedor de la modalidad en su defecto. `dbo.MAEDDO.KOFULIDO` |
| `bodega` | *{char(3)}* | (Ϯ) opcional | Código de bodega de la línea `dbo.MAEDDO.BOSULIDO` |
| `fechaEntrega` | *{date: YYYY-MM-DD}* | opcional | Fecha entrega pactada de la línea `dbo.MAEDDO.FEERLI` |
| `observa` | *{char(200)}* | opcional | Texto libre adicional de línea `dbo.MAEDDO.OBSERVA` |
| `cantidad1` | *{float}* | opcional| Cantidad de venta en unidad 1 `dbo.MAEDDO.CAPRCO1` Este campo permite informar explícitamente informar las cantidades cuando estas no se rigen según RTU  |
| `cantidad2` | *{float}* | opcional| Cantidad de venta en unidad 2 `dbo.MAEDDO.CAPRCO1`. Este campo permite informar explícitamente informar las cantidades cuando estas no se rigen según RTU   |


# Parámetros opcionales de la query

*   `dryRun=true` : Si este parámetro está presente, no graba el documento, sólo simula inserción y retorna el documento resultante.
    

# Campos avanzados

## Eventos `datos.eventos[]`

Los eventos de documento corresponden a información adicional (eg. una referencia a otro documento, indicación QBLI, etc.) que puede ser agregado durante o después de la grabación del documento y estar asociado al encabezado o a alguna línea de detalle.

| Campo | tipo | requerido | Descipción |
| --- | --- | --- | --- |
| `linea` | *{int}* | opcional | Número de línea al cual está referido el evento. Comienza en 1. Si se omite, o es cero, se asocia al encabezado `MEVENTO.IDRVE` |
| `codigo` | *{char}* | requerido | <br><br>Tipo de evento. Valores posibles<br><ul><li><p>801 : Orden de compra</p></li><li><p>HES : Hoja entrada servicios</p></li><li><p>QBLI : Linea de documento anterior</p></li><li><p>* : Libre (anotación libre)</p></li><li><p>PSUG-FREC: Pedido sugerido tipo FRECUENTE</p></li><li><p>PSUG-RECO: Pedido sugerido tipo RECOMENDADO</p></li><li><p>PSUG-LANZ: Pedido sugerido tipo LANZAMIENTO</p></li></ul> |
| `valor` | *{char}* | requerido | Valor del evento |
| `linea2` | *{int}* | opcional | Número de línea al incluido en la segunda referencia del evento. Comienza en 1. Si se omite, o es cero, no se ingresa segunda referencia. Corresponde al campo `MEVENTO.IDRSE` |

# Pagos asociados `datos.pagos[]`

Este campo es opcional. Permite informar un pago asociado al documento en construcción.  
Por el momento, este servicio soporta el registro de un sólo pago en la moneda del documento, el cual se asigna íntegramente al documento en construcción.  
Si se requiere de construcciones más complejas (ej. múltiples pagos, en multi moneda, asignación a distintos documentos) debe usar el servicio *inserta pagos*.

| Campo | tipo | requerido | Descipción |
| --- | --- | --- | --- |
| `tipoPago` | *{char(3)}* | siempre | <br><br>tipo de pago. Valores posibles:<br><br><ul><li><p>EF : Efectivo</p></li><li><p>CH : Cheque</p></li><li><p>TJ : Tarjeta</p></li><li><p>LT : Letra</p></li><li><p>PT : Transferencia</p></li><li><p>PA : Pagaré (eg contra entrega)</p></li></ul> |
| `monto` | *{number}* | siempre | valor nominal del documento de pago `dbo.MAEDPCE.VADP` |
| `voucher` | *{char(8)}* | requerido si `tipoPago` no es `EF` | número de documento, cheque, transacción `dbo.MAEDPCE.NUCUDP` |
| `banco` | _{char(13)} | requerido si `tipoPago` no es `EF` | institución que emite el documento de pago `dbo.MAEDPCE.EMDP` |


# Tipo de documento dinámico

En el caso de documento de traslado 'GTI', la indicación `maeedo.subtido='AUT'` lleva a que el tipo de documento se convierta automáticamente a `GDI` subtido=`GTI` si es que la bodega de origen y destino se ubican dentro de la misma sucursal. Esto permite evitar generar un documento tributario electrónico cuando la mercadería no sale de la empresa.