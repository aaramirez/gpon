---
titulo: "Ranging: medir la distancia para que los turnos encajen"
curso: "GPON: la red óptica pasiva"
posicion: "Capítulo 09 de 13"
url: https://aaramirez.github.io/gpon/09-ranging.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ranging: medir la distancia para que los turnos encajen

*La casa de la entrada de Las Acacias está a 3,2 km de fibra y la del fondo, a 4,6. Parece poco, pero para turnos de microsegundos es un abismo. Antes de dejar hablar a una ONT, la OLT mide cuánto tarda su luz en ir y volver y le dice cuánto esperar, para que todas las casas lleguen a tiempo como si estuvieran a la misma distancia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/09-ranging.html.

Es la primera semana de instalaciones en Las Acacias. Por la mañana, una técnica de Fibra Ejemplo conecta la ONT de la casa 1, en la entrada del barrio; por la tarde, la de la casa 512, al fondo. Las dos ONT son idénticas, salen de la misma caja y se configuran igual. Pero la OLT, en la central, las trata distinto desde el primer segundo: a la de la entrada le dice «cuando te toque, espera 168 microsegundos antes de hablar»; a la del fondo, «espera 154».

Mientras tanto, ventas pregunta si se puede conectar al mismo puerto una granja que está a 24 km de la central, junto a la carretera. La respuesta de ingeniería es «no en ese puerto», y la razón no es solo la luz que llega, sino el tiempo que tarda en llegar.

El capítulo 8 mostró que la subida funciona por turnos y que cada ONT empieza a hablar en el byte que le indica el mapa. Dejó una pregunta pendiente: ¿cómo puede un mapa único servir para casas que están a distancias distintas? Este capítulo la responde. Se llama **ranging** (medición de distancia), y sin él los turnos no encajarían nunca.

## Por qué importa la distancia: la luz tarda unos 5 microsegundos por kilómetro

La luz es lo más rápido que existe: en el vacío recorre unos 300.000 km por segundo. Dentro del vidrio de una fibra va más lenta, a unos 204.000 km por segundo, porque el vidrio la frena; la medida de ese frenado es el **índice de refracción** (*refractive index*), que en la fibra de las redes es de alrededor de 1,47. Dicho al revés: **la luz tarda unos 4,9 microsegundos en recorrer un kilómetro de fibra**. En este capítulo redondeamos a 5.

Cinco microsegundos parece nada. Pero recuerda las escalas del capítulo 8: una trama de subida dura 125 µs, y en un microsegundo pasan unos 1.244 bits de subida, unos 155 bytes. Con esos números, las distancias de Las Acacias se ven así:

| Casa | Fibra hasta la central | Ida | Ida y vuelta | En bytes de subida |
|---|---|---|---|---|
| Casa 1, la más cercana | 3,2 km | 16 µs | 32 µs | unos 5.000 |
| Casa 512, la más lejana | 4,6 km | 23 µs | 46 µs | unos 7.150 |
| Diferencia | 1,4 km | 7 µs | 14 µs | unos 2.180 |

La última columna es la que importa. Entre la casa más cercana y la más lejana del barrio hay una diferencia de 14 µs de ida y vuelta, el equivalente a unos 2.180 bytes de la trama de subida. El turno completo de la videollamada de la casa 12 en el capítulo 8 era de 400 bytes. Si la OLT no supiera a qué distancia está cada casa, la ráfaga de una caería varios turnos más allá de donde debía, encima de la de otra.

¿Por qué ida y vuelta? Porque el turno se anuncia en la bajada y se cumple en la subida. La ONT de la casa 512 se entera del mapa 23 µs después de que la OLT lo manda, y su ráfaga tarda otros 23 µs en llegar a la central. Para la OLT, todo lo que hace esa casa llega 46 µs tarde respecto de su reloj. A ese tiempo se le llama **retardo de ida y vuelta** (*round-trip delay*, RTD).

*Diagrama: **Los mismos turnos, sin medir y midiendo la distancia.** Arriba, la OLT asigna tres turnos seguidos a tres casas: a 1 km, a 10 km y a 18 km. Sin ranging, cada ráfaga llega a la OLT corrida según su distancia: la de 1 km casi a tiempo, la de 10 km 100 µs tarde y la de 18 km 180 µs tarde, encima de turnos ajenos; donde se pisan, en rojo, se pierden. Abajo, con ranging: cada casa espera un retardo distinto antes de hablar (barra gris, larga para la cercana y corta para la lejana), y las tres ráfagas llegan una detrás de otra, en el lugar exacto que marcaba el mapa.* ([ver el diagrama](https://aaramirez.github.io/gpon/09-ranging.html#09-diagrama-1))

## La analogía del coro

> **Imagínalo así.** Piensa en un coro que canta en un estadio enorme, con el director en el escenario y los cantantes repartidos por las gradas: unos en primera fila, otros al fondo, a cien metros. El sonido tarda casi un tercio de segundo en recorrer esos cien metros. Si todos empezaran a cantar justo cuando ven la mano del director, al escenario llegarían primero las voces de adelante y después las de atrás, y el canto sonaría como un eco desordenado. Un buen director hace una prueba antes del concierto: pide a cada cantante que diga «la» cuando él baje la mano y mide cuánto tarda en oírlo. Después les da a todos una instrucción personal: a los de adelante, «esperen un momento antes de empezar»; a los del fondo, «empiecen apenas vean la mano». Así, en el escenario, todas las voces se oyen juntas, como si el coro entero estuviera a la misma distancia.

La traducción a la PON es directa:

| En el estadio | En la PON |
|---|---|
| El director en el escenario | La OLT, en la central |
| Los cantantes en las gradas | Las ONT, cada una a su distancia |
| El sonido que tarda en llegar | La luz que tarda unos 5 µs por kilómetro |
| La prueba del «la» antes del concierto | El ranging: la OLT mide el ida y vuelta de cada ONT |
| La instrucción personal de esperar | El **retardo de ecualización** de cada ONT |
| Todas las voces se oyen juntas | Todas las ráfagas llegan a la OLT donde dice el mapa |

Hay una diferencia con el coro: el director de la analogía mide una vez antes del concierto. La OLT mide cuando cada ONT se conecta, y después sigue vigilando durante todo el servicio, como verás en la sección sobre cuándo se repite la medición.

## Medir el ida y vuelta y calcular el retardo de ecualización

### La idea: igualar a todos con la casa más lejana posible

La OLT no puede acelerar la luz de las casas lejanas. Lo que sí puede hacer es **frenar a las cercanas**. Elige un tiempo objetivo, igual para todas las ONT del puerto, un poco mayor que el ida y vuelta de la casa más lejana que podría existir en ese puerto. Para un puerto pensado hasta 20 km, ese objetivo ronda los 200 µs. Después le pide a cada ONT que, antes de hablar, espere la diferencia entre ese objetivo y su propio ida y vuelta.

A esa espera se le llama **retardo de ecualización** (*equalization delay*, EqD). La cuenta es una resta:

**retardo de ecualización = tiempo objetivo − ida y vuelta de esa ONT**

Con un objetivo de 200 µs, las dos casas del comienzo del capítulo quedan así:

- Casa 1, a 3,2 km: ida y vuelta de 32 µs, espera de **168 µs**.
- Casa 512, a 4,6 km: ida y vuelta de 46 µs, espera de **154 µs**.

Para las dos, la suma de espera más ida y vuelta da lo mismo: 200 µs. Desde la OLT, las dos parecen estar a 20 km, a la misma distancia virtual. Por eso el mismo mapa de turnos del capítulo 8 sirve para todas: cuando el mapa dice «byte 440», cada ONT cuenta ese byte en su reloj ya corrido por su espera, y la ráfaga llega a la central exactamente en el byte 440 de la trama que la OLT está escuchando.

*Diagrama: **Todas a la misma distancia virtual.** Tres barras horizontales, una por casa: a 3,2 km, a 4,6 km y a 18 km. Cada barra se divide en dos tramos: el ida y vuelta de la luz, en naranja, que crece con la distancia (32, 46 y 180 µs), y el retardo de ecualización que la OLT le asigna, en gris, que se achica con la distancia (168, 154 y 20 µs). Las tres barras terminan en la misma línea vertical, el tiempo objetivo de 200 µs: para la OLT, las tres casas están a la misma distancia.* ([ver el diagrama](https://aaramirez.github.io/gpon/09-ranging.html#09-diagrama-3))

¿Con cuánta precisión? El retardo de ecualización se expresa en bits de la subida, y un bit de GPON dura unos 0,8 nanosegundos. En ese tiempo la luz recorre unos 16 centímetros de fibra. Es decir: **la OLT ajusta la posición de cada casa con una precisión de centímetros**, aunque esté a kilómetros. Es lo que permite que los tiempos de guarda entre ráfagas del capítulo 8 sean de apenas 26 nanosegundos.

### Cómo mide la OLT el ida y vuelta

Medir el ida y vuelta de una ONT nueva tiene una dificultad: la OLT todavía no sabe dónde va a caer su respuesta. Si le diera un turno normal, en medio del tráfico de las otras 63 casas, la respuesta podría caer encima de cualquiera. La solución es abrir un silencio.

Los mensajes que se usan viajan por el canal de control básico de la PON, el **PLOAM** (*Physical Layer Operations, Administration and Maintenance*, operación, administración y mantenimiento de la capa física), y la secuencia, simplificada, es esta:

1. **La OLT abre una ventana de silencio** (*quiet window*): durante un rato no le da turno de subida a ninguna ONT que ya esté funcionando.
2. **Pregunta quién es nuevo.** En la bajada, publica un turno abierto «para cualquiera que todavía no tenga número».
3. **La ONT nueva responde con su número de serie.** Para que dos ONT nuevas no respondan exactamente a la vez, cada una agrega una demora al azar antes de contestar.
4. **La OLT le asigna un número de ONT en el puerto**, el **ONU-ID** (*ONU Identifier*, identificador de la ONU).
5. **Abre otra ventana de silencio y le pide a esa ONT, por su número, que responda.** Esta vez no hay demora al azar.
6. **La ONT responde** y la OLT mide con precisión cuánto tardó la respuesta en llegar: ese es su ida y vuelta.
7. **La OLT calcula el retardo de ecualización y se lo envía.**
8. **La ONT lo aplica** y, desde ese momento, recibe turnos normales en el mapa como todas las demás.

*Diagrama: **El ranging de una ONT nueva, mensaje por mensaje.** Tres participantes: la OLT, las ONT que ya están funcionando y la ONT nueva de la casa 512; el tiempo corre hacia abajo. ① La OLT abre una ventana de silencio: las ONT en servicio no reciben turno. ② Publica un turno abierto para equipos nuevos. ③ La ONT nueva responde con su número de serie tras una demora al azar. ④ La OLT le asigna el número 37 en el puerto. ⑤ Abre otra ventana de silencio y le pide respuesta por su número. ⑥ La ONT responde y la OLT mide 46 µs de ida y vuelta. ⑦ La OLT le envía su retardo de ecualización: 154 µs. ⑧ La ONT entra en servicio y aparece en el mapa de turnos con las demás. A la derecha, las fases: buscar, numerar, medir y corregir. Todos los mensajes son del canal de control PLOAM.* ([ver el diagrama](https://aaramirez.github.io/gpon/09-ranging.html#09-diagrama-2))

La ventana de silencio tiene un costo que conviene ver: mientras está abierta, **nadie más del puerto sube nada**. Por eso la OLT no la abre todo el tiempo, sino cada cierto intervalo, cuando busca equipos nuevos, y por eso su tamaño importa. De ese tamaño se trata la sección siguiente.

Ahora mide tú. Mueve las casas y mira cómo cambia la espera de cada una.

> **Laboratorio interactivo: Simulador de ranging**
>
> Tres ONT del mismo puerto. Mueve la distancia de cada una entre 1 y 20 km y apaga o enciende el ranging. Arriba, el turno que la OLT les asignó; en el medio, cuándo llega cada ráfaga a la OLT; abajo, la espera que la OLT le asigna a cada casa. Empieza con el ranging apagado y las tres a distancias distintas; después enciéndelo y mira cómo las tres ráfagas caen en su lugar.
>
> La luz tarda 5 µs por kilómetro (10 µs de ida y vuelta). El tiempo objetivo del puerto es de 200 µs, el ida y vuelta de una casa a 20 km. Cada turno dura 40 µs para que se vea; uno de verdad suele ser mucho más corto.
>
> Se usa en la página: https://aaramirez.github.io/gpon/09-ranging.html#09-lab-1

### Práctica (en la terminal): Mide un ida y vuelta de verdad y conviértelo en kilómetros

El comando `ping` hace lo mismo que la OLT con una ONT nueva: manda un mensaje corto, espera la respuesta y mide cuánto tardó el ida y vuelta. Vas a medirlo hasta un servidor público y a convertir el resultado en kilómetros de fibra. Solo se mandan cuatro mensajes pequeños.

```
# Windows
ping -n 4 1.1.1.1

# macOS y Linux
ping -c 4 1.1.1.1
```

1. Anota el tiempo promedio (en Windows, «Media»; en macOS y Linux, el segundo número de la línea `min/avg/max`), en milisegundos.
2. Conviértelo en distancia máxima: divide el promedio entre 2 (solo ida) y multiplica por 204, los kilómetros que la luz recorre en fibra en un milisegundo. Por ejemplo, 20 ms dan como mucho 2.040 km de fibra.
3. Ahora haz la cuenta al revés para Las Acacias: los 4,6 km de la casa más lejana son 0,046 ms de ida y vuelta.

**Qué observar:** el ida y vuelta de `ping` se mide en milisegundos, y el de una PON, en microsegundos: mil veces menos. Lo que mide `ping` incluye la PON, pero también el router de tu casa, los equipos del operador, la distancia hasta el servidor y el tiempo que cada equipo tarda en procesar el mensaje; por eso la distancia que calculas es un máximo, no la real. La OLT, en cambio, mide solo la fibra hasta cada casa, con precisión de centímetros. El servidor `1.1.1.1` suele estar en una ciudad cercana a ti, así que el resultado cambia según dónde estés; si tu red bloquea `ping`, verás «tiempo de espera agotado» y la práctica no sirve desde esa red.

## Distancia máxima y distancia diferencial: la casa más cerca y la más lejos del mismo puerto

Dos números de la norma GPON aparecen en todas las hojas de datos y conviene no confundirlos.

**La distancia máxima** (*maximum reach*) es hasta dónde puede estar la casa más lejana. La recomendación UIT-T G.984.1 define dos versiones de ella. Una es física: con las clases ópticas comunes y una división de 1:64, la luz alcanza hasta unos **20 km** de fibra, y eso lo decide el presupuesto óptico del capítulo 6. La otra es lógica: el protocolo, con sus contadores y sus retardos, admite casas hasta a **60 km**, una distancia que solo se aprovecha con equipos que amplifican la luz en el camino, como los extensores de alcance de la norma G.984.6.

**La distancia diferencial** (*differential reach*) es la diferencia entre la casa más cercana y la más lejana **del mismo puerto**. En GPON es de **20 km** como máximo. Ese límite no sale de la luz sino del ranging, por la ventana de silencio.

### Por qué la ventana de silencio pone el límite

Cuando la OLT busca una ONT nueva, no sabe a qué distancia está. Su respuesta puede llegar en cualquier momento entre el ida y vuelta de la casa más cercana posible y el de la más lejana posible, más la demora al azar. La ventana de silencio tiene que cubrir todo ese rango; si no, la respuesta podría caer fuera de la ventana, encima del tráfico de otra casa, y perderse.

Con 20 km de diferencia, el rango de ida y vuelta es de unos 200 µs, y con la demora al azar la ventana ronda las dos tramas de subida. Cada vez que la OLT busca equipos nuevos, el puerto entero pierde ese tiempo de subida. Si se permitieran 40 km de diferencia, la ventana se duplicaría. La norma fijó 20 km como el equilibrio entre la libertad de diseño y la capacidad que se pierde en cada búsqueda.

*Diagrama: **La ventana de silencio y la distancia diferencial.** Una regla de distancias de 0 a 40 km, con la OLT a la izquierda. El puerto está configurado para casas entre 0 y 20 km: la ventana de silencio, en gris, cubre los ida y vuelta de 0 a 200 µs más la demora al azar. Las casas de Las Acacias, entre 3,2 y 4,6 km, caen dentro de la ventana con mucho espacio. La granja a 24 km cae afuera: su respuesta llega cuando la ventana ya se cerró, encima de las ráfagas de otras casas, y la OLT no la reconoce. Debajo, la misma regla con un puerto configurado para casas entre 10 y 30 km: la granja entra, pero ahora quedan afuera las casas del barrio.* ([ver el diagrama](https://aaramirez.github.io/gpon/09-ranging.html#09-diagrama-4))

### La granja a 24 km

Volvamos a la pregunta de ventas. La granja está a 24 km de fibra; la casa más cercana del puerto de Las Acacias, a 3,2 km. La diferencia es de 20,8 km: **más que la distancia diferencial**. Con el puerto configurado de 0 a 20 km, la respuesta de la granja llegaría después de cerrada la ventana de silencio, y su ONT se quedaría para siempre intentando presentarse.

Las OLT permiten correr la ventana: configurar un puerto para casas entre, por ejemplo, 10 y 30 km. Pero en ese puerto ya no entrarían las casas del barrio, que están a menos de 10 km. Y aunque la granja tuviera un puerto propio, hay que pasar la otra prueba: con 24 km de fibra y la división de Las Acacias, la luz no alcanza en la clase B+ (el capítulo 6 hace la cuenta). La respuesta de ingeniería fue un puerto aparte, con una división menor y un módulo de clase más alta, configurado para la distancia de la granja.

La configuración del rango de distancias de cada puerto, junto con el resto de los parámetros del puerto, se hace en la OLT; sus comandos están en el curso [OLT](https://aaramirez.github.io/olt/temario.html). Lo que este curso aporta es la razón física: **una PON puede tener casas lejanas, pero no casas demasiado lejos unas de otras en el mismo puerto**.

> **Laboratorio interactivo: Fuera de alcance**
>
> La OLT busca una ONT nueva con una ventana de silencio. Elige para qué rango de distancias está configurado el puerto y mueve la ONT nueva entre 0 y 40 km. Mira en la línea de tiempo dónde cae su respuesta: dentro de la ventana, la OLT la mide y la ONT entra; fuera, cae sobre el tráfico de las otras casas y la ONT sigue intentando. Empieza con la ONT a 4 km, llévala a 24 km y después prueba el rango de 10 a 30 km.
>
> Simplificado: la luz tarda 10 µs por kilómetro de ida y vuelta, la demora al azar va de 0 a 48 µs y la respuesta de la ONT dura unos 10 µs. Aquí solo se mira el tiempo; si la luz alcanza a esa distancia es otra prueba, la del presupuesto óptico (capítulo 6).
>
> Se usa en la página: https://aaramirez.github.io/gpon/09-ranging.html#09-lab-2

## Cuándo se repite la medición y qué pasa si cambia

### Al encenderse, siempre

El ranging completo se hace **cada vez que una ONT entra al puerto**: la primera instalación, pero también cada vez que se enciende después de un corte de energía, cuando se reinicia, cuando vuelve la luz después de un corte de fibra o cuando alguien la desconecta y la vuelve a conectar. La OLT no confía en la medición anterior: la fibra pudo cambiar. Después de un corte reparado con un empalme nuevo, por ejemplo, la fibra puede tener unos metros más o menos que antes.

Por eso, cuando se corta una fibra troncal y se repara, las 64 casas del puerto vuelven a entrar casi a la vez, y la OLT tiene que medirlas una por una. El servicio vuelve en minutos, no en un instante, y no es una falla: es el ranging de todas.

### En servicio, vigilando la deriva

Una vez en servicio, la ONT no se vuelve a medir con ventanas de silencio, pero la OLT la sigue mirando. Sabe en qué byte exacto debería empezar cada ráfaga; si la ve llegar un poco antes o un poco después, la distancia cambió. A ese corrimiento lento se le llama **deriva** (*drift*).

La causa más común es la **temperatura**. El vidrio se dilata con el calor y su índice de refracción cambia un poco, así que la luz tarda algo más en una fibra caliente. En un tramo aéreo, colgado de los postes al sol, la diferencia entre el mediodía y la madrugada puede ser de varios nanosegundos: varios bits de la subida. No es mucho, pero si se acumula, la ráfaga empieza a comerse el tiempo de guarda.

La OLT corrige la deriva sobre la marcha: cuando el corrimiento pasa de un umbral, le manda a la ONT un retardo de ecualización nuevo, sin cortar el servicio. Si el corrimiento es tan grande que la ráfaga ya pisa a una vecina, la OLT levanta una alarma, saca a esa ONT del servicio y la vuelve a medir desde cero.

> **En la práctica.** El ranging deja un dato que vale oro en la operación: **la OLT sabe a cuántos metros de fibra está cada ONT**. Muchas OLT lo muestran en su gestor como «distancia de la ONT». Sirve para tres cosas. Para la planta, porque si la OLT dice 4.612 m y el plano dice que esa casa está a 3,2 km, el plano está mal o la casa está en otro puerto. Para el diagnóstico, porque si una ONT que siempre estuvo a 4,6 km aparece de golpe a 4,8, alguien rehízo un empalme con una reserva de fibra distinta. Y para el fraude, porque una ONT que «se mudó» a otra casa del mismo puerto aparece a otra distancia aunque tenga el mismo número de serie.

> **Un caso real.** Un operador FTTH de la región tenía en un pueblo un puerto que funcionaba bien de día y por la noche perdía unas pocas ONT, siempre las mismas, que volvían a entrar solas al rato. La potencia de luz era buena. El gestor de la OLT mostró la pista: esas ONT eran las más lejanas del puerto y colgaban de un tramo aéreo largo, y la alarma de deriva aparecía al caer la tarde. El problema estaba en la configuración: el puerto tenía un rango de distancias muy ajustado, y la deriva de la fibra al enfriarse empujaba esas ONT al borde. Ampliar el rango del puerto resolvió el síntoma; el operador, además, agregó la distancia medida de cada ONT a sus reportes de planta, y así encontró otras casas cuyo plano no coincidía con la fibra real.

## El ranging dentro de la activación de la ONT

El ranging no ocurre solo: es un paso de una secuencia más larga, la **activación** (*activation*) de la ONT, que va desde que la caja se enciende hasta que el cliente navega. La norma describe esa secuencia como una serie de **estados** de la ONT: esperando la señal, presentando su número de serie, midiendo su distancia, en servicio, y algunos estados de emergencia. El ranging es uno de esos estados, justo entre «me presento» y «estoy en servicio».

Lo que pasa antes y después del ranging es del curso [ONT](https://aaramirez.github.io/ont/temario.html): cómo la ONT encuentra la señal de bajada, cómo la OLT la autoriza por su número de serie o por un identificador lógico que el técnico carga, el **LOID** (*Logical ONU Identifier*, identificador lógico de la ONU), y cómo recibe su configuración. Del lado de la OLT, cómo se dan de alta esas autorizaciones es del capítulo 9 del curso [OLT](https://aaramirez.github.io/olt/09-aprovisionamiento.html). Este capítulo se quedó con la parte que pertenece a la fibra: medir el tiempo de la luz.

La idea con la que cierra este capítulo es la que hace posible toda la subida: **la OLT compensa la distancia de cada casa para que todas lleguen a tiempo, como si estuvieran a la misma distancia.**

### Pruébate

- **¿Cuánto tarda la luz en recorrer un kilómetro de fibra, y por qué es más lenta que en el vacío?**
  Respuesta: Unos 5 microsegundos (4,9 para ser exactos), porque el vidrio la frena: su índice de refracción es de alrededor de 1,47.
- **¿Qué es el retardo de ecualización y cómo se calcula?**
  Respuesta: Es la espera que la OLT le asigna a cada ONT antes de hablar; se calcula como un tiempo objetivo igual para todas menos el ida y vuelta de esa ONT. Así, espera más ida y vuelta da lo mismo para todas las casas.
- **Con un objetivo de 200 µs, ¿qué retardo de ecualización le toca a una casa a 10 km?**
  Respuesta: Su ida y vuelta es de unos 100 µs, así que le tocan unos 100 µs de espera.
- **¿Por qué la OLT abre una ventana de silencio para medir una ONT nueva?**
  Respuesta: Porque todavía no sabe a qué distancia está ni cuándo llegará su respuesta; si no silenciara a las demás, la respuesta podría caer encima del tráfico de otra casa.
- **¿Qué diferencia hay entre la distancia máxima y la distancia diferencial?**
  Respuesta: La máxima es hasta dónde puede estar la casa más lejana (unos 20 km por la luz, hasta 60 km para el protocolo); la diferencial es la diferencia entre la casa más cercana y la más lejana del mismo puerto, 20 km como máximo en GPON, por el tamaño de la ventana de silencio.
- **Después de reparar un corte de fibra troncal, el servicio de las 64 casas vuelve en unos minutos y no al instante. ¿Por qué?**
  Respuesta: Porque cada ONT que vuelve a ver la luz tiene que pasar de nuevo por el ranging, y la OLT las mide una por una.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el índice de refracción y por qué cambia con la temperatura y con el color de la luz?
   Pista: busca «índice de grupo fibra óptica dispersión cromática».
2. ¿Cómo hace un receptor GPS para calcular su posición midiendo tiempos de llegada de señales, y qué tiene en común con el ranging?
   Pista: busca «GPS trilateración tiempo de vuelo».
3. ¿Cómo funciona un extensor de alcance de PON y qué agrega en el camino?
   Pista: busca «ITU-T G.984.6 reach extender OEO».
4. ¿Cómo sincronizan su reloj las antenas móviles a través de la fibra, y por qué les importa que la ida y la vuelta tarden lo mismo?
   Pista: busca «PTP IEEE 1588 asimetría de la fibra».
5. ¿Cómo se mide la distancia en una red de cable coaxial o en una red móvil, donde también hay equipos a distancias distintas que hablan por turnos?
   Pista: busca «timing advance LTE» y «DOCSIS ranging».

### Para saber más

- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [Recomendación UIT-T G.984.1: GPON, características generales, con el alcance y la distancia diferencial](https://www.itu.int/rec/T-REC-G.984.1) · norma
- [Recomendación UIT-T G.984.3: la capa de convergencia de transmisión de GPON, con el ranging](https://www.itu.int/rec/T-REC-G.984.3) · norma
- [Recomendación UIT-T G.984.6: extensión del alcance de GPON](https://www.itu.int/rec/T-REC-G.984.6) · norma
- [Factor de velocidad: qué tan rápido viaja una señal en un medio (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Velocity_factor) · lectura
