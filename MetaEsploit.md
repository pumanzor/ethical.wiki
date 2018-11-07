## MetaEsploit

Un punto importante a tener en cuenta aquí es que no nos convertiremos en expertos en pruebas de penetración en un solo día. Requiere práctica, la familiarización con el entorno laboral, la capacidad para desempeñarse en situaciones críticas y, lo que es más importante, una comprensión de cómo debemos recorrer las distintas etapas de una prueba de penetración.

### Que veremos en esta capitulo

* The phases of penetration testing
* The basics of the Metasploit framework
* The workings of Metasploit exploit and scanner modules
* Testing a target network with Metasploit
* The benefits of using databases
* Pivoting and diving deep into internal networks


***

### Preinteractions

La primera fase de una prueba de penetración, preinteracciones, implica una discusión de los factores críticos relacionados con la realización de una prueba de penetración en la organización, empresa, instituto o red de un cliente con el propio cliente. Esta fase sirve como la línea de conexión entre el probador de penetración, el cliente y sus requisitos. Las preinteracciones ayudan a un cliente a obtener suficiente conocimiento sobre lo que se realizará a través de su red / dominio o servidor.

Por lo tanto, el probador servirá aquí como un educador para el cliente. El probador de penetración también analiza el alcance de la prueba, recopila conocimientos sobre todos los dominios bajo el alcance del proyecto y cualquier requisito especial que se necesitará al realizar el análisis.

Los requisitos incluyen privilegios especiales, acceso a sistemas críticos, credenciales de red o sistema, y ​​mucho más. Los aspectos positivos esperados del proyecto también deben ser parte de la discusión con el cliente en esta fase. Como un proceso, las preinteracciones discuten algunos de los siguientes puntos clave:

#### Alcance: 

Esta sección revisa el alcance del proyecto y estima el tamaño de la proyecto. El alcance también define qué incluir para la prueba y qué excluir de la prueba. El probador también analiza los rangos de IP y los dominios bajo el alcance y el tipo de prueba (caja negra o caja blanca). En el caso de una prueba de caja blanca, el evaluador también analiza el tipo de acceso y las credenciales requeridas; El probador también crea, recopila y mantiene cuestionarios para los administradores. El cronograma y la duración de la prueba, ya sea para incluir pruebas de estrés o no, y el pago, se incluyen en el alcance. Un documento de alcance general proporciona respuestas a las siguientes preguntas:

   * ¿Cuáles son las preocupaciones de seguridad más importantes de la organización objetivo?
   * ¿Qué hosts específicos, rangos de direcciones de red o aplicaciones se deben probar?
   * ¿Qué hosts específicos, rangos de direcciones de red o aplicaciones NO se deben probar explícitamente?
   * ¿Hay terceros que posean sistemas o redes que estén dentro del alcance, y qué sistemas tienen (el permiso por escrito debe haber sido obtenido por adelantado por la organización objetivo)?
   * ¿Se realizará la prueba en un entorno de producción en vivo o en un entorno de prueba?
   * ¿La prueba de penetración incluirá las siguientes técnicas de prueba: barrido de ping de rangos de red, escaneo de puertos de hosts objetivo, escaneo de vulnerabilidades de objetivos, penetración de objetivos, manipulación a nivel de aplicación, ingeniería inversa Java / ActiveX del lado del cliente, intentos de penetración física , ¿Ingeniería social?
   * ¿La prueba de penetración incluirá pruebas internas de red? Si es así, ¿cómo se obtendrá el acceso?
   * ¿Los sistemas cliente/usuario final están incluidos en el alcance? Si es así, ¿cuántos clientes serán apalancados?
   * ¿Se permite la ingeniería social? Si es así, ¿cómo se puede usar?
   * ¿Se permiten los ataques de denegación de servicio?
   * ¿Se permiten controles/explotaciones peligrosas?

#### Objetivos: 

En esta sección, se analizan los diversos objetivos primarios y secundarios que se pretende lograr con una prueba de penetración. Las preguntas comunes relacionadas con los objetivos son las siguientes:

* ¿Cuál es el requisito empresarial para esta prueba de penetración?

* ¿Es la prueba requerida por una auditoría regulatoria o simplemente un procedimiento estándar?

* ¿Cuáles son los objetivos?
    - Mapear vulnerabilidades
    - Demostrar que existen las vulnerabilidades.
    - Probar la respuesta al incidente.
    - Explotación real de una vulnerabilidad en una red, sistema o aplicación
    - Todas las anteriores

#### Términos y definiciones de pruebas: 

Esta fase analiza terminologías básicas con el cliente y ayuda al cliente a comprender bien los términos.

#### Reglas de compromiso: 

Esta sección define el tiempo de prueba, la línea de tiempo, los permisos para atacar y las reuniones regulares para actualizar el estado de la prueba en curso. Las preguntas comunes relacionadas con las reglas de compromiso son las siguientes:

* ¿A qué hora desea que se realicen estas pruebas?
* Durante el horario comercial
*"Fuera del horario comercial
* Horas de fin de semana
* Durante una ventana de mantenimiento del sistema
* ¿Se realizarán estas pruebas en un entorno de producción?
* Si los entornos de producción no deberían verse afectados, ¿existe un entorno similar (sistemas de desarrollo o prueba) que pueda usarse para realizar la prueba de penetración?
* ¿Quién es el punto de contacto técnico?



***

### Intelligence gathering

En la etapa de recopilación de inteligencia, debe reunir la mayor cantidad de información posible sobre la red de destino. La red objetivo podría ser un sitio web, una organización o una gran empresa. El aspecto más importante es recopilar información sobre el objetivo de las redes sociales y usar Google Hacking (una forma de extraer información confidencial de Google mediante consultas específicas) para encontrar información confidencial y sensible relacionada con la organización que se va a probar. La huella de la organización mediante ataques activos y pasivos también puede ser un enfoque.

La fase de recopilación de inteligencia es uno de los aspectos más cruciales de las pruebas de penetración.
El conocimiento adquirido correctamente sobre el objetivo ayudará al probador a simular y ataques exactos, en lugar de probar todos los mecanismos de ataque posibles; también ayudará a el probador ahorra una cantidad de tiempo considerable también. Esta fase consumirá del 40 al 60 por ciento del tiempo total de las pruebas, ya que obtener acceso al objetivo depende principalmente de qué tan bien se haya marcado la huella del sistema.

Un pentester debe obtener un conocimiento adecuado sobre el objetivo al realizar una variedad de exploraciones, buscar puertos abiertos, identificar el servicio y elegir qué servicios pueden ser vulnerables y cómo utilizarlos para ingresar al sistema deseado.

Los procedimientos seguidos durante esta fase son necesarios para identificar las políticas y los mecanismos de seguridad que se implementan actualmente en la infraestructura de destino y en qué medida pueden evitarse.
Vamos a discutir esto usando un ejemplo. Considere una prueba de caja negra contra un servidor web donde el cliente desea realizar una prueba de stress de red:

Aquí, probaremos un servidor para verificar qué nivel de ancho de banda y estrés de recursos puede soportar el servidor o, en términos simples, cómo responde el servidor al ataque de Denegación de Servicio (DoS). Un ataque DoS o una prueba de esfuerzo es el nombre dado al procedimiento de envío de solicitudes o datos indefinidos a un servidor para verificar si el servidor puede manejar y responder a todas las solicitudes con éxito o bloqueos que causan un DoS. 

Un DoS también puede ocurrir si el servicio de destino es vulnerable a solicitudes o paquetes especialmente diseñados. Para lograr esto, iniciamos nuestra herramienta de prueba de estrés en la red y lanzamos un ataque hacia un sitio web objetivo. Sin embargo, después de unos segundos de lanzar el ataque, vemos que el servidor no responde a nuestro navegador y el sitio no se abre. Además, aparece una página que dice que el sitio web está actualmente fuera de línea. Entonces, ¿qué significa esto? ¿Sacamos con éxito el servidor web que queríamos? No En realidad, es un signo de un mecanismo de protección establecido por el administrador del servidor que detectó nuestra intención malintencionada de desarmar el servidor y, por lo tanto, resultó en la prohibición de nuestra dirección IP. Por lo tanto, debemos recopilar información correcta e identificar varios servicios de seguridad en el destino antes de lanzar un ataque

Un mejor enfoque es probar el servidor web desde un rango de IP diferente. Tal vez mantener dos o tres servidores privados virtuales diferentes para la prueba sea el enfoque correcto. Además, se aconseja que pruebe todos los vectores de ataque en un entorno virtual antes de lanzar estos vectores de ataque en los objetivos reales. 

La validación adecuada de los vectores de ataque es obligatoria porque si no validamos los vectores de ataque antes del ataque, puede bloquear el servicio en el objetivo, lo que no es favorable en absoluto. Las pruebas de estrés de red deben realizarse hacia el final del ataque o en una ventana de mantenimiento. Además, siempre es útil pedir al cliente las direcciones IP de la lista blanca, que se utilizan para las pruebas.

Ahora, veamos el segundo ejemplo. Considere una prueba de caja negra contra un servidor Windows 2012. Al escanear el servidor de destino, encontramos que el puerto 80 y el puerto 8080 están abiertos. En el puerto 80, vemos que se está ejecutando la última versión de Internet Information Services (IIS), mientras que en el puerto 8080, descubrimos que la versión vulnerable del servidor Proxy squid se está ejecutando, que es propensa a la falla de ejecución remota de código.

Sin embargo, cuando intentamos explotar esta versión vulnerable de Squid, la vulnerabilidad falla. La situación es un escenario típico donde el firewall bloquea el tráfico entrante malicioso.

En este caso, simplemente podemos cambiar nuestro enfoque de conexión desde el servidor, que establecerá una conexión desde el destino a nuestro sistema, en lugar de que nosotros nos conectemos directamente al servidor. El cambio puede resultar más exitoso, ya que los cortafuegos se configuran comúnmente para inspeccionar el tráfico de ingreso en lugar del tráfico de egreso.

Como proceso, esta fase se puede dividir en los siguientes puntos clave:

* Selección de objetivo: seleccionar los objetivos a atacar, identificar los objetivos del ataque y la hora del ataque.

* Recopilación encubierta: implica la recopilación de datos del sitio físico, el equipo en uso y el buceo en basureros. Esta fase es solo una parte de las pruebas de caja blanca en el lugar.

* Footprinting: Consiste en escaneos activos o pasivos para identificar varios tecnologías y software implementados en el destino, que incluye escaneo de puertos, banner grabbing y así sucesivamente.

* Identificación de mecanismos de protección: Esto implica la identificación de firewalls, sistemas de filtrado, protecciones basadas en host y en la red, etc.

### Threat modeling

El modelado de amenazas ayuda a realizar una prueba de penetración integral. Esta fase se centra en modelar las amenazas verdaderas, su efecto y su categorización en función del impacto que pueden causar. En función del análisis realizado durante la fase de recopilación de inteligencia, podemos modelar los mejores vectores de ataque posibles. El modelado de amenazas se aplica al análisis de activos empresariales, análisis de procesos, análisis de amenazas y análisis de capacidad de amenazas. Esta fase responde al siguiente conjunto de preguntas:

* ¿Cómo podemos atacar una red en particular?
* ¿A qué secciones críticas necesitamos acceder?
* ¿Qué enfoque es el más adecuado para el ataque?
* ¿Cuáles son las amenazas mejor calificadas?

El modelado de amenazas ayudarán a un pentester a realizar el siguiente conjunto de operaciones:

* Reúna documentación relevante sobre amenazas de alto nivel.
* Identificar los activos de una organización sobre una base categórica
* Identificar y categorizar riesgos.
* Mapeo de amenazas a los activos de una corporación.

Esta fase ayudara a definir los activos de mayor prioridad con riesgos que pueden influir en estos activos.

Considere una prueba de caja negra contra el sitio web de una empresa. Aquí, la información sobre los clientes de la compañía es el principal activo. También es posible que en una base de datos diferente en el mismo backend, los registros de transacciones también se almacenen. En este caso, un atacante puede usar la amenaza de una inyección de SQL para pasar a la base de datos de registros de transacciones. Por lo tanto, los registros de transacciones son el activo secundario. Teniendo en cuenta los impactos, podemos mapear el riesgo del ataque de inyección SQL a los activos.

Los escáneres de vulnerabilidad como Nexpose y la versión Pro de Metasploit pueden ayudar a modelar amenazas de manera precisa y rápida mediante el uso del enfoque automatizado. Por lo tanto, puede resultar útil al realizar pruebas exhaustivas.

### Vulnerability analisis

El análisis de vulnerabilidad es el proceso de descubrir fallas en un sistema o una aplicación. Estas fallas pueden variar de un servidor a las aplicaciones web, de un diseño de aplicaciones inseguro a servicios de bases de datos vulnerables y de un servidor basado en VOIP a servicios basados en SCADA. Esta fase contiene tres mecanismos diferentes, que son pruebas, validación e investigación. Las pruebas consisten en pruebas activas y pasivas. La validación consiste en eliminar los falsos positivos y confirmar la existencia de vulnerabilidades mediante validaciones manuales.

La investigación se refiere a verificar una vulnerabilidad que se encuentra y desencadenarla para demostrar su presencia.

### Exploitation

La fase de explotación implica aprovechar las vulnerabilidades descubiertas previamente. Esta etapa es la fase de ataque real. En esta fase, un pentester activa explotaciones en las vulnerabilidades de destino de un sistema para obtener acceso.

La fase posterior a la explotación es la última fase de la explotación. Esta etapa cubre varias tareas que podemos realizar en un sistema explotado, como elevar privilegios, cargar/descargar archivos, hacer pivotes, etc.

### Reporting

La creación de un informe formal de toda la prueba de penetración es la última fase que se lleva a cabo mientras se realiza una prueba de penetración. La identificación de vulnerabilidades clave, la creación de tablas y gráficos, las recomendaciones y las correcciones propuestas son una parte vital del informe de la prueba de penetración.