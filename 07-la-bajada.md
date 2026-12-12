---
titulo: "La bajada: todos reciben, cada uno lee lo suyo"
curso: "GPON: la red óptica pasiva"
posicion: "Capítulo 07 de 13"
url: https://aaramirez.github.io/gpon/07-la-bajada.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La bajada: todos reciben, cada uno lee lo suyo

*La OLT no le habla a una casa: le habla a todas a la vez. La misma luz llega a las 64 ONT de un puerto, ocho mil veces por segundo, y cada una se queda solo con lo que lleva su número. Este capítulo abre esa luz: la trama, los identificadores y el cifrado que impide que el vecino lea lo tuyo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/07-la-bajada.html.

Las Acacias ya tiene luz. La planta está construida, el presupuesto óptico de la casa más lejana dio con margen, y las primeras ONT se encendieron en las casas que compraron. En la casa 12-15, la familia mira una serie; en la 12-07, alguien hace una videollamada con su banco; en la 12-03, un estudiante descarga un trabajo. Los tres reciben su tráfico por el mismo puerto de la OLT y por la misma fibra troncal.

En la reunión semanal de Fibra Ejemplo, alguien de atención trae una pregunta que le hizo un cliente: «Si la luz de mi vecino pasa por la misma fibra que la mía, ¿él puede ver lo que hago?». La pregunta es buena, y la respuesta corta es «no». La respuesta larga es este capítulo: cómo la OLT manda la misma luz a todas las casas, cómo cada **ONT** (*Optical Network Terminal*, terminal de red óptica), la caja de cada casa, sabe qué parte es suya, y por qué, aunque la luz del vecino le llegue entera, no puede leerla.

Este capítulo abre la parte 3 del curso, la del protocolo. La parte 2 se ocupó de que la luz llegue; esta se ocupa de lo que viaja dentro de ella. La bajada es la mitad fácil; la subida, con sus turnos, es la del capítulo 8.

## Difusión: la analogía del altavoz en el salón

> **Imagínalo así.** Vuelve al salón de clases del capítulo 1, pero ahora el profesor usa un altavoz. Todo lo que dice se oye en todo el salón, al mismo tiempo, con el mismo volumen. Cuando dicta «Pedro: tu nota es un 6», lo oyen los sesenta y cuatro alumnos, aunque el mensaje es solo para Pedro. Cada alumno escucha todo, pero anota solo lo que empieza con su nombre. Y si el profesor no quiere que nadie más se entere de la nota de Pedro, se la dicta en un código que solo Pedro conoce: los demás la oyen, pero solo escuchan ruido.

En la **PON** (*Passive Optical Network*, red óptica pasiva), el altavoz es la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central, y el salón es la red de distribución que construyó la parte 2. El splitter no elige: copia la luz que le llega en todas sus salidas, como el aire del salón lleva la voz a todos los rincones. Por eso todo lo que la OLT manda por un puerto **llega a todas las ONT** de ese puerto. A eso se le llama **difusión** (*broadcast*).

La difusión no es un defecto: es la consecuencia directa de que la red sea pasiva. Un equipo que eligiera a dónde mandar cada cosa tendría que tener electricidad, memoria y software en la calle, y eso es justo lo que la PON se ahorra. La inteligencia se queda en las puntas: la OLT marca cada pedazo de tráfico con un número, y cada ONT decide qué guardar.

En la bajada, además, no hay choques. La OLT es el único que transmite hacia las casas, con un solo láser, así que nunca dos luces se pisan. Por eso la bajada puede ser un flujo continuo, sin turnos ni silencios: la OLT habla todo el tiempo, aunque no tenga nada que decir, y cuando no tiene datos manda relleno. La subida, donde 64 láseres comparten la misma fibra, es otra historia (capítulo 8).

*Diagrama: **La bajada por difusión.** A la izquierda, la OLT en la central manda una corriente de tramas con datos para tres casas, cada pedazo con el color y el número de su destino. El splitter copia la corriente entera a sus salidas, y a la derecha las tres ONT, de las casas 12-03, 12-07 y 12-15, reciben exactamente lo mismo. Dentro de cada ONT, un filtro deja pasar solo los pedazos con su número (en color) y descarta los demás (en gris). Abajo, la luz de la bajada, de 1490 nm, es la misma en toda la red.* ([ver el diagrama](https://aaramirez.github.io/gpon/07-la-bajada.html#07-diagrama-1))

## La trama de 125 microsegundos

La OLT no manda una corriente sin forma. La corta en **tramas** (*frames*) de duración fija: **125 microsegundos** cada una, es decir, 125 millonésimas de segundo. Eso da **8.000 tramas por segundo**, una detrás de la otra, sin pausa. El ritmo de 8.000 por segundo no es casual: es el mismo que usaban las redes telefónicas digitales para la voz, y GPON lo heredó para poder llevar servicios de telefonía con precisión.

¿Cuánto cabe en una trama? A la velocidad de bajada de GPON, 2,48832 **Gbps** (*gigabits per second*, gigabits por segundo), en 125 microsegundos viajan 311.040 bits: **38.880 bytes** por trama. Es como un tren que sale de la estación cada 125 microsegundos con 38.880 asientos, lleno o vacío.

Cada trama tiene dos partes. Sin entrar en los bits, esto es lo que lleva:

**La cabecera de control.** La norma la llama **PCBd** (*Physical Control Block downstream*, bloque de control físico de la bajada). Es corta, unas decenas de bytes, y la leen todas las ONT. Lleva:

- **Una marca de sincronización** (*Psync*): un patrón fijo de 4 bytes que le dice a cada ONT «aquí empieza una trama». Así la ONT se engancha al ritmo de la OLT.
- **El número de trama**: un contador que sube de a uno. Sirve para ordenar las cosas en el tiempo, y lo usa también el cifrado (más abajo).
- **Un mensaje de control**: el canal **PLOAM** (*Physical Layer Operations, Administration and Maintenance*, operación, administración y mantenimiento de la capa física), por el que la OLT le da órdenes de bajo nivel a una ONT: «tu número es este», «espera tanto antes de hablar», «cambia de clave». Cada trama lleva uno, de 13 bytes, dirigido a una ONT o a todas.
- **Un control de errores**: un byte que permite medir cuántos bits llegaron mal en la trama anterior. Es la forma en que la ONT sabe si la luz que le llega es buena.
- **El mapa de turnos de la subida** (*upstream bandwidth map*, BWmap): la lista de qué ONT puede hablar, cuándo y cuánto en la subida. Viaja en la bajada porque es la única forma de que todas lo oigan. Es la pizarra del salón, y la explica el capítulo 8.

**La carga.** Todo el resto de la trama, la gran mayoría de los 38.880 bytes, son los datos de los clientes, empaquetados en **tramas GEM** (*GPON Encapsulation Method*, método de encapsulado de GPON): cada paquete de un cliente, por ejemplo un pedazo de la serie de la casa 12-15, va metido en una o varias tramas GEM, cada una con una cabecera corta que dice, entre otras cosas, a qué canal pertenece. Si una trama GEM no cabe al final de una trama de 125 microsegundos, se corta y sigue en la siguiente.

*Diagrama: **Una trama de bajada de GPON por dentro.** Arriba, una fila de tramas de 125 microsegundos, una detrás de otra: 8.000 por segundo. Abajo, una trama ampliada: a la izquierda, la cabecera de control (PCBd), corta, con sus partes: la marca de sincronización, el número de trama, el mensaje PLOAM, el control de errores y el mapa de turnos de la subida. A la derecha, la carga, que ocupa casi toda la trama: tramas GEM de distintos clientes, cada una con su cabecera de 5 bytes y su número de canal. La última trama GEM se parte y termina en la trama siguiente.* ([ver el diagrama](https://aaramirez.github.io/gpon/07-la-bajada.html#07-diagrama-2))

Hay dos detalles que la norma agrega y que conviene saber que existen. Antes de salir, la trama se **aleatoriza** (*scrambling*), se mezcla con un patrón conocido para que la luz no tenga largas filas de unos o de ceros, que le harían perder el ritmo al receptor; la ONT lo deshace al llegar. Y la OLT puede agregar **FEC** (*Forward Error Correction*, corrección de errores hacia adelante), unos bytes extra que permiten a la ONT corregir errores sin pedir que le reenvíen nada, a cambio de un poco de capacidad.

### Práctica (en el navegador): Encuentra la trama en la norma

La estructura de la trama está en la recomendación UIT-T G.984.3, la parte de GPON que define cómo se arman las tramas, los turnos y el cifrado. Es pública y gratuita.

1. Abre la página de la [G.984.3](https://www.itu.int/rec/T-REC-G.984.3) y descarga el PDF de la versión en vigor.
2. Busca el capítulo de la estructura de la trama de bajada (en inglés, *downstream frame structure*). Encuentra el dibujo de la trama y la lista de los campos de la cabecera: *Psync*, *Ident*, *PLOAMd*, *BIP*, *Plend* y *US BW Map*.
3. Busca la tabla de los mensajes PLOAM de bajada (*downstream message definitions*) y cuenta cuántos son. Busca uno que se llame `Request_Key` y otro `Key_Switching_Time`.

**Qué observar:** la trama es exactamente la de este capítulo, con los nombres en inglés: los 4 bytes de sincronización, el contador de trama dentro de *Ident* y los 13 bytes del mensaje PLOAM. Los dos mensajes que buscaste son los que usa el cambio de clave del cifrado (más abajo). Verás también que la norma habla de «ONU» donde aquí decimos ONT: son sinónimos.

## Identificadores: cómo sabe una ONT qué es suyo

Si todo llega a todas, cada pedazo de tráfico tiene que llevar escrito para quién es. GPON usa tres números, cada uno para una cosa distinta. Los tres los asigna la OLT, y los tres son únicos **dentro de un puerto PON**, pero se pueden repetir en otro puerto, porque es otra fibra.

**El ONU-ID: el número de la casa.** Cuando una ONT se enciende y la OLT la reconoce, le da un número del 0 al 253: su **ONU-ID** (*ONU Identifier*, identificador de la ONU). Es el «Pedro» del salón. Se usa en los mensajes de control PLOAM: cada mensaje lleva el ONU-ID de su destino, o el número 255, que quiere decir «para todas». Cómo y cuándo recibe la ONT su número es parte de su activación, del curso [ONT](https://aaramirez.github.io/ont/temario.html).

**El GEM Port-ID: el número de cada canal.** Una casa no recibe un solo tipo de tráfico: tiene Internet, quizás voz, quizás televisión, y el tráfico de gestión del operador. Cada uno viaja por un canal propio, el **puerto GEM** (*GEM port*), y cada puerto GEM tiene un número de 12 bits, del 0 al 4.095: el **GEM Port-ID**. Ese número va en la cabecera de **cada trama GEM**. Es el que de verdad mira la ONT para filtrar los datos: la OLT le dijo «tus canales son el 1.201 y el 1.202», y la ONT deja pasar solo las tramas GEM con esos números.

**El Alloc-ID: el número del turno de subida.** Es el número con el que la OLT nombra cada fila de subida de una ONT en el mapa de turnos. Viaja en la bajada, dentro de la cabecera, pero sirve para la subida: el capítulo 8 lo usa.

| Número | Cuánto mide | A qué identifica | Dónde viaja | Para qué lo mira la ONT |
|---|---|---|---|---|
| ONU-ID | 0 a 253 (255 = todas) | Una ONT | En los mensajes PLOAM | Para saber si un mensaje de control es para ella |
| GEM Port-ID | 0 a 4.095 | Un canal de una ONT | En la cabecera de cada trama GEM | Para quedarse solo con sus datos |
| Alloc-ID | 0 a 4.095 | Una fila de subida | En el mapa de turnos | Para saber cuándo le toca hablar |

*Diagrama: **Tres números para tres preguntas.** A la izquierda, un puerto PON con tres ONT, cada una con su ONU-ID (3, 7 y 15). Dentro de cada ONT, sus canales, cada uno con su GEM Port-ID: la casa 12-03 tiene Internet (1.031) y gestión (1.032); la 12-07, Internet (1.071), voz (1.072) y gestión (1.073); la 12-15, Internet (1.151) y gestión (1.152), más el canal de televisión (4.000), que comparten todas las casas con TV. A la derecha, una trama GEM con su número en la cabecera y la pregunta que contesta cada identificador: ¿para quién es este mensaje de control?, ¿de qué canal es este dato? y ¿cuándo habla esta fila en la subida? Números de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/gpon/07-la-bajada.html#07-diagrama-3))

Hay un número que **no** viaja en la bajada: el número de serie de la ONT, el que viene impreso en su etiqueta. Se usa una sola vez, cuando la ONT se presenta y la OLT la reconoce y le da su ONU-ID. Desde ese momento, en la fibra solo circulan los tres números de la tabla.

Una consecuencia práctica: el filtro por GEM Port-ID lo hace la ONT, con su propio software. Una ONT que funciona bien obedece. Pero ¿y si alguien manipula una ONT para que deje pasar todo, como un alumno que anota lo que es de todos? Ahí entra la última línea de defensa.

## Cifrado AES: por qué el vecino no puede leer tu tráfico

El filtro protege contra los errores, no contra los curiosos. Una ONT es un equipo que está en la casa del cliente, al alcance de cualquiera con un destornillador y paciencia. Si alguien modificara su software para que guardara todas las tramas GEM, y no solo las suyas, tendría en sus manos todo lo que la OLT manda a las 64 casas del puerto. Por eso la bajada de GPON va **cifrada**.

El cifrado usa **AES** (*Advanced Encryption Standard*, norma de cifrado avanzado), el mismo algoritmo que protege las conexiones de los bancos y de los sitios web, publicado por el **NIST** (*National Institute of Standards and Technology*, Instituto Nacional de Normas y Tecnología de Estados Unidos) en 2001. GPON lo usa con claves de **128 bits** y en el **modo contador** (*counter mode*, CTR): en vez de cifrar los datos directamente, genera con la clave y con el número de trama una secuencia de bits que parece al azar, y la mezcla con los datos. Quien tiene la clave genera la misma secuencia y la deshace. Quien no la tiene ve bytes sin sentido.

Tres reglas del cifrado de GPON:

- **Cada ONT tiene su propia clave.** La de la casa 12-07 no sirve para leer lo de la casa 12-15. Una ONT manipulada puede guardar las tramas del vecino, pero solo ve ruido.
- **Se cifra la carga, no la cabecera.** El GEM Port-ID queda a la vista, porque cada ONT tiene que leerlo para saber si la trama es suya. Lo que se esconde son los datos.
- **Se cifra por canal.** La OLT decide qué puertos GEM van cifrados, y se lo avisa a la ONT con un mensaje PLOAM. Normalmente se cifran todos los canales de cada casa. El canal de la televisión, que es de todas, en GPON suele ir sin cifrar.

### El cambio de clave, paso a paso

¿Cómo llegan a compartir una clave la OLT y la ONT, si todo lo que la OLT dice lo oye el puerto entero? GPON lo resuelve con un truco que aprovecha la forma de la red: **la clave la inventa la ONT y la manda por la subida**. La luz de la subida, al llegar al splitter, solo sigue hacia la central: el splitter es un divisor hacia abajo y un combinador hacia arriba, y no devuelve la luz de una casa hacia las otras. Así, lo que una ONT dice en la subida lo oye la OLT, y nadie más del barrio.

El intercambio va por el canal PLOAM y tiene cuatro pasos:

*Diagrama: **Cómo la OLT y una ONT acuerdan la clave.** Dos participantes, la OLT y la ONT de la casa 12-07; el tiempo corre hacia abajo. En la configuración (①), la OLT le avisa a la ONT qué canales van cifrados. En el pedido (②), la OLT le pide una clave nueva con un mensaje `Request_Key`. En la entrega (③ y ④), la ONT inventa una clave al azar y la manda por la subida, partida en dos mensajes `Encryption_Key`, y los repite para que no se pierdan. En el cambio (⑤ y ⑥), la OLT le dice en qué trama empiezan a usarla, con `Key_Switching_Time`, y la ONT confirma. ⑦ Desde esa trama, la bajada de esa casa va cifrada con la clave nueva. A la derecha, por qué la subida es el camino seguro: el splitter no devuelve esa luz a las otras casas.* ([ver el diagrama](https://aaramirez.github.io/gpon/07-la-bajada.html#07-diagrama-4))

1. **La OLT pide una clave.** Manda a esa ONT, por su ONU-ID, un mensaje PLOAM `Request_Key`.
2. **La ONT la inventa y la manda por la subida.** Genera 128 bits al azar y los envía en dos mensajes `Encryption_Key`, porque cada mensaje PLOAM es corto. Los repite tres veces, por si alguno se pierde.
3. **La OLT fija el momento del cambio.** Con un mensaje `Key_Switching_Time` le dice a la ONT a partir de qué número de trama empiezan a usarla. Usan el contador de tramas, que ven los dos.
4. **Los dos cambian a la vez.** En esa trama, la OLT empieza a cifrar con la clave nueva y la ONT a descifrar con ella. La OLT repite el cambio cada cierto tiempo, para que una clave no dure demasiado.

Tiene una debilidad conocida: la clave viaja por la subida sin cifrar, confiando en que nadie más que la OLT la escucha. Alguien con acceso físico a la fibra troncal, entre el splitter y la central, podría captarla. Las generaciones siguientes, **XG-PON** y **XGS-PON** (*10-Gigabit-capable PON* y *10-Gigabit-capable Symmetric PON*, las PON de 10 gigabits del capítulo 2), cerraron esa puerta: la clave viaja protegida por otra clave que la OLT y la ONT derivan después de autenticarse mutuamente, y además pueden cifrar también la subida.

Ahora míralo funcionar. Manda tráfico a tres casas y mira qué ve cada ONT, con y sin cifrado, y qué ve una ONT manipulada.

> **Laboratorio interactivo: Cada uno lo suyo**
>
> Manda tráfico de la OLT a las casas 12-03, 12-07 y 12-15 por la misma fibra, o manda un canal de televisión para todas. Mira la trama que viaja y qué hace cada ONT con cada pedazo: lo guarda si es suyo y lo descarta si no. Después marca la ONT de la casa 12-03 como manipulada, para que guarde todo, y apaga y prende el cifrado: mira qué alcanza a leer del tráfico de sus vecinos en cada caso.
>
> Simulación simplificada: los GEM Port-ID son de ejemplo (1031 para la casa 12-03, 1071 para la 12-07, 1151 para la 12-15 y 4000 para la televisión, que en GPON suele ir sin cifrar). El «ruido» es una imitación de lo que se ve sin la clave, no AES real.
>
> Se usa en la página: https://aaramirez.github.io/gpon/07-la-bajada.html#07-lab-1

### Práctica (en la terminal): Cifra y descifra con AES en modo contador

Vas a hacer con OpenSSL, la caja de herramientas de cifrado más usada del mundo, lo mismo que hacen la OLT y la ONT: cifrar un mensaje con AES de 128 bits en modo contador, descifrarlo con la clave correcta e intentar descifrarlo con otra. En Windows, usa **Git Bash**, la terminal que viene con Git para Windows y que ya trae OpenSSL. Todo pasa en tu computadora, con archivos tuyos.

```
# Windows (Git Bash)
echo "Casa 12-07: videollamada con el banco" > mensaje.txt
openssl enc -aes-128-ctr -K 00112233445566778899aabbccddeeff -iv 00000000000000000000000000000000 -in mensaje.txt -out cifrado.bin
openssl base64 -in cifrado.bin
openssl enc -d -aes-128-ctr -K 00112233445566778899aabbccddeeff -iv 00000000000000000000000000000000 -in cifrado.bin
openssl enc -d -aes-128-ctr -K ffeeddccbbaa99887766554433221100 -iv 00000000000000000000000000000000 -in cifrado.bin | openssl base64
wc -c mensaje.txt cifrado.bin

# macOS y Linux
echo "Casa 12-07: videollamada con el banco" > mensaje.txt
openssl enc -aes-128-ctr -K 00112233445566778899aabbccddeeff -iv 00000000000000000000000000000000 -in mensaje.txt -out cifrado.bin
openssl base64 -in cifrado.bin
openssl enc -d -aes-128-ctr -K 00112233445566778899aabbccddeeff -iv 00000000000000000000000000000000 -in cifrado.bin
openssl enc -d -aes-128-ctr -K ffeeddccbbaa99887766554433221100 -iv 00000000000000000000000000000000 -in cifrado.bin | openssl base64
wc -c mensaje.txt cifrado.bin
```

1. El primer comando escribe el mensaje; el segundo lo cifra con una clave de 128 bits (`-K`, 32 dígitos hexadecimales) y un contador inicial (`-iv`).
2. El tercero muestra el cifrado como texto (en base64, porque son bytes sin sentido). El cuarto lo descifra con la misma clave.
3. El quinto intenta descifrarlo con otra clave, como haría la ONT del vecino. El último compara los tamaños.

**Qué observar:** con la clave correcta vuelve el mensaje exacto; con la clave del vecino sale otra tira de bytes sin sentido, y OpenSSL no avisa de ningún error: simplemente no se entiende nada. Fíjate también en que el cifrado mide lo mismo que el mensaje: el modo contador no agrega relleno, y por eso GPON puede cifrar la carga de cada trama sin cambiar su tamaño. Si tu macOS no reconoce `-aes-128-ctr`, haz lo mismo en el navegador con la herramienta pública CyberChef (operación *AES Encrypt*, modo *CTR*).

## Cuánta capacidad hay para repartir

Toda esta maquinaria reparte un recurso fijo: **2,48832 Gbps por puerto**, para todas las casas que cuelgan de él. De eso hay que descontar lo que no es dato del cliente:

- La cabecera de control de cada trama, que crece un poco con cada ONT que tiene turnos en el mapa.
- La cabecera de 5 bytes de cada trama GEM.
- La FEC, si la OLT la usa: unos 7 % menos.

Lo que queda para los clientes ronda los **2,3 Gbps**, un poco más o un poco menos según el tráfico y si hay FEC. Esa es la torta que la OLT corta entre las casas del puerto.

¿Cuánto le toca a cada una? Depende de cuántas están usando su conexión **en el mismo instante**. Si las 64 casas de un puerto de Las Acacias descargaran a tope al mismo tiempo, a cada una le tocarían unos 36 Mbps. Pero eso no pasa: en un instante cualquiera, la mayoría de las casas no está descargando nada, y las que descargan no lo hacen todo el tiempo. Por eso el mismo puerto puede vender planes de 200 y de 500 Mbps a decenas de casas, y cada una, cuando descarga, recibe su plan completo. El capítulo 10 hace esa cuenta con cuidado y muestra cuándo un puerto se queda corto.

Un detalle que suele sorprender: la ONT de una casa con un plan de 200 Mbps **recibe la luz entera de 2,5 Gbps**, igual que la de una casa con 500. La difusión no sabe de planes. El plan lo hace cumplir la OLT, que decide cuánto tráfico de cada casa pone en las tramas por segundo, y la sesión del cliente en el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), que es del curso [BNG](https://aaramirez.github.io/bng/temario.html).

*Diagrama: **Cómo se reparte la capacidad de un puerto GPON.** Arriba, una barra con los 2,488 Gbps de la línea: una franja chica para las cabeceras de las tramas y de las tramas GEM, otra para la FEC si se usa, y el resto, unos 2,3 Gbps, para los clientes. Abajo, tres escenarios para las 64 casas del puerto: si todas descargan a la vez, unos 36 Mbps cada una; si descarga una de cada cuatro, como en una noche cargada, unos 144 Mbps; y si descargan cuatro, cada una recibe su plan de 500 Mbps entero. La línea punteada marca el plan de 200 Mbps.* ([ver el diagrama](https://aaramirez.github.io/gpon/07-la-bajada.html#07-diagrama-5))

En XGS-PON la estructura es la misma, con números más grandes: la trama sigue durando 125 microsegundos, pero lleva 155.520 bytes, porque la bajada es de 9,95328 Gbps, cuatro veces más. El capítulo 10 cuenta cómo las dos conviven en la misma fibra.

## Los canales del cliente se configuran en la OLT

Este capítulo explicó la bajada tal como se ve desde la fibra: la luz que llega a todos, la trama, los números y el cifrado. Falta una pregunta: ¿quién decide cuántos canales tiene cada casa, qué número lleva cada uno y cuánta velocidad le toca? Esa decisión vive en la OLT y se arma con perfiles: los **puertos GEM** y los **T-CONT** (*Transmission Containers*, contenedores de transmisión), las filas de subida de cada ONT. Se explican a fondo en el curso OLT, en el capítulo [GEM y T-CONT: los canales de cada cliente dentro de la PON](https://aaramirez.github.io/olt/04-gem-y-t-cont.html), y la forma en que la OLT reparte los turnos entre ellos, en [DBA: repartir los turnos según la demanda](https://aaramirez.github.io/olt/05-dba.html). La configuración llega a la ONT por su canal de gestión, el **OMCI** (*ONT Management and Control Interface*, interfaz de gestión y control de la ONT), que es del curso [ONT](https://aaramirez.github.io/ont/temario.html).

La frontera es clara: **este curso explica por qué hacen falta los números y el cifrado; el curso OLT explica cómo se configuran.**

> **En la práctica.** Cuando un cliente pregunta si su vecino puede ver lo que hace porque «comparten la fibra», atención puede responder con seguridad: la luz llega a todos, pero cada casa tiene su propia clave de cifrado, y la ONT del vecino solo ve datos sin sentido. Y cuando un técnico dice que «la ONT ve la luz pero no levanta», ya se sabe que el problema no es de planta: la luz llega, la trama se lee, pero algo falla en los números o en la configuración que la OLT le manda, y eso se mira desde la central.

> **Un caso real.** Un operador FTTH de la región recibió el reclamo de un cliente que había comprado por su cuenta una ONT en una tienda en línea, «más potente que la del operador», y no lograba que funcionara. El equipo de soporte encontró que la ONT llegaba a sincronizarse con la luz: leía las tramas y veía pasar el tráfico de todo el puerto, pero no tenía ningún canal asignado ni podía descifrar nada, porque la OLT nunca la había autorizado. Para el cliente era «una ONT que no anda»; para el operador, una prueba de que el diseño funcionaba. El caso terminó con un cambio de proceso: atención recibió una explicación sencilla de por qué solo funcionan las ONT que el operador registra, y la página de ayuda dejó de decir «compatible con cualquier ONT GPON».

La idea con la que cierra este capítulo es la que define la bajada de una PON: **en la bajada la fibra es un altavoz: todos oyen, y el identificador y el cifrado deciden quién entiende.** El capítulo siguiente da vuelta la dirección: en la subida hablan 64 casas por la misma fibra, y ahí el problema ya no es quién escucha, sino quién habla.

### Pruébate

- **¿Por qué todo lo que la OLT manda por un puerto llega a todas las ONT de ese puerto?**
  Respuesta: Porque el splitter es pasivo y copia la luz que recibe en todas sus salidas; no puede elegir a dónde mandar cada cosa.
- **¿Cuánto dura una trama de bajada de GPON y cuántas hay por segundo?**
  Respuesta: 125 microsegundos; 8.000 por segundo, cada una de 38.880 bytes.
- **¿Qué número mira una ONT para quedarse solo con sus datos?**
  Respuesta: El GEM Port-ID que va en la cabecera de cada trama GEM; la OLT le dice qué números son suyos.
- **¿Qué se cifra en la bajada de GPON: la cabecera de la trama GEM o los datos?**
  Respuesta: Solo los datos (la carga); la cabecera con el GEM Port-ID queda a la vista para que cada ONT sepa si la trama es suya.
- **¿Por qué la ONT puede mandar su clave por la subida sin que el vecino la lea?**
  Respuesta: Porque en la subida el splitter combina la luz hacia la central y no la devuelve hacia las otras casas: lo que dice una ONT solo lo oye la OLT.
- **Una casa con plan de 200 Mbps, ¿recibe menos luz o una bajada más lenta que una con 500 Mbps?**
  Respuesta: No: las dos reciben la misma luz de 2,5 Gbps. El plan lo hace cumplir la OLT (y el BNG), decidiendo cuánto tráfico de cada casa pone en las tramas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un código Reed-Solomon y cómo corrige errores sin pedir que se reenvíen los datos?
   Pista: busca «Reed-Solomon RS(255,239) corrección de errores».
2. ¿Por qué el ritmo de 8.000 tramas por segundo viene de la telefonía digital, y qué tiene que ver con la voz muestreada a 8 kHz?
   Pista: busca «PCM 8 kHz 125 microsegundos E1».
3. ¿Qué es la directividad o aislamiento de un splitter, y cuánta luz de una salida vuelve a otra?
   Pista: busca «splitter directivity isolation dB».
4. ¿Qué diferencia hay entre los modos de AES ECB, CBC, CTR y GCM, y por qué ECB se considera inseguro?
   Pista: busca «modos de operación de cifrado por bloques pingüino ECB».
5. ¿Qué es la autenticación mutua con una clave maestra (MSK) y cómo la usan XG-PON y XGS-PON para proteger el cambio de clave?
   Pista: busca «G.987.3 key exchange KEK MSK OMCI».

### Para saber más

- [UIT-T G.984.3: tramas, turnos y cifrado de GPON](https://www.itu.int/rec/T-REC-G.984.3) · norma
- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [GEM y T-CONT, capítulo 4 del curso OLT](https://aaramirez.github.io/olt/04-gem-y-t-cont.html) · lectura
- [NIST SP 800-38A: los modos de operación de AES, incluido el modo contador (inglés)](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) · norma
- [Advanced Encryption Standard (Wikipedia)](https://es.wikipedia.org/wiki/Advanced_Encryption_Standard) · lectura
