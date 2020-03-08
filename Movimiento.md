# Movimiento
es una librería hecha para mover el robot fácilmente y con control PID
## Inicialización
para iniciar la librería debemos poner tres valores `Kp, Ki, Kd` los cuales son la ganancia necesitamos de cada valor de P I D
 `Movimiento(float KP,float KI, float KD);`
## Funciones
* `muevete(ANGULO, VELOCIDAD, ORIENTACIÓN);` hace que el robot se mueva hacia el grado que queramos
* `rota(ORIENTACIÓN);` Orienta el robot hacia el grado 0 del magnetómetro
* `recio();` frena todos los motores