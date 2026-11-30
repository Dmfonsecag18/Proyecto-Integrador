## Mini-Pipeline ETL de Ventas E-commerce ##

1. Se reciben los datos de un establecimiento de E-commerce que contiene las xventas que se realizaron por un determinado tiempo,
   estos datos no pudieron ser procesados dentro del inventarios final que registran los siguientes problemas: tienen espacios entre si, 
   espacios cpn None, mayúsculas y minúsculas, asi como una linea separadora, se le denominan datos sucios y por tanto deben ser 
   sometidos al proceso de limpieza y depuración.

2. Se establece un bucle por medio del cual se realiza la limpieza de datos, determinando la posición de cada uno de los para facilitar
   asi el cambio en su naturaleza [str() a un float () o int ()] y la posterior operación entre ellos. Al realizar este proceso y como es 
   determinante para el informa, se lleva un conteo de los datos eliminados, se saca el promedio de ticket y calculan los indicadores requeridos

*Indicadores*

 - Registros eliminados: 5
 - Registros válidos: 7


 - Ingreso total: 5326.5€
 - Ticket promedio: 760.93€
 - Producto que generó más dinero: Laptop Pro 15
 - Ingreso generado: 3750.0€

**Interpretacion Resultados**

1. Tras el proceso de analisis de ventas se determina que la Lapton Pro 15 es el producto que jalona las ventas hacia arriba, ya que
   la venta de tres unidades de este producto eleva el precio del ticket promedio.

2. Los productos que son menos representativos a la hora de analizar las ventas son el Mouse Inalambrico y Auriculares Bluetooth,
   esto explicado por ser productos o accesorios de bajo costo. 







