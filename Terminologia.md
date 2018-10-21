## Vulnerabilidad

La vulnerabilidad se define como un defecto o una debilidad dentro del activo que podría usarse para obtener acceso no autorizado a él. El compromiso exitoso de una vulnerabilidad puede generar manipulación de datos, elevación de privilegios, etc.

## Amenaza

Una amenaza representa un posible peligro para el sistema informático. Representa algo que una organización no quiere que suceda. Una explotación exitosa de la vulnerabilidad es una amenaza. Una amenaza puede ser un pirata informático malintencionado que intenta obtener acceso no autorizado a un activo.

## Exploit

Un exploit es algo que aprovecha la vulnerabilidad de un activo para provocar un comportamiento involuntario o imprevisto en un sistema de destino, que permitiría a un atacante obtener acceso a datos o información.

## Riesgo

Un riesgo se define como el impacto (daño) resultante del compromiso exitoso de un activo. Por ejemplo, una organización que ejecuta un servidor apache tomcat vulnerable representa una amenaza para una organización y el daño / pérdida que se causa al activo se define como un riesgo.

Normalmente, un riesgo puede calcularse usando la siguiente ecuación:

                            Riesgo = Amenaza * vulnerabilidades * impacto

## Activo

Un activo es cualquier dato, dispositivo u otro componente del entorno que admita actividades relacionadas con la información que deberían estar protegidas de cualquier persona además de las personas a las que se les permite ver o manipular los datos / información.


## ¿Qué es una prueba de penetración? Pentest

Una prueba de penetración es una subclase de hacking ético; comprende un conjunto de métodos y procedimientos que tienen como objetivo probar / proteger la seguridad de una organización. Las pruebas de penetración resultan útiles para encontrar vulnerabilidades en una organización y verifican si un atacante podrá explotarlas para obtener acceso no autorizado a un activo.

## Evaluaciones de vulnerabilidad versus prueba de penetración 

A menudo, una evaluación de vulnerabilidad se confunde con una prueba de penetración; sin embargo, estos términos tienen significados completamente diferentes. En una evaluación de vulnerabilidad, nuestro objetivo es descubrir todas las vulnerabilidades en un activo y documentarlas en consecuencia.

Sin embargo, en una prueba de penetración, debemos simular como un atacante para ver si realmente podemos explotar una vulnerabilidad y documentar las vulnerabilidades que fueron explotadas y las que resultaron ser falsas positivas.

## Preengagment

Antes de comenzar a hacer una prueba de penetración, hay muchas cosas que necesita discutir con los clientes. Esta es la fase en la que tanto el cliente como un representante de su compañía se sientan y discuten sobre los requisitos legales y las "reglas de compromiso".

## Rules of Engagement

Cada prueba de penetración que realice comprendería las reglas de participación, que básicamente define cómo se establecería una prueba de penetración, qué metodología se usaría, las fechas de inicio y finalización, los hitos, los objetivos de la prueba de penetración, las responsabilidades y responsabilidades, etc. Todos ellos deben ser acordados mutuamente entre el cliente y el representante antes de comenzar la prueba de penetración.

Los siguientes son requisitos importantes que están presentes en casi todas las ROE:

- Las partes deben firmar un "permiso para piratear" y un acuerdo de "confidencialidad".
- El alcance del compromiso y qué parte de la organización debe ser probada.
- La duración del proyecto incluyendo tanto la fecha de inicio como la de finalización.
- La metodología a utilizar para realizar una prueba de penetración.
- Los objetivos de una prueba de penetración.
- Las técnicas permitidas y no permitidas, ya sea que se realicen o no las pruebas de denegación de servicio.
- Los pasivos y responsabilidades, que se deciden con antelación. Como pentester, puede entrar en algo que no debería ser accesible, causando una denegación de servicio; Además, puede acceder a información confidencial como tarjetas de crédito. Por lo tanto, los pasivos deben definirse antes del compromiso.


1.- Descubrimiento. Es la primera etapa del servicio, en donde se descubren las infraestructuras TI, aplicaciones y se
definen las políticas a auditar

2. Priorización de activos: Corresponde a la etapa donde se realiza la priorización de activos de TI, según la criticidad que tienen para el negocio

3. Evaluación de Vulnerabilidades; Aquí se descubren todas las brechas de seguridad que tienen los diferentes activos de TI, esto está basado en una gran base de datos que es actualizada diariamente con las nuevas vulnerabilidades
descubiertas en el mercado

4. Reportes de Vulnerabilidades; Luego se procede a generar los diferentes formatos de reportes, donde podemos encontrar informes técnicos, ejecutivos, de riesgo según la prioridad de los activos y soluciones a cada una
de las vulnerabilidades reportadas, para que los encargados de los activos puedan generar la solución

5. Solución de Vulnerabilidades; A través del Security Operation Center, se deberá asignar ticket de remediación a cada uno de los encargados de los activos de TI o Comunicaciones, según las vulnerabilidades descubiertas en la
etapa de evaluación, o bien se puede realizar de forma automática.

6. Verificación; Finalmente se vuelve a verificar si las remediaciones fueron generadas, completando el ciclo de auditoría.


![ventas](https://github.com/pumanzor/ethical/blob/master/images/pentest1.png)

## Milestones

Antes de comenzar una prueba o test de penetración, es una buena práctica establecer hitos para que su proyecto se entregue según las fechas establecidas en las reglas de participación.

Se puede utilizar una carta GANTT o un sitio web como Basecamp que ayude a establecer hitos para realizar un seguimiento del progreso. La siguiente es una tabla que define los hitos seguidos por la fecha en que deben cumplirse.

![gantt1](https://github.com/pumanzor/ethical/blob/master/images/GanttChartAnatomyES.svg.png)

![gantt2](https://github.com/pumanzor/ethical/blob/master/images/gantt2.png)


## Pentest Metodologías

En cada prueba de penetración, la metodología y los informes son los pasos más importantes. Hablemos primero de la metodología. Existen varios tipos diferentes de metodologías de prueba de penetración que abordan cómo se debe realizar una prueba de penetración. Algunos de ellos se discuten en breve a continuación.

## OSSTMM

[OSSTMM Manual](http://www.isecom.org/mirror/OSSTMM.3.pdf)

[OSSTMM DL ](http://www.isecom.org/research/)

### Propósito

Su principal propósito es proveer de una metodología científica para examinar la organización, realizando
pruebas sobre la seguridad de adentro hacia afuera. Un segundo propósito es proveer guías para el auditor de
sistemas, destinadas a la certificación de la organización en cuanto a los requisitos del ISECOM.

El Documento provee una serie de descripciones específicas para el desarrollo de un test de seguridad operacional sobre todos los canales incluyendo aspectos físicos, humanos, telecomunicaciones, medios inalámbricos, redes de datos y cualquier otra descripción derivada de una métrica real.

### Tipos de test

Las pruebas de seguridad pueden abarcar todas las formas y tipos, que van desde la intrusión, hasta la
auditoria guiada. El OSSTMM contempla seis tipos de test.

* Blindaje o Hacking Ético.
* Doble blindaje, auditoría de Caja Negra o Pruebas de Penetración.
* De Caja Gris.
* De Doble Caja Gris.
* Test Tándem o Secuencial.
* Inverso


### Ámbito o competencia

El ámbito debe abarcar toda la seguridad operativa, y comprometerse en las diferentes áreas o canales como lo
describe el manual

![osstmm](https://github.com/pumanzor/ethical/blob/master/images/osstmm2.png)

El manual de metodología de pruebas de seguridad de código abierto (OSSTMM) básicamente incluye casi todos los pasos involucrados en una prueba de penetración. La metodología empleada para la prueba de penetración es concisa, pero es un proceso engorroso que dificulta su implementación en nuestra vida cotidiana. Las pruebas de penetración, a pesar de ser tediosas, exigen una gran cantidad de dinero de los presupuestos de la empresa para su finalización, que a menudo no son satisfechas por un gran número de organizaciones.

## NIST

NIST, por otro lado, es más completo que OSSTMM, y es algo que podría aplicar diariamente y en compromisos cortos. La imagen siguiente  indica los cuatro pasos de la metodología, a saber, planificación, descubrimiento, ataque e informe.

![NIST](https://github.com/pumanzor/ethical/blob/master/images/nist1.png)

Las pruebas comienzan con la fase de planificación, donde se decide cómo se realizará el compromiso. A esto le sigue la fase de descubrimiento, que se divide en dos partes: la primera parte incluye la recopilación de información, el escaneo de la red, la identificación del servicio y la detección del sistema operativo, y la segunda parte implica la evaluación de la vulnerabilidad.

Después de la fase de descubrimiento, viene la fase de ataque, que es el corazón de cada prueba de penetración. Si puede comprometer un objetivo y se descubre un nuevo host, en caso de que el sistema tenga doble conexión o esté conectado con múltiples interfaces, volverá al paso 2, es decir, descubrimiento, y lo repetirá hasta que no haya objetivos. izquierda. Las flechas indicadoras en la fase de bloqueo y la fase de ataque al informe.
La fase indica que planificas algo y lo informas: atacas a un objetivo e informas los resultados.
La organización también tiene una versión más detallada de la tabla analizada anteriormente, que en realidad explica más sobre la fase de ataque. Consiste en cosas tales como "obtener acceso", "aumentar los privilegios", "navegar por el sistema" e "instalar herramientas adicionales". Pasaremos a través de cada uno de estos pasos en detalle en los siguientes capítulos.