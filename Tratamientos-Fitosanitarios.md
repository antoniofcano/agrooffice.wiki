# Tratamiento Fitosanitarios

## Analítica

## Tratamiento

## Aplicación

Tratamiento fito


Análisis
    Carencias y recomendaciones

        Valor estudiado, nivel actual, nivel recomendado max, nivel recomendado min, materia activa correctora 

    Link con MRP
         Creamos un producto por ejemplo tratamientos-campaña-20015. 
         Por cada análisis una variante de este producto con los atributos de las carencias a corregir. 
         Crear recomendación de tratamiento (LdM) a partir de la variante.


Tratamiento
    Asociar tratamiento con un análisis
    Asociar tratamiento con un Producto/Variante. Desde aquí se podrá acceder a la LdM, Ordenes de Producción, Movimientos de Almacén y Trazabilidad.
    Sigfito

Fabricación/Aplicación del tratamiento
    Enlaza con project creando una tarea para poder registrar las horas de trabajo
    Consume LdM y los transforma en el producto de la variante asociada en el análisis.
    Planificación de pedidos, calcular stock necesario y si falta crea un órdenes de compra.

Almacen
Trazabilidad de productos/herramientas comprados en el momento del albarán de compra/recepción
Productos fitosanitarios
Trazabilidad número de serie.
Marcar en la definición de producto.
Al realizar el albarán: crear o asignar número de serie (nº de lote)
Añadir a la definición del número de lote los datos que le corresponden.
Activar en usuario configuración técnica y en las opciones permitir Gestionar números de serie logísticos 
Implantación

OpenERP ha de registrar:
Tarea en el proyecto (campaña).
Partes de horas de los empleados.
Compra y abastecimiento de los productos asociados al proyecto.
En un principio con el fin de automatizar la creación de la tarea y los pedidos de compra vamos a usar el Pedido de Venta:
Asociada a la cuenta analítica donde imputar costes y crear la nueva tarea.
Lineas de producto
Productos fitosanitarios. Los distintos productos que se van a utilizar en el tratamiento. Estos han de estar configurados como Consumible, Obtener bajo pedido y Comprar.
Aplicación. La mano de obra o el servicio, producto configurado como Servicio, Obtener bajo pedido y Fabricar para que se genere la tarea de forma automática.

Falta por concretar la Trazabilidad o Libro de Campo, en un principio se ha estado probando a reutilizar el combo mrp+mrp_jit. No termina de ajustar a la norma.

Pasos a seguir:
Implementar el objeto: Explotación.
Registrará los datos de sigpac, catastro y cultivo.
Se utilizará para crear y mantener los contratos o cuentas analíticas y se utilizará como punto de acceso a las tareas de los proyectos.
Objeto: Tratamiento.
Registra los datos: de la plaga, observaciones, productos, dosis y mano de obra.
Se utilizará como si una venta fuera: ha de generar el abastecimiento de los productos a usar (compra y entrada), creación de la tarea en el proyecto.
Informe: El libro de campo, relación de tarea/abastecimiento/explotación/tratamiento
