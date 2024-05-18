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