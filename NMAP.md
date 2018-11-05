Nmap 1997

## Fases de un scan con NMAP

### 1.- Target Enumeration:

En esta fase, Nmap investiga los host proporcionados por el usuario que pueden ser una combinación de nombres (domain.tld), direcciones IP, notaciones de red CIDR y más. Incluso puede usar -iR para pedirle a Nmap que elija sus objetivos por usted. Nmap resuelve estas entradas una lista de direcciones 1Pv4 o IPv6 a escanear. Esta fase no se puede omitir, ya que es esencial para una mayor exploración, pero se puede simplificar el procesamiento pasando solo direcciones IP para que Nmap no tenga que hacer una resolución de dns. Si pasa las opciones -sL -n (escaneo de lista sin resolución de DNS inversa), Nmap imprimirá los objetivos y no realizará más escaneos.

### 2.- Host Discovery

Los escaneos de red generalmente comienzan descubriendo qué objetivos en la red están en línea y por lo tanto vale una investigación más profunda. Este proceso se llama descubrimiento de host o escaneo de ping. Nmap ofrece muchas técnicas de descubrimiento de host, que van desde solicitudes rápidas de ARP hasta elaboradas combinaciones de TCP,
ICMP, y otros tipos de pruebas. Esta fase se ejecuta de forma predeterminada, aunque puede omitirla (simplemente suponga que todas las IP de destino están en línea) utilizando la opción -PN (sin ping). Para salir después del descubrimiento del host, especifique -sP -n

### 3.- Reverse DNS resolution:

Una vez que Nmap haya determinado qué hosts escanear, buscará la resolucion inversa de DNS de todos los hosts encontrados en línea por el escaneo de ping. A veces el nombre de un host proporciona pistas sobre su función y los nombres hacen que los informes sean más legibles que proporcionar solo números de IP. Este paso se puede omitir con la opción -n (sin resolución), o expandir para cubrir todas las IP de destino con -R (resolver todo).

### 4.- Port Scanning:

Esta es la operación fundamental de Nmap. Las pruebas se envían y las respuestas (o no respuestas) a estas pruebas se usan para clasificar los puertos remotos en estados como open, closed o filtered. El escaneo de puertos se realiza de forma predeterminada, aunque puede omitirlo y seguir realizando algunas de las fases posteriores, de manera parcial especificando sus opciones particulares de línea de comandos (como --traceroute y --script) junto con un escaneo de ping (-sP) por ej.

### 5.- Version Detection:

Si se encuentra que algunos puertos están abiertos, Nmap puede determinar qué software de servidor se está ejecutando en el sistema remoto. Lo hace enviando una variedad de sondeos y comparando las respuestas con una base de datos de miles de firmas de servicios conocidas. La detección de versiones está habilitada por la opción -sV

### 6.- OS Detection:

Si se solicita con la opción -0, Nmap continúa con la detección del sistema operativo. Diferentes sistemas operativos implementan estándares de red de manera sutilmente diferentes. Al medir estas diferencias, a menudo es posible determinar el sistema operativo que se ejecuta en un host remoto. Nmap compara las respuestas a un conjunto estándar de sondeos con una base de datos de más de mil respuestas conocidas del sistema operativo.

### 7.- Traceroute: 

Nmap contiene una implementación de traceroute optimizada, habilitada por la opción --tra ceroute. Puede encontrar las rutas de red de muchos hosts en paralelo, utilizando los mejores algoritmos de probed packet disponible según lo determinen las fases anteriores de descubrimiento de Nmap. Traceroute usualmente involucra otra ronda de resolución de DNS inversa para los hosts intermedios.

### 8.- Script Scanning

El motor de secuencias de comandos de Nmap (NSE, por sus siglas en inglés) utiliza una colección de secuencias de comandos de propósito especial para obtener aún más información sobre sistemas remotos. NSE se basa en el lenguaje de programación Lua y en una biblioteca estándar diseñada para recopilar información de la red. Entre las facilidades que se ofrecen se encuentran la detección avanzada de versiones, la notificación de vulnerabilidades del servicio y el descubrimiento de puertas traseras y otro tipo de malware. NSE no se ejecuta a menos que usted lo solicite con opciones tales como --script o -sc

### 9.- Output

Finalmente, Nmap reune toda la información que ha recopilado y la escribe en la pantalla o en un archivo.
Nmap puede escribir salida en varios formatos. Nmap también ofrece un formato de salida basado en XML, entre otros.


***


## Consideraciones

## Un Scan de puertos con NMAP puede romper un objetivo como un computador, servidor o red?

Nmap no tiene ninguna función diseñada para bloquear redes o computadores destino. Por lo general, trata de "pisar" ligeramente. Por ejemplo, Nmap detecta paquetes descartados y se ralentiza cuando ocurren para evitar sobrecargar la red. Nmap tampoco envía ningún paquete corrupto. Los encabezados IP, TCP, UDP e ICMP son siempre apropiados, aunque el host de destino no necesariamente espera los paquetes. Por estas razones, ninguna aplicación, host o componente de red debería fallar nunca en función de una exploración de Nmap. Si lo hacen, es un error en el sistema que debe ser reparado por el proveedor de sistema o software.

Reportes en donde NMAP haya causado un bloqueo o falla en un sistema remoto son raros, pero ocurren. Muchos de estos sistemas probablemente fueron inestables en primer lugar y Nmap los empujó a la parte superior o se estrelló al mismo tiempo que un escaneo de Nmap por pura coincidencia. En otros casos, se ha demostrado que las aplicaciones mal escritas, las pilas TCP / IP e incluso los sistemas operativos se bloquean de forma reproducible dado un determinado  comando de nmap. Estos usualmente son dispositivos heredados más antiguos, ya que los equipos más nuevos rara vez topan con estos problemas.

Mantener los sistemas y dispositivos actualizados con los últimos parches y firmware del fabricante debería reducir la susceptibilidad de sus máquinas a estos problemas, al tiempo que mejora la seguridad y la facilidad de uso de su red.

En muchos casos, descubrir que una máquina se bloquea debido a un determinado análisis es una información valiosa. Después de todo, los atacantes pueden hacer cualquier cosa que Nmap pueda hacer usando el propio Nmap o sus propios scripts personalizados. 

Los dispositivos no deben bloquearse al ser escaneados y, si lo hacen, los fabricantes del dispositivo scaneado deben ser advertidos para proporcionar un parche o solucion. En algunos escenarios de uso, la detección de máquinas frágiles al bloquearlas no es deseable. En esos casos, es posible que desee realizar un escaneo muy ligero para reducir el riesgo de efectos adversos. Aqui hay algunas sugerencias:

* Use SYN scan (- sS) en lugar del scan de conexion (- sT). Las aplicaciones en modo usuario, como los servidores web, rara vez pueden detectar el primero porque todo se maneja en el espacio del kernel (algunos kernels de Linux más antiguos son una excepción) y, por lo tanto, los servicios no tienen excusa para fallar.

* El escaneo de versiones (-sV) corre el riesgo de bloquear aplicaciones mal escritas. De manera similar, se ha informado que algunos sistemas operativos fallan cuando el sistema operativo se imprime (-0). Omita estas opciones para entornos particularmente sensibles o donde no necesite los resultados.

* El uso de los modos de temporización -T2 o más lentos (-Tl, - TO) puede reducir las posibilidades de que un escaneo de puerto dañe un sistema, aunque ralentiza dramáticamente su escaneo. Las cajas Linux más antiguas tenían un demonio identd que bloquearía los servicios temporalmente si se accedía con demasiada frecuencia. Esto podría ocurrir en un escaneo de puertos, así como durante situaciones legítimas de alta carga. Un tiempo más lento podría ayudar aquí. Estos modos de tiempo lento solo deben usarse como último recurso, ya que pueden ralentizar los escaneos en un orden de magnitud o más.

* Limite la cantidad de puertos y máquinas escaneadas a la cantidad mínima requerida. Cada máquina escaneada tiene una probabilidad mínima de bloquearse, por lo que reducir el número de máquinas mejora sus probabilidades. Reducir la cantidad de puertos escaneados reduce los riesgos para los hosts finales así como para los dispositivos de red. Muchos dispositivos NAT/firewall mantienen una entrada de estado para cada sonda de puerto. La mayoría de ellos caducan las entradas antiguas cuando la tabla se llena, pero algunas implementaciones fallan en su lugar. La reducción de los puertos/hosts escaneados reduce la cantidad de entradas de estado y, por lo tanto, puede ayudar a que esos dispositivos permanezcan despiertos.


***

## Host Discovery, ejemplo

- nmap target.tld, target.tld/32, nmap 64.13.134.52
- nmap target.tld/24, nmap 64.13.134.52/24, nmap 64.13.134.0-255
- nmap 64.13.134.52/24 --exclude target.tld,microsoft.com
- nmap 10.0.0.0/8 --exclude 10.6.0.0/16,ultra-sensitive-host.company.com
- nmap -6 2001:800:40:2a03::3

## Estados

Como resultado de un scan port, NMAP presenta 4 estados posibles:

Open       — Significa que el puerto es accesible y una aplicación está escuchando en él.

Closed     — Significa que el puerto es inaccesible y ninguna aplicación está escuchando en él.

Filtered   — Significa que nmap no fue capaz de descubrir si el puerta esta abierto o cerrado, o los paquetes estan siendo filtrados, probablemente signifique tambien que el target esta detras de un firewall.

Unfiltered — Significa que los puertos son accesibles por nmap pero no es  posible averiguar si están abiertos o cerrados