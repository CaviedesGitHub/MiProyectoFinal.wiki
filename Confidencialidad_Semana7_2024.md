# CONFIDENCIALIDAD

#### "Medida de la habilidad de un sistema para proteger los datos y la información de accesos no autorizados, mientras que garantiza el acceso a la misma por parte de personas y sistemas autorizados para ello". 

## Escenarios de Confidencialidad

ID | CON001 | Versión | 1 |
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Persona | Ver el listado de puestos registrados en la plataforma ABC Jobs | Sistema | Bajo Ataque |
Respuesta | Medida de la Respuesta |   |  
Se bloquea el acceso no autorizado y se registra en un log de eventos | Esto debe ocurrir el 100% de las veces. |

ID | CON003 | Versión | 1 |
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Persona | Ver el listado de entrevistas de la plataforma ABC Jobs | Sistema | Bajo Ataque |
Respuesta | Medida de la Respuesta |   |  
Se bloquea el acceso no autorizado y se registra en un log de eventos | Esto debe ocurrir el 100% de las veces. |

ID | CON004 | Versión | 1 |
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Persona | Ver el listado de pruebas de la plataforma ABC Jobs | Sistema | Bajo Ataque |
Respuesta | Medida de la Respuesta |   |  
Se bloquea el acceso no autorizado y se registra en un log de eventos | Esto debe ocurrir el 100% de las veces. |

ID | CON005 | Versión | 1 |
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Candidato | Ver el listado de candidatos de la plataforma ABC Jobs | Sistema | Bajo Ataque |
Respuesta | Medida de la Respuesta |   |  
Se bloquea el acceso no autorizado y se registra en un log de eventos | Esto debe ocurrir el 100% de las veces. |

## Tácticas de Confidencialidad

Votación. La votación implica comparar resultados computacionales de múltiples fuentes que deberían producir los mismos resultados y, si no lo están, decidir qué resultados usar. 

Reintentar. La táctica de reintento supone que el error que causó un error es transitorio y que volver a intentar la operación puede conducir a un éxito. Se utiliza en redes y en granjas de servidores donde los errores son esperados y comunes. Se debe establecer un límite en el número de reintentos que se intentan antes de que se declare un error permanente.

Excepciones. Una vez que se ha detectado una excepción, el sistema la manejará de alguna manera. 

Ignora el comportamiento defectuoso. Esta táctica requiere ignorar los mensajes enviados desde una fuente en particular cuando determinamos que esos mensajes son falsos. 

## Arquitectura propuesta

[Arquitectura propuesta](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Disponibilidad_ASR.jpg)
![Arquitectura propuesta](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Disponibilidad_ASR.jpg)

## Evidencias Logs

[Evidencias Logs](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Disponibilidad_ASR.jpg)
![Evidencias Logs](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Disponibilidad_ASR.jpg)

## Evidencias Pruebas

[Evidencias Pruebas1](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/PruebaDispo1.png)
![Evidencias Pruebas1](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/PruebaDispo1.png)

[Evidencias Pruebas2](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/PruebaDispo2.png)
![Evidencias Pruebas2](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/PruebaDispo2.png)
