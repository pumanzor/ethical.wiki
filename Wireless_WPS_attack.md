### Ataques WPS

La configuración inalámbrica protegida (WPS) se introdujo en 2006 para ayudar a los usuarios sin conocimientos inalámbricos a tener redes seguras. La idea era que su dispositivo Wi-Fi tuviera un solo valor oculto codificado que permitiría el acceso con la memorización clave. Los nuevos dispositivos se autenticarían presionando un botón en el enrutador Wi-Fi. Las personas fuera de la casa que no tienen acceso al dispositivo no podrían tener acceso, lo que reduce los problemas relacionados con el recuerdo de las claves WPA o la configuración de claves cortas.

A finales de 2011, se reveló una vulnerabilidad de seguridad que permitía los ataques de fuerza bruta en el sistema de autenticación WPS. El tráfico requerido para negociar un intercambio de WPS era falsificado, y el pin de WPS en sí mismo tiene solo ocho caracteres entre 0-9. Para empezar, esto proporciona solo 100,000,000 de posibilidades en comparación con una contraseña azAZ09 de ocho caracteres que tiene 218,340,105,584,896 combinaciones.

Sin embargo, hay más vulnerabilidades:

* De los ocho caracteres del pin WPS, el último carácter es una suma de comprobación de los siete anteriores y, por lo tanto, predecible, dejando un máximo de 10,000,000 opciones

* Además, los primeros cuatro y los siguientes tres de los caracteres restantes se verifican por separado, lo que significa que hay 10 ^ 4 + 10 ^ 3 opciones u 11,000. A través de las dos decisiones tomadas en el mecanismo de autenticación, hemos pasado de 100,000,000 posibles. Combinaciones hasta 11.000. Esto equivale a una diferencia de seis horas cuando se fuerza el algoritmo de forma bruta. Son estas decisiones las que hacen que los ataques contra WPS sean viables. En el próximo ejercicio de laboratorio, iremos identificando y atacando configuraciones de WPS vulnerables con Wash y Reaver.


***

Siga las instrucciones dadas para comenzar:

1. Antes de atacar un punto de acceso habilitado para WPS, necesitamos crear uno. El TPLink que usamos tiene esta función activada de forma predeterminada, lo cual es preocupante pero útil. Para verificar esto, podemos iniciar sesión en nuestro enrutador y hacer clic en WPS. Debe parecerse a lo siguiente:

2. Ahora hemos confirmado que está listo. Necesitamos establecer nuestro objetivo. Necesitamos configurar nuestro entorno de prueba. Vamos a utilizar la herramienta Wash, esta requiere una interfaz de monitoreo para funcionar con el siguiente comando:

**airmon-ng start wlan0**

La salida será la siguiente:

3. Tenemos una interfaz de monitoreo configurada como wlan0mon, y podemos llamar a Lavar con el siguiente comando:

**wash -i wlan0mon**

4.- Wash desplegara todos los dispositivos cercanos dentro del rango de alcance wireless que soporten WPS así como si tienen WPS activo o desbloqueado y qué versión se está ejecutando:

5. Podemos ver que la red de Wireless Lab es compatible con WPS. Utiliza la versión 1 y no está bloqueada. Fantástico. Tomamos nota de la dirección MAC, que en este caso es A1:04:FE:34:12:A9, ya que se usará para apuntar a nuestra próxima herramienta: reaver.

6. Reaver intenta mediante fuerza bruta romper el pin WPS para una dirección MAC determinada. La sintaxis para iniciar esto es la siguiente:

**reaver -i wlp4s0mon -b 68:7F:74:9B:15:55 -vv -S -N -L -d 1   --ignore-locks*

7. Una vez que se inicia, la herramienta ejecuta todas las combinaciones posibles para el WPS e intenta autenticarse. Una vez que haga esto, devolverá el código WPS y la contraseña, como se muestra en la siguiente captura de pantalla:

8. Con WPA-PSK en la mano, podemos autenticarnos normalmente ahora. Dejé mi dispositivo con el WPA-PSK predeterminado que coincide con el pin WPS. Sin embargo, si desea autenticarse con el pin WPS, puede hacerlo especificando el pin en reaver con el siguiente comando:

**reaver -i wlan0mon -b <mac> -vv -p 12341234**

Reemplaza mi pin con el tuyo.