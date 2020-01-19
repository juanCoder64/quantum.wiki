# Linea
Es una librería que facilita el uso de los sensores de color usados en el robot
## Inicialización
Al momento de incializar la librería dentro del paréntesis van 4 valores tipo `int`.
el primero es para la fotoresistencia mas cercana al centro del robot,
el segundo es para la fotoresistencia del medio del sensor,
el tercero es para la fotoresistencia al final del sensor,
el ultimo valor es para el pin que controla los leds del sensor.
## Funciones
* `CalibrarV()` Esta función guarda los valores cuando el sensor ve  verde.
* `calibrarB()` Esta función guarda los valores de cuando ve blanco y saca el promedio de verde y blanco.
* `lectura()` Es una variable que regresa un numero según la fotoresistencia que esta viendo el color blanco.
## [Librería](https://github.com/juanCoder64/quantum/tree/master/Librerias/Linea)