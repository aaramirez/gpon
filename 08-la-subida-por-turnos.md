---
titulo: "La subida por turnos (TDMA): hablar sin pisarse"
curso: "GPON: la red óptica pasiva"
posicion: "Capítulo 08 de 13"
url: https://aaramirez.github.io/gpon/08-la-subida-por-turnos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La subida por turnos (TDMA): hablar sin pisarse

*En la subida, las 64 casas de un puerto comparten una sola fibra hacia la central, y si dos hablan a la vez no se entiende ninguna. La OLT lo resuelve con turnos de microsegundos que anuncia ocho mil veces por segundo. Este capítulo muestra cómo funcionan esos turnos vistos desde la fibra, y qué pasa cuando una sola casa no respeta el suyo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/08-la-subida-por-turnos.html.

Es lunes a las nueve de la noche en Las Acacias. En la manzana 7, una familia tiene una videollamada con los abuelos; en la casa de al lado, alguien sube a la nube las fotos del fin de semana; dos casas más allá, un adolescente juega en línea. Las tres casas cuelgan del mismo puerto GPON, el puerto 3 de la OLT de Fibra Ejemplo, junto con otras 61. Las tres mandan datos hacia la central al mismo tiempo, o eso creen.

En realidad, ninguna de las tres está hablando a la vez que otra. Por la fibra que va del barrio a la central, la luz de cada casa pasa por turnos, una detrás de otra, en pedacitos tan cortos que en un segundo cada casa habla miles de veces. Nadie nota la espera. Pero si una sola de las 64 casas encendiera su láser fuera de su turno, las 64 se quedarían sin servicio en el mismo instante.

El capítulo 7 contó la bajada, donde la OLT habla y todas las casas oyen. Este capítulo cuenta el camino contrario: cómo hablan las casas hacia la central sin pisarse, por qué no pueden simplemente esperar a que la fibra esté libre, qué es una ráfaga, cómo se lee el mapa de turnos y por qué entre un turno y el siguiente hay un pequeño silencio.

*Diagrama: **Dónde estamos.** De derecha a izquierda, el camino de subida de un puerto de Las Acacias. En la franja de la casa, tres ONT, cada una con su láser de 1310 nm. En la franja del medio, la fibra (línea naranja) y los splitters, que juntan la luz de todas las casas en una sola fibra hacia la central. En la franja de la central, la OLT con su receptor, que oye a todas. Debajo de la fibra común, las ráfagas de cada casa llegan en fila, una por turno; arriba, en línea punteada, el mapa de turnos que la OLT manda en la bajada. Lo resaltado es este capítulo: la fibra compartida en la subida y las reglas del turno. Lo atenuado, el reparto de cuánto turno le toca a cada una, es del curso «OLT».* ([ver el diagrama](https://aaramirez.github.io/gpon/08-la-subida-por-turnos.html#08-diagrama-1))

## El problema: si dos ONT hablan a la vez, la luz se mezcla y se pierde todo

Recuerda la forma del árbol de fibra. La **OLT** (*Optical Line Terminal*, terminal de línea óptica), en la central, está en la raíz. Las **ONT** (*Optical Network Terminal*, terminal de red óptica), una en cada casa, están en las hojas. En el medio, los **splitters** (divisores ópticos) del capítulo 4 reparten la luz. En la bajada, un splitter copia la luz que viene de la OLT a todas sus salidas. En la subida hace lo contrario: **junta** en una sola fibra la luz que llega por todas sus salidas.

Juntar suena inofensivo, pero no lo es. La ONT habla prendiendo y apagando su láser: luz es un 1, oscuridad es un 0, más de mil millones de veces por segundo. Si dos ONT transmiten al mismo tiempo, el splitter suma sus luces en la fibra común, y al receptor de la OLT le llega una sola luz que es la mezcla de las dos. Donde una ONT mandaba un 1 y la otra un 0, el receptor ve luz: un 1 que no mandó nadie. No hay forma de separar las dos señales después. **Se pierden las dos**, enteras.

*Diagrama: **Dos casas que hablan a la vez.** Arriba, la ONT de la casa 12 manda la secuencia 1 0 1 1 0 y la ONT de la casa 40 manda 0 1 1 0 0, cada una como luz encendida y apagada sobre su propia fibra. En el medio, el splitter suma las dos luces en la fibra hacia la central. Abajo, lo que recibe la OLT: luz donde cualquiera de las dos mandaba un 1, con dos niveles de brillo distintos porque una casa está más lejos que la otra. La secuencia resultante, 1 1 1 1 0, no es de ninguna de las dos. A la derecha, la misma situación por turnos: primero la 12, después la 40, cada una legible.* ([ver el diagrama](https://aaramirez.github.io/gpon/08-la-subida-por-turnos.html#08-diagrama-2))

En otras redes compartidas el problema se resuelve escuchando. El **Wi-Fi** (el nombre comercial de las redes inalámbricas IEEE 802.11) usa una regla llamada **CSMA/CA** (*Carrier Sense Multiple Access with Collision Avoidance*, acceso múltiple con detección de portadora y prevención de colisiones): antes de transmitir, cada equipo escucha el aire; si alguien está hablando, espera un tiempo al azar y vuelve a probar. Es la cortesía de una mesa de amigos: el que quiere hablar espera a que haya silencio.

En una PON esa cortesía es imposible, por una razón física: **las ONT no se oyen entre sí**. El splitter manda la luz de subida hacia la central, no hacia las otras casas. La ONT de la casa 12 no tiene manera de saber si la de la casa 40 está transmitiendo en este momento. La única que oye a todas es la OLT.

Por eso la solución tiene que venir de la OLT. Si nadie puede escuchar antes de hablar, alguien tiene que repartir los turnos de antemano y todos tienen que respetarlos al pie de la letra.

### Práctica (en la terminal): Mira un medio compartido sin turnos: el Wi-Fi de tu barrio

Vas a listar las redes Wi-Fi que tu computadora oye a su alrededor y en qué canal está cada una. Las que comparten canal se reparten el aire escuchando antes de hablar, sin nadie que les dé turno. Solo se lee: no te conectas a ninguna red ni cambias nada.

```
# Windows (PowerShell)
netsh wlan show networks mode=bssid

# macOS
system_profiler SPAirPortDataType

# Linux
nmcli -f SSID,CHAN,SIGNAL dev wifi list
```

1. Anota cuántas redes ves y en qué canal está cada una (en Windows, la línea «Canal» o *Channel* de cada BSSID; en macOS, la sección *Other Local Wi-Fi Networks*).
2. Cuenta cuántas redes comparten el canal de la tuya.
3. Piensa qué pasa en ese canal a las nueve de la noche, cuando todos los vecinos usan Internet a la vez.

**Qué observar:** en un barrio con muchas casas es común ver tres, cinco o más redes en el mismo canal. Todas comparten el mismo aire y, como nadie reparte turnos, cada equipo escucha, espera y a veces choca con otro; cuantos más equipos, más tiempo se pierde esperando y reintentando. La subida de una PON no puede funcionar así, porque las ONT no se oyen entre sí, y por eso la OLT reparte turnos exactos. En macOS recientes la lista puede no mostrar los nombres de las redes por privacidad, pero sí los canales; si tu computadora no tiene Wi-Fi, haz la práctica con el celular y una aplicación de análisis de Wi-Fi gratuita.

## Acceso múltiple por división de tiempo: turnos de microsegundos

> **Imagínalo así.** Piensa en una radio de dos vías, de esas que usan los taxis o los guardias de un edificio. Todos comparten el mismo canal, y si dos aprietan el botón a la vez, nadie entiende nada. En una base bien organizada, el operador central no deja hablar a cualquiera: anuncia «Móvil 3, adelante», el móvil 3 habla, suelta el botón, y el operador anuncia al siguiente. Los móviles no necesitan oírse entre ellos; solo necesitan oír a la base y respetar el orden. Ahora imagina que la base reparte la palabra ocho mil veces por segundo, y que cada móvil tiene el reloj sincronizado con la base al microsegundo.

Esa es la idea de **TDMA** (*Time Division Multiple Access*, acceso múltiple por división de tiempo): el tiempo de la subida se corta en pedazos y cada pedazo se le asigna a una sola ONT. Varias ONT comparten (acceso múltiple) la misma fibra porque se reparten el tiempo (división de tiempo).

En GPON, el tiempo de subida se organiza en **tramas** (*frames*) de **125 microsegundos**, el mismo ritmo de la bajada del capítulo 7: ocho mil tramas por segundo. Un microsegundo (µs) es una millonésima de segundo; 125 µs es unas mil veces menos de lo que dura un parpadeo.

¿Cuánto cabe en una trama de subida? La subida de GPON va a 1,24416 Gbps (gigabits por segundo, miles de millones de bits por segundo). En 125 µs eso da 155.520 bits, es decir, **19.440 bytes** por trama. Esos 19.440 bytes son todo lo que el puerto puede recibir de sus 64 casas en ese instante, y la OLT los reparte.

Un reparto típico de una trama de Las Acacias en la hora pico podría ser así:

| Casa | Qué hace | Turno en esta trama |
|---|---|---|
| 12 | Videollamada | unos 400 bytes |
| 13 | Sube fotos a la nube | unos 6.000 bytes |
| 15 | Juega en línea | unos 150 bytes |
| 3 a 61 | Casi nada: mensajes, avisos, control | unas decenas de bytes cada una, o ningún turno en esta trama |

Con turnos tan cortos y tan seguidos, cada casa habla muchas veces por segundo. La de la videollamada, por ejemplo, tiene turno en casi todas las tramas: su espera entre un turno y el siguiente es de 125 µs, mil veces menos de lo que una persona puede notar en una llamada. Por eso el TDMA es invisible para el cliente: comparte la fibra, pero su conexión se siente propia.

Este modo de trabajar tiene un precio que la bajada no tiene: **la subida necesita reloj**. Cada ONT tiene que saber con precisión de nanosegundos cuándo empieza cada trama, para empezar a hablar justo en el instante de su turno. Ese reloj lo toma de la bajada: las tramas de 125 µs que la OLT manda sin parar son, también, el tictac que sincroniza a todas las casas. Una ONT que pierde la señal de bajada pierde el reloj, y deja de hablar.

Ahora míralo en movimiento.

> **Laboratorio interactivo: Turnos en la fibra**
>
> Cinco ONT del puerto 3 quieren subir datos. Mueve cuánto quiere subir cada una y elige si hablan cuando quieren o por los turnos que reparte la OLT. Mira en las filas de arriba lo que transmite cada casa y, en la fila de abajo, lo que llega a la OLT: lo que se mezcla en rojo se pierde. La lectura cuenta cuántos datos llegan y cuántos se pierden. Prueba «Sin turnos» con poca carga y con mucha, y después «Con turnos».
>
> La trama está dibujada como 60 casillas de unos 2 µs. Cada ONT quiere subir más o menos lo mismo, con algo de variación al azar. Con turnos, la guarda entre ráfagas se dibuja exagerada: en la realidad dura unos 26 nanosegundos.
>
> Se usa en la página: https://aaramirez.github.io/gpon/08-la-subida-por-turnos.html#08-lab-1

## Ráfagas: la ONT enciende su láser solo en su turno

En la bajada, el láser de la OLT nunca se apaga: cuando no hay datos para nadie, manda relleno. En la subida es al revés. **El láser de cada ONT está apagado casi todo el tiempo** y se enciende solo durante su turno, para soltar un paquete de luz corto y volver a apagarse. A ese paquete se le llama **ráfaga** (*burst*), y a este modo de transmitir, **modo ráfaga** (*burst mode*).

Que el láser esté apagado de verdad es tan importante como que se encienda a tiempo. Un láser «apagado» siempre deja escapar un poquito de luz. Con una ONT no importa; con 64 sumadas en el splitter, ese poquito de cada una puede formar un fondo de luz que tape las ráfagas débiles. Por eso la norma de la capa física, la UIT-T G.984.2, fija cuánta luz puede emitir una ONT cuando no le toca hablar, y es muy poca.

### Cómo es una ráfaga por dentro

Una ráfaga no empieza con los datos. Antes van unos campos cortos que preparan al receptor de la OLT:

1. **El preámbulo** (*preamble*): una secuencia fija de unos y ceros que no lleva información. Sirve para que el receptor de la OLT ajuste su sensibilidad a la potencia de esta ráfaga y enganche su reloj al ritmo de esta ONT.
2. **El delimitador** (*delimiter*): un patrón de bits especial que dice «aquí empieza la ráfaga de verdad». Así la OLT sabe exactamente dónde cae el primer bit útil.
3. **La cabecera de la ráfaga**: un control de errores de la ráfaga anterior, el número de la ONT que habla y un byte con avisos rápidos de su estado.
4. **Los datos**, que pueden ser de uno o varios canales de esa ONT, uno detrás del otro, más los mensajes de control que la OLT le haya pedido.

Con los valores que la norma recomienda para la subida de 1,24416 Gbps, el preámbulo y el delimitador suman 64 bits, unos 8 bytes, y la cabecera, 3 bytes más. Cada ráfaga, sea grande o pequeña, paga esos bytes fijos antes de decir nada.

### El receptor que se acomoda a cada casa

Del lado de la OLT hay otra pieza especial: el **receptor de ráfagas** (*burst-mode receiver*). Un receptor común, como el de un enlace Ethernet entre dos equipos, recibe una luz continua y estable, y se ajusta a ella una sola vez. El de la OLT recibe una ráfaga de la casa 1, que está a 3,2 km, después una de la casa 512, que está a 4,6 km y quizás detrás de un empalme más, y después una de otra casa con un conector algo sucio. Cada ráfaga llega con **otra potencia**. Entre la más fuerte y la más débil de un mismo puerto puede haber más de 10 dB, es decir, una llega diez veces más brillante que la otra.

El receptor de ráfagas tiene que reajustarse en cada ráfaga, y tiene para hacerlo solo el tiempo del preámbulo: unas decenas de nanosegundos. Por eso los módulos ópticos de una OLT son piezas más caras y delicadas que los de un enlace común, como cuenta el capítulo 2 del curso [OLT](https://aaramirez.github.io/olt/02-chasis-y-tarjetas.html). Y por eso, también, el rango de potencias de las ONT importa en el diseño: si una casa llega demasiado fuerte y otra demasiado débil, el receptor no alcanza a acomodarse a las dos (el capítulo 6 lo usa para el presupuesto óptico).

*Diagrama: **Una trama de subida de 125 microsegundos, abierta.** Arriba, la trama completa de GPON, 19.440 bytes, con las ráfagas de cuatro casas una detrás de otra y, entre ellas, pequeños silencios. Abajo, una ráfaga ampliada, de izquierda a derecha: el tiempo de guarda, en el que el láser de la ONT anterior se apaga y el de esta se enciende; el preámbulo, con el que el receptor de la OLT ajusta su sensibilidad y su reloj; el delimitador, que marca el comienzo; la cabecera de la ráfaga, con el número de la ONT; y los datos de sus canales. Debajo de cada campo, su tamaño aproximado en bytes. La altura de cada ráfaga de arriba es su potencia al llegar: las casas más lejanas llegan más débiles.* ([ver el diagrama](https://aaramirez.github.io/gpon/08-la-subida-por-turnos.html#08-diagrama-4))

## El mapa de turnos que la OLT envía en cada trama

¿Cómo sabe cada ONT cuándo le toca? Se lo dice la OLT, en la bajada, al comienzo de cada trama de 125 µs. Ahí, en la cabecera que todas las ONT leen, viaja el **mapa de ancho de banda** (*bandwidth map*, **BWmap**): la lista de los turnos de subida de una trama.

El mapa no nombra casas sino canales. Cada ONT tiene una o varias filas de subida, que la norma llama **T-CONT** (*Transmission Container*, contenedor de transmisión), y cada T-CONT tiene un número propio en el puerto, el **Alloc-ID** (*Allocation Identifier*, identificador de asignación). Cada renglón del mapa dice, en esencia, tres cosas:

- **Quién**: el Alloc-ID del T-CONT que puede hablar.
- **Desde cuándo**: el instante de inicio, contado en bytes desde el comienzo de la trama de subida.
- **Hasta cuándo**: el instante final, también en bytes.

Además, unos indicadores cortos le piden cosas extra a la ONT en ese turno: que mande el preámbulo (si es el primer turno de su ráfaga), que agregue un mensaje de control o que informe cuántos datos tiene esperando.

Un mapa de Las Acacias, simplificado, podría decir:

| Alloc-ID | Casa | Desde el byte | Hasta el byte |
|---|---|---|---|
| 1302 | 12, videollamada | 12 | 411 |
| 1305 | 13, fotos a la nube | 440 | 6.439 |
| 1309 | 15, juego en línea | 6.468 | 6.617 |
| … | … | … | … |

Cada ONT lee el mapa entero, busca los Alloc-ID que son suyos y, cuando llega el byte de inicio, enciende el láser. Las demás lo ignoran. Los números de Alloc-ID, cuántos T-CONT tiene cada casa y qué servicio va en cada uno los configura la OLT; están en el capítulo 4 del curso [OLT](https://aaramirez.github.io/olt/04-gem-y-t-cont.html).

Hay un detalle sutil en la columna «desde el byte». Ese byte se cuenta en el reloj de cada ONT, y cada ONT está a una distancia distinta de la central: la luz de la casa del fondo tarda más en llegar que la de la casa de la entrada. Si las dos empezaran en el mismo instante de su propio reloj, no llegarían en el mismo instante a la OLT. El mapa solo funciona si, antes, la OLT midió la distancia de cada casa y le pidió que corrija su reloj. Esa medición, el **ranging**, es el tema completo del capítulo 9; aquí basta con saber que existe y que, gracias a ella, todas las casas leen el mismo mapa como si estuvieran a la misma distancia.

*Diagrama: **Un ciclo de la subida por turnos.** Cuatro participantes: la OLT, el splitter y las ONT de las casas 12 y 13; el tiempo corre hacia abajo. ① La OLT manda la trama de bajada con el mapa de turnos: Alloc-ID 1302 del byte 12 al 411, Alloc-ID 1305 del 440 al 6.439. ② El splitter la copia a las dos ONT, que leen el mapa y buscan sus números. ③ La ONT 12 enciende su láser en su turno y manda su ráfaga. ④ La ONT 13 espera al byte 440, manda la suya y agrega un informe de cuánto le queda por subir. ⑤ El splitter junta las dos ráfagas en la fibra común y llegan a la OLT una detrás de la otra, separadas por el tiempo de guarda. ⑥ Con los informes recibidos, la OLT arma el mapa de la trama siguiente. A la derecha, las fases: anunciar, transmitir y recibir, en 125 microsegundos.* ([ver el diagrama](https://aaramirez.github.io/gpon/08-la-subida-por-turnos.html#08-diagrama-3))

### Práctica (en el navegador): Haz la cuenta de una trama de subida en una hoja de cálculo

Vas a calcular cuánto de cada trama de subida se va en los bytes fijos de cada ráfaga, según cuántas casas hablen en ella. Abre una hoja de cálculo en línea (Google Sheets, Excel en línea o LibreOffice Calc); no hace falta compartir nada.

1. En A1 escribe `bytes por trama` y en B1 `=1244160000/8000/8` (debe dar 19.440).
2. En A2 escribe `bytes fijos por ráfaga` y en B2 `16` (guarda, preámbulo, delimitador y cabecera, redondeados).
3. En la columna D, de D2 a D7, escribe cuántas casas hablan en la trama: 1, 8, 16, 32, 64 y 128.
4. En E2 escribe `=D2*$B$2/$B$1` con formato de porcentaje y cópialo hasta E7: es la parte de la trama que se va en bytes fijos.
5. En F2 escribe `=($B$1-D2*$B$2)/D2` y cópialo: son los bytes de datos que le quedan a cada casa si se reparten la trama en partes iguales.

**Qué observar:** con una sola casa, los bytes fijos son casi nada; con 64 casas hablando en la misma trama, se lleva cerca del 5 % de la subida, y con 128, más del 10 %. Por eso la OLT no le da turno a cada casa en cada trama cuando no hace falta: a las que no tienen nada para subir les da turnos de vez en cuando, y a las que suben mucho, turnos largos. El reparto exacto es del DBA, en la última sección. Los 16 bytes son una aproximación: el tamaño real depende de lo que la OLT configure para el preámbulo y la guarda.

## Tiempos de guarda: el espacio entre un turno y el siguiente

Si miras de cerca el mapa de la sección anterior, verás que los turnos no están pegados: el de la casa 12 termina en el byte 411 y el de la 13 empieza en el 440. Ese hueco no es un descuido. Es el **tiempo de guarda** (*guard time*), el pequeño silencio entre una ráfaga y la siguiente.

El tiempo de guarda existe por tres razones:

- **El láser no se apaga en cero segundos.** Al terminar su turno, el láser de la casa 12 tarda unos nanosegundos en apagarse del todo, y el de la casa 13 tarda otros tantos en encenderse y estabilizarse. Si los turnos estuvieran pegados, la cola de luz de una se montaría sobre la cabeza de la otra.
- **Las distancias no se corrigen a la perfección.** El ranging del capítulo 9 es muy preciso, pero no exacto, y la fibra cambia un poco con la temperatura. La guarda absorbe esos pequeños desajustes.
- **El receptor necesita separar.** Entre una ráfaga fuerte y una débil, el receptor de la OLT necesita un instante para «olvidar» la potencia de la anterior antes de ajustarse a la siguiente.

¿Cuánto mide? La norma recomienda para GPON un tiempo de guarda de 32 bits, unos **26 nanosegundos**. Para tener una idea: en 26 nanosegundos la luz recorre apenas unos cinco metros de fibra. Es un silencio diminuto, pero sin él la subida no funcionaría.

Sumando todo lo fijo de una ráfaga, la guarda, el preámbulo, el delimitador y la cabecera, cada turno cuesta unos 15 bytes de la trama, como hiciste en la hoja de cálculo. Por eso hay una tensión de diseño: **muchos turnos cortos** hacen que cada casa espere poco, lo que es bueno para la voz y los juegos, pero gastan más trama en bytes fijos; **pocos turnos largos** aprovechan mejor la trama, pero hacen esperar más a cada casa. La OLT busca el equilibrio en cada trama.

> **Laboratorio interactivo: La ONT que no se calla**
>
> El puerto 3 funciona bien: cinco ONT hablan por turnos. Elige una ONT y una falla: un láser que se queda encendido siempre o una ONT que habla corrida, fuera de su turno. Mira qué ráfagas llegan dañadas a la OLT y cuántas casas quedan sin servicio. Después busca a la culpable: desconecta las ONT una por una en la caja y mira cuándo vuelve el servicio.
>
> Desconecta acometidas en la caja de la calle, una por una, para encontrar a la culpable:
>
> En una OLT moderna, la búsqueda la hace el propio equipo: calla a las ONT una por una y mira cuándo desaparece la luz que sobra. Si el láser está tan dañado que no obedece, solo queda desconectarlo en la calle, como aquí.
>
> Se usa en la página: https://aaramirez.github.io/gpon/08-la-subida-por-turnos.html#08-lab-2

### Cuando una ONT no respeta su turno

El laboratorio muestra la falla más temida de la subida. Una ONT con el láser dañado, o con un software defectuoso, empieza a emitir luz fuera de su turno. Se le llama **ONT rebelde** (*rogue ONT*). Hay dos formas típicas:

- **El láser que no se apaga.** La ONT emite luz todo el tiempo. Su luz se suma a la de todas las ráfagas del puerto, el receptor de la OLT ve un fondo de luz constante y no entiende a nadie. **Se cae el puerto entero**: las 64 casas, a la vez.
- **La ONT corrida.** Emite en momentos equivocados: un poco antes, un poco después, o en el turno de otra. Pisa a una o a varias vecinas, que empiezan a tener errores o a caerse a intervalos, sin que su propio equipo tenga nada malo.

Desde la fibra, la falla tiene una firma clara: **muchas ONT del mismo puerto caen juntas**, y no hay ningún corte en la calle. Una fibra cortada daría un patrón parecido, pero con la luz de bajada ausente; con una ONT rebelde, la bajada llega bien y lo que falla es la subida de todas.

Encontrar a la culpable es difícil justamente porque se calla cuando le preguntan: no tiene nada de raro que la delate en el mapa de turnos. La UIT-T le dedicó a este problema un documento propio, el suplemento G.Sup49, con formas de prevenirlo, detectarlo y aislarlo. Las OLT actuales buscan a la rebelde abriendo momentos de silencio en los que nadie debería hablar y probando a callar a las ONT una por una; cuando la encuentran, le ordenan apagar su láser. Si el láser está tan dañado que no obedece, solo queda ir a la caja de la calle y desconectar su acometida. Cómo la OLT detecta y alarma una ONT rebelde está en los capítulos 10 y 11 del curso [OLT](https://aaramirez.github.io/olt/11-vigilar-la-olt.html).

> **Un caso real.** Un operador FTTH de la región tuvo durante una semana un puerto que se caía entero por la noche, durante unos minutos, y volvía solo. La fibra medía bien y la OLT no tenía fallas. El patrón dio la pista: las 60 casas del puerto caían exactamente a la vez, con la luz de bajada presente en todas. Era una ONT rebelde que, al calentarse, dejaba el láser encendido. La OLT de ese momento no tenía detección automática, así que un técnico fue a las cajas del sector y, coordinado por teléfono con el NOC, desconectó las acometidas una por una hasta que el puerto volvió. Cambiaron esa ONT y el problema desapareció. Desde entonces, el operador exige en sus compras la detección automática de ONT rebeldes y documenta qué acometida corresponde a cada puerto de cada caja, para que la búsqueda tome minutos y no horas.

## Quién decide cuánto turno le toca a cada uno

Hasta aquí vimos **cómo** se turnan las casas: el mapa, las ráfagas y la guarda. Falta la pregunta de **cuánto**: por qué en una trama la casa 13 recibe 6.000 bytes y la 15 solo 150. Esa decisión la toma la OLT con el **DBA** (*Dynamic Bandwidth Allocation*, asignación dinámica de ancho de banda), un reparto que se ajusta cientos de veces por segundo según cuánto tiene cada casa esperando y qué servicio no puede esperar.

Desde la fibra se ven dos huellas del DBA. La primera ya la viste en el diagrama del ciclo: algunas ráfagas llevan un **informe** de cuántos datos tiene esperando la ONT, y el mapa siguiente lo refleja. La segunda es que los turnos cambian de tamaño de una trama a otra, aunque el mapa siga la misma forma.

Cómo se arma el reparto, con sus tipos de T-CONT, su orden de prioridad, la voz primero y el resto según la demanda, es configuración de la OLT y tiene su capítulo propio: [DBA: repartir los turnos según la demanda](https://aaramirez.github.io/olt/05-dba.html), en el curso «OLT». Allí también está qué siente el cliente cuando el puerto está lleno en la hora pico.

> **En la práctica.** Para atención y para el NOC, la subida por turnos se traduce en dos reglas de diagnóstico. La primera: si una sola casa tiene la subida lenta y sus vecinos del mismo puerto no, el problema es de esa casa (su plan, su equipo, su Wi-Fi), no de los turnos. La segunda: si muchas casas del mismo puerto caen o tienen errores a la vez y la luz de bajada llega bien, hay que pensar en una ONT rebelde antes que en la fibra, y pedir el listado de qué ONT cayeron y en qué orden. Mandar un camión a buscar un corte que no existe es el error caro de este capítulo.

La idea con la que cierra este capítulo es la regla de convivencia de toda la subida: **una fibra compartida en la subida funciona porque nadie habla fuera de su turno; una sola ONT que lo hace tumba a todas.**

### Pruébate

- **¿Por qué no pueden dos ONT transmitir al mismo tiempo por la misma PON?**
  Respuesta: Porque el splitter suma sus luces en la fibra hacia la central y al receptor de la OLT le llega una sola luz mezclada: no se puede separar después, y se pierden las dos transmisiones.
- **¿Por qué las ONT no pueden escuchar antes de hablar, como hace el Wi-Fi?**
  Respuesta: Porque no se oyen entre sí: el splitter manda la luz de subida hacia la central, no hacia las otras casas. La única que oye a todas es la OLT, y por eso es ella la que reparte los turnos.
- **¿Cuánto dura una trama de subida en GPON y cuántos bytes caben?**
  Respuesta: 125 microsegundos, ocho mil por segundo; a 1,24416 Gbps caben 19.440 bytes por trama.
- **¿Qué dice cada renglón del mapa de turnos?**
  Respuesta: Qué T-CONT habla (su Alloc-ID), desde qué byte de la trama y hasta cuál, más unos indicadores que piden, por ejemplo, que la ONT mande el preámbulo o un informe de cuánto tiene esperando.
- **¿Para qué sirve el preámbulo de una ráfaga?**
  Respuesta: Para que el receptor de la OLT ajuste su sensibilidad a la potencia de esa ráfaga y enganche su reloj al de esa ONT, porque cada casa llega con otra potencia.
- **Un puerto entero cae por la noche y vuelve solo; la luz de bajada llega bien a todas las casas. ¿Qué sospechas?**
  Respuesta: Una ONT rebelde: un láser que queda encendido fuera de su turno y tapa las ráfagas de todas las demás.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona un fotodiodo, la pieza que convierte la luz en corriente eléctrica en el receptor de la OLT?
   Pista: busca «fotodiodo PIN y APD en comunicaciones ópticas».
2. ¿Qué es la relación de extinción de un láser y por qué importa en una PON con muchas ONT?
   Pista: busca «extinction ratio laser optical transmitter».
3. ¿Qué otras formas de compartir un medio existen además de turnos de tiempo, como repartir colores o códigos?
   Pista: busca «FDMA CDMA WDMA comparación».
4. ¿Cómo reparte los turnos de subida un cablemódem en una red de cable coaxial, que también comparte un medio entre muchas casas?
   Pista: busca «DOCSIS upstream MAP minislots».
5. ¿Por qué la subida de GPON es la mitad de la bajada, y qué cambió en las normas simétricas como XGS-PON?
   Pista: busca «GPON asymmetric upstream 1.25 Gbps reason».

### Para saber más

- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [DBA: repartir los turnos según la demanda, capítulo 5 del curso OLT](https://aaramirez.github.io/olt/05-dba.html) · lectura
- [Recomendación UIT-T G.984.3: la capa de convergencia de transmisión de GPON, con las tramas y los turnos](https://www.itu.int/rec/T-REC-G.984.3) · norma
- [Suplemento UIT-T G.Sup49: consideraciones sobre las ONU rebeldes (inglés)](https://www.itu.int/rec/T-REC-G.Sup49) · referencia
- [Acceso múltiple por división de tiempo (Wikipedia)](https://es.wikipedia.org/wiki/Acceso_m%C3%BAltiple_por_divisi%C3%B3n_de_tiempo) · lectura
