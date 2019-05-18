# Definición escenario de calidad:

1. Fuente del estímulo: quien o que genera el estímulo. 
2. Estímulo: lo que se quiere llevar a cabo.
3. Entorno: condiciones dentro de las cuales se presenta el estímulo.
4. Artefacto: parte del sistema que recibe el estímulo.
5. Respuesta: actividad que ocurre luego de la llegada del estímulo.
6. Medida de la Respuesta: criterio para testear el requerimiento.
7. Atributo de calidad afectado: Atributo de calidad relacionado con el escenario


## 1. Escenario de flexibilidad:
1. Fuente: Usuario final
2. Estímulo: Modificaciones en el proyecto
3. Entorno: Sistema no finalizado (aun en tiempo de diseño)
4. Artefacto: Código
5. Respuesta: Cambios realizados sin excesiva dificultad y sin efectos secundarios
6. Medida de la Respuesta: Los cambios deben hacerse en el menor tiempo posible
7. Atributo de calidad afectado: flexibilidad
	
	
## 2. Escenarios de Modificabilidad:

### Escenario 1

1. Fuente: agregar o actualizar una sala
2. Estímulo: cambio de versión de las salas
3. Entorno: Explotación
4. Artefacto: Sistema
5. Respuesta: Se actualiza o crea una nueva sala
6. Medida de la Respuesta: número de salas registradas en el sistema
7. Atributo de calidad afectado: modificabilidad

### Escenario 2

1. Fuente: agregar o actualizar un espacio en el área de dibujo
2. Estímulo: nuevo usuario editando el espacio
3. Entorno: Explotación
4. Artefacto: Sistema (Zona de dibujo)
5. Respuesta: Se actualiza o inicia el dibujo de la sala
6. Medida de la Respuesta: Interacción entre usuarios
7. Atributo de calidad afectado: modificabilidad

### Escenario 3

1. Fuente: actualizar el espacio de chat de la sala
2. Estímulo: nuevo usuario entra a una sala o existe más de uno en la sala
3. Entorno: Explotación
4. Artefacto: Sistema (Zona de chat)
5. Respuesta: Se actualiza el chat para los usuarios conectados
6. Medida de la Respuesta: Interacción entre usuarios
7. Atributo de calidad afectado: modificabilidad
	
## 3. Escenario de testeabilidad
	
1. Fuente: Operaciones de pruebas
2. Estímulo: Operaciones funcionales del sistema
3. Entorno: Explotación
4. Artefacto: Pagina web y servidor
5. Respuesta: log con los cambios realizados sobre el sistema
6. Medida de la Respuesta: es posible trazar las operaciones relacionadas en el sistema
7. Atributo de calidad afectado:  testeabilidad
	
## 4. Escenario de seguridad
	
1. Fuente: Acceso a la información del sistema o intrusión 
2. Estímulo: Restringir acceso al sistema
3. Entorno: Explotación
4. Artefacto: Pagina web, servidor y base de datos
5. Respuesta: Acceso mediante clave
6. Medida de la Respuesta: número de intrusiones y acceso a datos de forma ilícita igual a 0
7. Atributo de calidad afectado: seguridad
	
	
## 5. Escenario de adaptabilidad
	
1. Fuente: Equipos de los usuarios
2. Estímulo: Acceso al sistio
3. Entorno: Explotación
4. Artefacto: Pagina web
5. Respuesta: Debe visualizarse todo el contenido desde distintos exploradores
6. Medida de la Respuesta: Debe estar probado en diferentes exploradores
7. Atributo de calidad afectado: adaptabilidad
	
## 6. Escenario de usabilidad
	
1. Fuente: Usuario
2. Estímulo: Usar el sistema
3. Entorno: Sistema finalizado y operativo
4. Artefacto: Sistema
5. Respuesta: El sistema presentará un estructura simple y fácil de utilizar
6. Medida de la Respuesta: El usuario debe aprender a utilizar el sistema en el menor tiempo posible
7. Atributo de calidad afectado: usabilidad
	
## 7. Escenario de integridad
	
1. Fuente: Usuarios no privilegiados
2. Estímulo: Intentar modificar la base de datos
3. Entorno: Sistema finalizado y operativo
4. Artefacto: Base de datos
5. Respuesta: El sistema negará dicha operación indicando el motivo
6. Medida de la Respuesta: El usuario no debe de haber podido realizar los cambios que quería efectuar
7. Atributo de calidad afectado: integridad
	
## 8. Escenario de fiabilidad
	
1. Fuente: Usuario
2. Estímulo: Realizar una operación
3. Entorno: Sistema finalizado y operativo
4. Artefacto: Sistema
5. Respuesta: El sistema realizará la operación de una manera rápida y sin fallos
6. Medida de la Respuesta: El usuario no debe abandonar el sistema debido a un largo tiempo de espera
7. Atributo de calidad afectado: fiabilidad 
	
## 9. Escenario de disponibilidad
	
1. Fuente: Interacción de los usuarios
2. Estímulo: Interacción en la página
3. Entorno: Explotación
4. Artefacto: Sistema
5. Respuesta: Visualización e interacción con el portal o denegación de servicio
6. Medida de la Respuesta: Tratar de denegar el servicio del Sistema el menor tiempo posible.
7. Atributo de calidad afectado: AT12
	
## 10. Escenario de escalabilidad
	
1. Fuente: incremento de usuarios
2. Estímulo: gran número de peticiones de logeo o de datos
3. Entorno: Explotación
4. Artefacto: Servidor central, base de datos
5. Respuesta: Se incrementa la capacidad de proceso del servidor y la base de datos
6. Medida de la Respuesta: tiempo de logeo de los usuarios, número de peticiones denegadas:0
7. Atributo de calidad afectado: Escalabilidad
