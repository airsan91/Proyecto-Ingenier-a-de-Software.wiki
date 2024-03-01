### IDENTIFICACION
--------
|Campo|Información|
|-----|-----|
|Autor|Erick Trujillo|
|Nombre| Resumen de transacciones|
|Descripción| El cliente en el momento de acceder al sistema puede visualizar un resumen de todas las transacciones realizadas con su tarjeta de crédito.|
|Datos Entrada| N/A
|Datos Salida| fecha, descripción de transacción(elemento comprado), monto, establecimiento|
|Actor| Cliente|
|Requerimiento<br>base| RQ01|
|Precondiciones| iniciar sesión en el sistema|
|Postcondiciones| N/A|
|Mockup| N/A|

## FLUJO
|Actor|Sistema|
|----|-----|
|1.Inicia sesión en su cuenta.|
|2. Realizar alguna compra en un establecimiento|
||3. Muestra el resumen de transacciones incluyendo datos como la fecha, descripción de transacción(elemento comprado), monto, establecimiento.|

## Excepciones
-------
|Paso|Solución|
|----|---|
|3.Si el cliente no tiene transacciones registradas| Mostrar un mensaje indicando que no hay transacciones disponibles.