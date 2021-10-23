
## Alcance
Refactor de entidad Routine, se suman entidades user e item. Se agrega integracion continua y test en el backend

## Casos de uso
Se mantiene la funcionalidad de los casos de uso

## Backend
Los componentes principales del backend son los modelos:

Routine.js -> Modelo de la rutina con campos básicos para la poc RoutineController -> Expone las funciones addRoutine, GetRoutine, updateRoutine, deleteRoutine routine.js -> Exponer rutas de la rutina

ItemRoutine.js -> representa un step de la rutina

User -> usuario que puede tener una cuenta y tener rutinas asociadas

Otros componentes del backend MongoBd.js -> Conector a la base de datos Mongo

## Frontend
Generacion de paginas para Listar rutinas, home, Cronometro y cuenta regresiva
