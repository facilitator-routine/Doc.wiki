## Alcance

Editar y eliminar rutina. Naegacion entre paginas. Tener estructura de la home (prox paso login). Cuenta regresiva. Cronometro. Refactor en modal. Refactor en estructura de componentes frontend

## Casos de uso
![cue1](https://github.com/facilitator-routine/Doc/blob/main/Images/casos-uso-e1.png)



## Backend
Los componentes principales del backend son los modelos:

Routine.js -> Modelo de la rutina con campos básicos para la poc
RoutineController -> Expone las funciones addRoutine, GetRoutine, updateRoutine, deleteRoutine
routine.js -> Exponer rutas de la rutina

Otros componentes del backend
MongoBd.js -> Conector a la base de datos Mongo

## Frontend
Generacion de paginas para Listar rutinas, home, Cronometro y cuenta regresiva

### Caso de uso Prueba de concepto.
El usuario entra a la aplicación y puede navegar entre el cronometro, la lista de rutinas creadas y la cuenta regresiva

El usuario dentro del listado de rutinas y presiona eliminar, se elimina la rutina seleccionada y se recarga la lista actualizada

El usuario dentro del listado de rutinas y presiona editar , se abre el popup con los datos de la rutina que estan guardados en la base de datos y puede editar sus campos (menos el id) y al presionar guardar, se visualiza el listado de rutinas con esta actualizada