## Objetivo acordado con el docente:
Script pre-cargado de rutinas + Crear rutina

## Casos de uso
![cue0](https://github.com/facilitator-routine/Doc/blob/main/Images/casos-uso-E0.png)

## Diagrama de arquitectura
![arq](https://github.com/facilitator-routine/Doc/blob/main/Images/arquitectura.png)
## Backend
Los componentes principales del backend son los modelos:<br /> 
<br />
Routine.js -> Modelo de la rutina con campos básicos para la poc<br /> 
RoutineController -> Expone las funciones addRoutine y GetRoutine<br /> 
routine.js -> Exponer rutas de la rutina<br /> 
<br />
Otros componentes del backend<br /> 
MongoBd.js -> Conector a la base de datos Mongo<br /> 

## Frontend
### Jerarquia de componentes React
*RoutineLayout<br />
** Loading<br />
** Header<br />
** AddButton <br />
** MyModal <br />
*** Form <br />
** ListRoutines <br />
Los componentes principales del frontend son:

## Caso de uso Prueba de concepto
El usuario entra a la aplicación y ve un listado de rutinas<br />
El usuario presiona Agregar y crear una nueva rutina que se agrega al listado<br />