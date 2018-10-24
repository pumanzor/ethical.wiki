# General

Esta sección define las actividades de recopilación de inteligencia de una prueba de penetración. El propósito de este documento es proporcionar un estándar diseñado específicamente para el reconocimiento del pentester contra un objetivo (generalmente corporativo, militar o relacionado). El documento detalla el proceso de pensamiento y los objetivos del reconocimiento pentesting, y cuando se usa correctamente, nos ayuda a producir un plan altamente estratégico para atacar un objetivo.

## Background

Los niveles son un concepto importante para este documento y para el pentesting en su conjunto. La definición de niveles nos permite aclarar los resultados esperados y las actividades dentro de ciertas restricciones del mundo real, como el tiempo, el esfuerzo, el acceso a la información, etc.

Los niveles de recopilación de inteligencia se dividen actualmente en tres categorías, y se da un ejemplo típico para cada una. Estos deben guiar la adición de técnicas en el documento a continuación. Por ejemplo, una actividad intensiva, como crear un perfil de Facebook y analizar la red social del objetivo, es apropiada en casos más avanzados y debe etiquetarse con el nivel adecuado. Vea el mapa mental a continuación para ver ejemplos.

## Recopilación de información de nivel 1

Principalmente es un proceso de recopilación de información a nivel de botón de clic. Este nivel de información se puede obtener casi completamente mediante herramientas automatizadas. Nessus ,Acunetix son las herramientas mas utilizadas por ejemplo para pentesting WEB.

## Recopilación de información de nivel 2 (mejores practicas)

Este nivel se puede crear utilizando herramientas automatizadas desde el nivel 1 y algunos análisis manuales teniendo de partida una buena comprensión del negocio, incluida información como ubicación física, relaciones comerciales, organigrama, etc.

## Recopilación de información de nivel 3 (avanzado)

Pentest más avanzado, Redteam, de alcance completo. Toda la información del nivel 1 y el nivel 2 junto con una gran cantidad de análisis manual. Incluye un análisis exhaustivo, comprensión profunda de las relaciones comerciales, probablemente una gran cantidad de horas para lograr la recopilación y la correlación.

Un esfuerzo de recopilación de información de nivel 3 sería apropiado para analizar y atacar a un segmento de la red del Ejército en un país extranjero para encontrar las debilidades que podrían ser explotadas por un ciudadano externo o foráneo.

## Reconocimiento y recopilacion de información

Intelligence Gathering realiza un reconocimiento contra un objetivo para recopilar la mayor cantidad de información posible para ser utilizada al penetrar en el objetivo durante las fases de evaluación de vulnerabilidad y explotación. Cuanta más información pueda recopilar durante esta fase, más vectores de ataque podrá utilizar en el futuro.

La inteligencia de fuente abierta (OSINT) es una forma de gestión de recopilación de inteligencia que implica encontrar, seleccionar y adquirir información de fuentes disponibles públicamente y analizarla para producir inteligencia accionable.

## Por que hacerlo

Realizamos la recopilacion via fuentes abiertas para determinar varios puntos de entrada en una organización. Estos puntos de entrada pueden ser físicos, electrónicos y / o humanos. Muchas compañías no toman en cuenta qué información sobre ellos mismos colocan en público y cómo un atacante determinado puede utilizar esta información. Además, muchos empleados no toman en cuenta qué información colocan sobre ellos mismos en público y cómo se puede usar esa información para atacarlos a ellos o a sus empleadores.

## Que no es

OSINT puede no ser preciso u oportuno. Las fuentes de información se pueden manipular de forma deliberada / accidental para reflejar datos erróneos, la información puede volverse obsoleta a medida que pasa el tiempo, o simplemente estar incompleta.

No abarca el buceo en basureros ni ningún método para recuperar información de la compañía de los elementos físicos que se encuentran en las instalaciones.(google cache)-

## Selección de objetivos

## Identificación y nombre del objetivo

Al acercarse a una organización objetivo, es importante comprender que una empresa puede tener varios Dominios de nivel superior (TDL) y empresas auxiliares diferentes. Si bien esta información debería haber sido descubierta durante la fase de alcance, no es tan inusual identificar dominios de servidores adicionales y compañías que pueden no haber sido parte del alcance inicial que se analizó en la fase previa al compromiso. Por ejemplo, una empresa puede tener un TDL de .com. Sin embargo, también pueden tener .org .co.uk y .mobi. 

Es posible que estos tengan que ser parte del alcance revisado, o pueden estar fuera de los límites. De cualquier manera, se debe esclarecer con el cliente antes de que comience la prueba. Tampoco es tan infrecuente que una empresa tenga una serie de empresas secundarias debajo de ellas. Por ejemplo, General Electric y Proctor and Gamble poseen una gran cantidad de empresas más pequeñas.

## Considere cualquier limitación de las Reglas de compromiso

En este punto, es una buena idea revisar las Reglas de compromiso. Es común que estos se olviden durante una prueba. A veces, como evaluadores, estamos tan envueltos en lo que encontramos y las posibilidades de ataque que olvidamos qué direcciones IP, dominios y redes podemos atacar. Siempre, haga referencia a las Reglas de Compromiso para mantener sus pruebas enfocadas. Esto no solo es importante desde la perspectiva del legal, sino que también es importante desde la perspectiva de la fluencia del alcance. Cada vez que uno se desvía de los objetivos centrales de la prueba, cuesta tiempo. Y a largo plazo eso puede costarle dinero a su empresa.

## Considere la duración del tiempo para la prueba

La cantidad de tiempo para la prueba total afectará directamente la cantidad de recopilación de inteligencia que se puede realizar. Hay algunas pruebas en las que el tiempo total es de dos a tres meses. En estos compromisos, una compañía de pentesting pasaría una cantidad tremenda de tiempo investigando cada una de las unidades de negocios principales y personal de la compañía. Sin embargo, para pruebas más cortas, los objetivos pueden ser mucho más tácticos. Por ejemplo, probar una aplicación web específica puede no requerir que investigue los registros financieros del CEO de la compañía.

## Considere el objetivo final de la prueba

Cada prueba tiene un objetivo final en mente: un activo o proceso particular que la organización considera crítico. Teniendo en cuenta el resultado final, la fase de recopilación de inteligencia debe asegurarse de incluir todos los elementos secundarios y terciarios que rodean la meta final. Ya se trate de tecnologías de soporte, terceros, personal relevante, etc. Asegurándose de mantener el enfoque en los activos críticos se asegura que los elementos de inteligencia menos relevantes se desactualicen y categoricen como tales para no intervenir en el proceso de análisis.