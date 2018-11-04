Nmap 1997

## Fases de un scan con NMAP

### 1.- Target Enumeration

### 2.- host discovery

### 3.- Reverse DNS resolution

### 4.- Port Scanning

### 5.- Version Detection

### 6.- OS Detection:

### 7.- Traceroute: 

Nmap contiene una implementación de traceroute optimizada, habilitada por la opción --tra ceroute. Puede encontrar las rutas de red de muchos hosts en paralelo, utilizando los mejores algoritmos de probed packet disponible según lo determinen las fases anteriores de descubrimiento de Nmap. Traceroute usualmente involucra otra ronda de resolución de DNS inversa para los hosts intermedios.

### 8.- Script Scanning

El motor de secuencias de comandos de Nmap (NSE, por sus siglas en inglés) utiliza una colección de secuencias de comandos de propósito especial para obtener aún más información sobre sistemas remotos. NSE se basa en el lenguaje de programación Lua y en una biblioteca estándar diseñada para recopilar información de la red. Entre las facilidades que se ofrecen se encuentran la detección avanzada de versiones, la notificación de vulnerabilidades del servicio y el descubrimiento de puertas traseras y otro tipo de malware. NSE no se ejecuta a menos que usted lo solicite con opciones tales como --script o -sc

9.- Output : Finalmente, Nmap reune toda la información que ha recopilado y la escribe en la pantalla o en un archivo.
Nmap puede escribir salida en varios formatos. Nmap también ofrece un formato de salida basado en XML, entre otros.