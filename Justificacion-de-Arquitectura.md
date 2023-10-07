A continuación hacemos un desglose de cada vista que planteamos con su respectiva justificación, teniendo en cuenta:

Estilo   
Tácticas   
Patrones   

## [Vista: Funcional](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/Vista-de-Componentes)

La vista funcional es la piedra angular de la documentación de arquitectura. La vista funcional describe los elementos funcionales del sistema en tiempo de ejecución y sus responsabilidades, interfaces y principales interacciones. El modelo nos da la posibilidad de pensar en la mejor manera de resolver escenarios de disponibilidad, escalabilidad y modificabilidad, que son los ASR seleccionados.

## Estilos

### Estilo Capas (Tiers)
La arquitectura en capas consta en dividir la aplicación en capas, con la intención de que cada capa tenga un rol muy definido, como en la presente propuesta, una capa de presentación (FrontEnd), una capa de reglas de negocio (Backend) y una capa de persistencia. La separación de la aplicación en capas busca cumplir con el principio de separación de preocupaciones, de tal forma que cada capa se encargue una tarea muy definida. Además, es fácil de mantener, debido a que cada capa hace una tarea muy específica, es fácil detectar el origen de un bug para corregirlo, o simplemente se puede identificar donde se debe aplicar un cambio. También ofrece seguridad, la separación de capas permite el aislamiento de los servidores en subredes diferentes, lo que hace más difícil realizar ataques.

### Estilo Microservicios
La arquitectura de microservicios es un método de desarrollo de aplicaciones software que funciona como un conjunto de pequeños servicios que se ejecutan de manera independiente y autónoma, proporcionando una funcionalidad de negocio completa. En ella, cada microservicio es un código que puede estar en un lenguaje de programación diferente, y que desempeña una función específica. Los microservicios se comunican entre sí a través de APIs, y cuentan con sistemas de almacenamiento propios, lo que evita la sobrecarga y caída de la aplicación.
**Los microservicios elegidos para la aplicación son: Empresas, Candidatos, Perfiles, Proceso de Selección, Motor de Emparejamiento, Pruebas Técnicas, pruebas Psicológicas y de Idioma.**

## Tácticas
### Táctica Disponibilidad: Votación por Replicación   
La realización más común de esta táctica se conoce como triple redundancia modular (TMR), que emplea tres componentes que hacen lo mismo, cada uno de los cuales recibe entradas idénticas, y envía su salida a la lógica de votación, utilizada para detectar cualquier incoherencia entre los tres estados de salida. Ante una incoherencia, el votante informa de un fallo. También debe decidir qué salida utilizar. Puede la regla de la mayoría, o elegir una media calculada de los resultados dispares. Esta táctica depende en gran medida de la lógica de la votación, que suele ser simple, rigurosamente revisada y probada para que la probabilidad de error sea baja.
- La replicación es la forma más sencilla de votación; en este caso, los componentes son clones exactos unos de otros.
Tener múltiples copias de componentes idénticos puede ser eficaz para protegerse contra fallos aleatorios del hardware, pero no puede proteger contra errores de diseño o implementación, en el hardware o en el software, porque no hay forma de evitarlos.   
Esta táctica es aplicable al motor de emparejamiento, ya que la respuesta de este proceso es muy importante se quieren evitar errores y si ocurren poder enmascararlos e informarlos.

### Táctica Disponibilidad: Tratamiento de Excepciones
Una vez detectada una excepción, el sistema debe manejarla de alguna manera. Lo más fácil que puede hacer es simplemente bloquearse, pero, por supuesto, eso es una idea terrible desde el punto de vista de la disponibilidad, la usabilidad, la posibilidad de realizar pruebas y el simple sentido común. Hay posibilidades mucho más productivas. El mecanismo empleado para la gestión de excepciones depende en gran medida del entorno de programación empleado, desde simples códigos de retorno de función (códigos de error) hasta el uso de clases de excepción que contienen información útil en caso de fallo, como el nombre de la excepción lanzada, el origen de la excepción y la causa de la excepción lanzada. El software puede utilizar esta información para enmascarar el fallo, normalmente corrigiendo la causa de la excepción y reintentando la operación.
Esta táctica se utiliza con el código que utiliza un objeto futuro que espera la respuesta de uno de los motores de emparejamiento-

### Táctica Disponibilidad: Reintentar
La táctica de reintento asume que el fallo que causó el fallo es transitorio y que reintentar la operación puede llevar al éxito. Esta táctica se utiliza en redes y en granjas de servidores donde los fallos son esperados y habituales. Debe haber un límite en el número de reintentos que se intentan antes de que se declare un fallo permanente. Esta táctica se utiliza cuando se intenta 3 veces obtener una respuesta correcta del motor de emparejamiento.

### Táctica de Modificabilidad: Reducir el tamaño de un módulo (Dividir el modulo)
Si el módulo que se está modificando incluye una gran cantidad de capacidades, los costes de modificación serán probablemente elevados. Refinar el módulo en varios módulos más pequeños debería reducir el coste medio de futuras modificaciones. Esta táctica se cumple de dos maneras: con la división por capas(tiers) y por supuesto con la división en microservicios.

### Táctica de Modificabilidad: Aumentar la cohesión (Aumentar la coherencia semántica)
Varias tácticas implican trasladar responsabilidades de un módulo a otro. El objetivo de trasladar una responsabilidad de un módulo a otro es reducir la probabilidad de que los efectos secundarios de un cambio afecten a otras responsabilidades del módulo original.   

Si las responsabilidades A y B de un módulo no sirven para lo mismo deben colocarse en módulos diferentes. Esto puede implicar la creación de un nuevo módulo o trasladar una responsabilidad a un módulo existente. Un método para identificar las responsabilidades que deben trasladarse consiste en formular hipótesis sobre los cambios probables que afectan a un módulo. Si algunas responsabilidades no se ven afectadas por estos cambios, es probable que deban eliminarse de este modulo.

Esta táctica también es aplicada cuando dividimos la app en microservicios, cada microservicio va tener responsabilidades que esten relacionadas entre si.

### Táctica de Modificabilidad: Reducir el acoplamiento (Encapsular)
La encapsulación introduce una interfaz explícita en un módulo. Esta interfaz incluye una interfaz de programación de aplicaciones (API) y sus responsabilidades asociadas, como "realizar una transformación sintáctica de un parámetro de entrada a una representación interna". Quizás la táctica de modificabilidad más común, la encapsulación reduce la probabilidad de que un cambio en un módulo se propague a otros módulos.
Los puntos fuertes del acoplamiento que antes iban al módulo ahora van a la interfaz del módulo. Sin embargo, estos puntos fuertes se reducen porque la interfaz limita las formas en que las responsabilidades externas pueden interactuar con el módulo.   
Esta táctica también es aplicada por los microservicios al ofrecer un api para comunicarse con el mundo exterior.

### Táctica de Modificabilidad: Reducir el acoplamiento (Utilice un intermediario para romper una dependencia)
Utilizar un intermediario rompe una dependencia. Dada una dependencia entre la responsabilidad A y
responsabilidad B (por ejemplo, para llevar a cabo A primero hay que llevar a cabo B), la dependencia puede romperse utilizando un intermediario.
El tipo de intermediario depende del tipo de dependencia. Por ejemplo, un intermediario de publicación-suscripción eliminará el conocimiento del productor de datos de sus consumidores. Lo mismo ocurre con un repositorio de datos compartido, que separa a los lectores de un dato de los escritores de ese dato. En una arquitectura orientada a servicios, en la que los servicios se descubren entre sí mediante búsquedas dinámicas, el servicio de directorio es un elemento clave.   
Esta táctica la utilice entre los microservicios "Pruebas técnicas" y "Pruebas psicológicas y de Idiomas " que son productores de mensajes para el microservicio "Candidatos" que los consume por medio de una cola.


Use an intermediary breaks a dependency. Given a dependency between responsibility A and
responsibility B (for example, carrying out A first requires carrying out B), the dependency can be
broken by using an intermediary. The type of intermediary depends on the type of dependency. For
example, a publish-subscribe intermediary will remove the data producer’s knowledge of its
consumers. So will a shared data repository, which separates readers of a piece of data from writers
of that data. In a service-oriented architecture in which services discover each other by dynamic
lookup, the directory service is an intermediary

Use an intermediary breaks a dependency. Given a dependency between responsibility A and
responsibility B (for example, carrying out A first requires carrying out B), the dependency can be
broken by using an intermediary. The type of intermediary depends on the type of dependency. For
example, a publish-subscribe intermediary will remove the data producer’s knowledge of its
consumers. So will a shared data repository, which separates readers of a piece of data from writers
of that data. In a service-oriented architecture in which services discover each other by dynamic
lookup, the directory service is an intermediary

- Aumentar la coherencia semántica. Si las responsabilidades A y B de un módulo no sirven para lo mismo
deben colocarse en módulos diferentes. Esto puede implicar la creación de un nuevo módulo o
trasladar una responsabilidad a un módulo existente. Un método para identificar las responsabilidades
que deben trasladarse consiste en formular hipótesis sobre los cambios probables que afectan a un módulo. Si algunas responsabilidades no
Si algunas responsabilidades no se ven afectadas por estos cambios, es probable que deban eliminarse.
Reducir el acoplamiento
Ahora pasamos a las tácticas que reducen el acoplamiento entre módulos.
- Encapsular. La encapsulación introduce una interfaz explícita en un módulo. Esta interfaz incluye una
interfaz de programación de aplicaciones (API) y sus responsabilidades asociadas, como "realizar una
transformación sintáctica de un parámetro de entrada a una representación interna". Quizás la táctica de
táctica de modificabilidad más común, la encapsulación reduce la probabilidad de que un cambio en un módulo se propague a otros módulos.
se propague a otros módulos. Los puntos fuertes del acoplamiento que antes iban al módulo ahora van a
la interfaz del módulo. Sin embargo, estos puntos fuertes se reducen porque la interfaz limita las formas en que las responsabilidades externas pueden interactuar con el módulo.
formas en que las responsabilidades externas pueden interactuar con el módulo (quizás a través de una


Detectar los ataques: Verificar la integridad de los mensajes que se envían a cada microservicio, el uso del HASH de sha256, en las propiedades del mensaje, para identificar que no ha cambiado y que se trata del mismo mensaje sin alteraciones y así determinar que los datos que se envían permitirán o no guardarse o actualizarse en la base de datos. En el diagrama tenemos los componentes Pruebas, Empresas, Entrevistas y Desempeño, cada uno de los cuales internamente implementan los componentes Token y Validacion, encargados de verificar la integridad de los mensajes recibidos.

Resistir al ataque: El uso del componente Autenticador me permite verificar que el actor(persona o sistema) es quien dice ser, donde se envía una palabra clave para que el la reenvié a la API Gateway de nuevo y este valide la solicitud, el uso del componente de Autorizacion dentro de mi API Gateway me permite dar accesos a los usuarios autenticados y obtener el token de seguridad de cada microservicio que solicite la petición.

Módulo dividido: La división de las funcionalidades en varios módulos cohesivos reduce el costo promedio de los cambios futuros y facilita el entendimiento del problema, por ejemplo, separar en módulos las funcionalidades de adicionar o cambiar nuevos algoritmos de analítica de emparejamiento de candidatos vs motor de búsqueda de candidatos. Esta división en módulos cohesivos lo vemos reflejado en MotorEmparejamiento y MotorBusqueda.

Restringir dependencias: Queremos garantizar que la información que se desea modificar sea gestionada solo por los usuarios del sistema autorizados, antes siquiera de ejecutar la lógica de negocio que procesa la solicitud del usuario. Esto lo vemos reflejado en los compontes Pruebas, Empresas, Entrevistas y EvaluacionCandidatos, estos internamente tienen los componentes Token (Generar token, Validar token) y Validacion (validar hash que genera autorizador).

[Patrones](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/justificacion_arquitectura#patrones)
API Gateway: Nos permite aislar la conexión directa del cliente a los microservicios de la aplicación, logrando tener un control de orquestación y asegurando políticas de seguridad de los componentes antes de enviar toda la transacción. En el diagrama el componente API Gateway cumple esta función, junto con los componentes internos Orquestador, Validador, Autenticador y Autorizador.

Intermediario o Broker: Utilizaremos el patrón intermediario o Broker para la comunicación asincronica con el componente de Pruebas. Esto desacoplara el componente Pruebas y le permitirá escalar con más facilidad, al tiempo que mejora la disponibilidad del sistema y reduce la complejidad del desarrollo. El Broker es el responsable de coordinar la comunicación (reenviar solicitudes & transmitir resultados o excepciones) entre el componente Pruebas y los componentes que se quieran comunicar con el.

[Vista: Despliegue](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/justificacion_arquitectura#vista-despliegue)
[Modelo despliegue](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/vista_de_despliegue)

[Estilo: N-Niveles, Componente Conector y Asignación](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/justificacion_arquitectura#estilo-n-niveles-componente-conector-y-asignaci%C3%B3n)
[Tácticas:](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/justificacion_arquitectura#t%C3%A1cticas-1)
Incremento de recursos: Buscamos incrementar la capacidad de procesamiento de la infraestructura cuando se requiera mediante el uso de hilos que nos permitan trabajar en paralelo, esta táctica es importante para favorecer el procesamiento de pruebas de aspirantes.

Reducir el tamaño de los módulos: Buscamos hacer componentes más pequeños con el fin de la modificar los componentes ya existentes, esto favorece el agregar o modificar pruebas y nuevos algoritmos.

[Patrones:](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/justificacion_arquitectura#patrones-1)
Alta cohesión: Buscamos que cada componente tenga una única responsabilidad para que un cambio en su lógica no afecte los demás componentes.

Bajo acoplamiento: Mediante el uso del bróker buscamos tener comunicación asíncrona dentro del proceso esto ayuda a un bajo acoplamiento.

Única responsabilidad: Cada componente se encarga de una sola parte de la funcionalidad del software.

Fachada: Nos permite mediante un Api Gateway administrar el acceso a los microservicios del negocio.

Subcriptor-Publicador: Para el microservicio Pruebas se escogió el patrón Publicador/Suscriptor, es un tipo de comunicación asíncrono y escalable que separa los microservicios que producen mensajes de los servicios que los procesan. En este caso El microservicio Pruebas va a recibir mensajes que procesara y luego publicara su respuesta. Los mensajes que recibe incluyen la respuesta a una pregunta de un examen en ejecución, la solicitud de comenzar una prueba y otras. Los mensajes que publica incluyen la respuesta de cierto nivel de complejidad seleccionada, el resultado de un examen entre otras.

[Vista: Información](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/justificacion_arquitectura#vista-informaci%C3%B3n)
[Modelo de información](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/vista_de_informacion)

[Estilo: N-Niveles](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/justificacion_arquitectura#estilo-n-niveles)
[Patrones:](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/justificacion_arquitectura#patrones-2)
[Patrón 1: Cohesión](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/justificacion_arquitectura#patr%C3%B3n-1-cohesi%C3%B3n)
En un sistema altamente cohesionado, las funciones relacionadas se agrupan, lo que da lugar a diseños más sencillos y menos propensos a errores. Un sistema diseñado e implementado de forma coherente es mucho más fácil de construir, probar, operar y evolucionar que uno con muchas incoherencias accidentales.

[Patrón 2: Acoplamiento](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/justificacion_arquitectura#patr%C3%B3n-2-acoplamiento)
Los sistemas poco acoplados suelen ser más fáciles de construir, mantener y mejorar, pero pueden perder eficacia en comparación con un enfoque monolítico.

[Patrón 3: Consistencia](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/justificacion_arquitectura#patr%C3%B3n-3-consistencia)
Un sistema diseñado e implantado consistentemente es mucho más fácil de construir, probar, operar que uno con mucha inconsistencia accidental.

[Patrón 4: Única Responsabilidad](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/justificacion_arquitectura#patr%C3%B3n-4-%C3%BAnica-responsabilidad)
Una alta separación da lugar a un sistema más fácil de construir, mantener y mejorar, pero puede afectar negativamente al rendimiento y la escalabilidad en comparación con un enfoque monolítico.

[Patrón 5: Simplicidad](https://github.com/MISW-4501-PROYECTO-FINAL-I/ProyectoFinal/wiki/justificacion_arquitectura#patr%C3%B3n-5-simplicidad)
La complejidad hace que los sistemas sean difíciles y caros de construir, comprender, operar y evolucionar, pero un enfoque simplista puede no cumplir los requisitos de un sistema sofisticado.