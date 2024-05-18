# DISPONIBILIDAD

#### "La disponibilidad de un sistema puede calcularse como la probabilidad de que proporcione los servicios especificados dentro de los límites requeridos en un intervalo de tiempo determinado". (Bass, Len, et al, 2012)

## Escenarios de Disponibilidad

ID | DIS002 | Versión | 1 |
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Motor de Emparejamiento | Produce una respuesta errónea | El Sistema | Operación normal |
Respuesta | Medida de la Respuesta |   |  
El sistema detecta esta falla y se envía a un log | Esto debe ocurrir el 100% de las veces |   |  

ID | DIS004 | Versión | 1 |
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Motor de Emparejamiento | Produce una respuesta errónea | El Sistema | Operación normal |
Respuesta | Medida de la Respuesta |   |  
El sistema enmascara el error y sigue funcionando con normalidad | Esto debe suceder el 100% de las veces |   |  

ID | DIS005 | Versión | 1 |
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Motor de Emparejamiento | Produce una respuesta errónea | El Sistema | Operación normal
Respuesta | Medida de la Respuesta |   |  
El sistema debe reintentar obtener una respuesta correcta por lo menos 3 veces | Esto debe suceder el 100% de las veces |   |  

## Tácticas de Disponibilidad

Votación. La votación implica comparar resultados computacionales de múltiples fuentes que deberían producir los mismos resultados y, si no lo están, decidir qué resultados usar. 

Reintentar. La táctica de reintento supone que el error que causó un error es transitorio y que volver a intentar la operación puede conducir a un éxito. Se utiliza en redes y en granjas de servidores donde los errores son esperados y comunes. Se debe establecer un límite en el número de reintentos que se intentan antes de que se declare un error permanente.

Excepciones. Una vez que se ha detectado una excepción, el sistema la manejará de alguna manera. 

Ignora el comportamiento defectuoso. Esta táctica requiere ignorar los mensajes enviados desde una fuente en particular cuando determinamos que esos mensajes son falsos. 

## Arquitectura propuesta

[Arquitectura propuesta](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Disponibilidad_ASR.jpg)
![Arquitectura propuesta](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Disponibilidad_ASR.jpg)

## Evidencias Logs

[Arquitectura propuesta](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Disponibilidad_ASR.jpg)
![Arquitectura propuesta](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Disponibilidad_ASR.jpg)

## Evidencias Pruebas

[Arquitectura propuesta](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/PruebaDispo1.jpg)
![Arquitectura propuesta](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/PruebaDispo1.jpg)

[Arquitectura propuesta](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/PruebaDispo2.jpg)
![Arquitectura propuesta](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/PruebaDispo2.jpg)
