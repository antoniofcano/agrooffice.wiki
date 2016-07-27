# Recolección

## Registro

Durante la recolección vamos a registrar todo lo que ocurra y esto es:
* Parte de Horas. El registro de la labor, empleados, horas, fecha, etc. 
* Incidencias. Gestión de la flota, combustibles y servicios.
* Entrega de producto.
  * Módulo Ticket registra el documento de entrega de la báscula, así como los rendimientos grasos y acidez.
  * Creamos Un movimiento de almacén con o sin albarán. Con esto se controla las cantidades de aceituna entregadas. En cada entrega registras un lote o no. Siendo recomendable que el lote sea el numero de ticket fisico que te entregan cada dia. Incluso escanear y adjuntar este ticket no es mala idea para mayor control.

## Almacén

Das de alta un almacén 'Cooperativa' o 'Puesto de Compra', que aun cuando es tu cliente, es allí donde tienes tu producto. Se dice que allí tienes el stock en consigna.

Partiendo de un stock de aceitunas en el almacén 'Productor', haces entregas de stock hacia 'Cooperativa' según los camiones que vas llevando allí. Obviamente indicando el lote.

## Transformación en Aceite (Fabricación)

Como cada "entrega" genera stock físico puedes generar una of donde transformas la aceituna en aceite según el rendimiento que te facilita la cooperativa. Es decir consumes el lote de aceituna y generas el del aceite.

En 'Cooperativa' realizas órdenes de fabricación que transformen tus aceitunas en aceite, según la calidad especificada (seria en la orden donde adjuntas el ticket de báscula).

1. El producto resultante de la OF se queda en tu almacén, y ha incrementado el valor de tu inventario, según la calidad del producto terminado.
2. La OF no debe imputar coste, o quizás una provisión de coste (seria rizar el rizo¿?)


## Venta

Al final del año vendes todo el aceite generado, lo entregas de forma ficticia y lo facturas según el precio que te dice la cooperativa quien ya habrá descontado sus costes, margen y demás.

3. No puedes lanzar un pedido de subcontratación a la cooperativa para la tarea de transformación, porque ellos te van a cobrar este coste indirectamente, a través de las ventas del producto.
4. La cooperativa, a medida que vende el producto, va reduciendo tu stock en el almacén 'Cooperativa'. De algún modo deben comunicar al productor los movimientos de inventario (o bien hacen un inventario periódico). Esto al productor le suponen salidas de su almacén sin venta - que deberían contabilizarse contra una cuenta de coste de venta.
5. A final de año la cooperativa lanza un pedido de compra al productor en el que se totalizan las ventas realizadas, donde el precio de venta incluye el valor del aceite + costes de la cooperativa, incluyendo coste de transformación + almacenamiento + indirectos).
6. El productor crea un pedido de venta, indicado el valor total de las ventas (se indicaria un producto de tipo 'Servicio') y emite factura a la cooperativa. Entonces anula la provisión de coste asociado a la OF del aceite.