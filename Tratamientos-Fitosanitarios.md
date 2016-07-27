# Tratamiento Fitosanitarios

## Analítica

El primer paso va a ser registrar las Carencias en macro y micronutrientes, con el fin de poder generar unas recomendaciones. Esto lo vamos a hacer en el módulo *Análisis*: Valor estudiado, nivel actual, nivel recomendado max, nivel recomendado min, materia activa correctora.

## Tratamiento

Lo siguiente será realizar la planificación de los tratamientos fitosanitarios y abonados. Estos van a estar relacionados con los resultados de una Analítica.

También vamos crearemos un producto para realizar la aplicación de dicho tratamiento y sus distintas variantes. Por ejemplo:
* Tratamiento de Primavera
  * Tratamiento Primavera Explotación 1: carencia 1, carencia 2
  * Tratamiento Primavera Explotación 2: carencia 2, carencia 3

Este producto será del _tipo _Almacenable, así como la _ruta de abastecimiento_ Obtener bajo pedido (Make to Order) y Fabricación.

El producto tendrá asociado una LdM (Lista de Materiales) la cual corresponderá a las recomendaciones necesarias con el fin de corregir las carencias observadas.

## Aplicación

Para la Aplicación del tratamiento fitosanitario vamos a 'fabricar' los productos correspondientes al tratamiento y que tienen asociadaslas LdM (Recomendaciones).

Cuando esto ocurre, se genera una planificación de productos necesarios y en caso de no tener stockage se crearán las peticiones de compra correspondientes y la recepción de material con sus números de lote asociados.

En el proceso de fabricación al consumir el producto consumimos los Número de Lote y genera stock del producto Tratamiento.

## Venta

Para automatizar la creación de la tarea y los pedidos de compra vamos a usar el Pedido de Venta:
* Asociada a la cuenta analítica donde imputar costes y crear la nueva tarea.
* Aplicación. La mano de obra o el servicio, producto configurado como Servicio, Obtener bajo pedido y Fabricar para que se genere la tarea de forma automática.

## Gestión de Proyecto

* Tarea en el proyecto (campaña).
* Partes de horas de los empleados.