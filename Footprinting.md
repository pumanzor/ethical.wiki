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

No abarca el buceo en basureros ni ningún método para recuperar información de la compañía de los elementos físicos que se encuentran en las instalaciones.(google cache)