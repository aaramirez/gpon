---
titulo: "GPON y XGS-PON en la misma fibra: capacidad y migración"
curso: "GPON: la red óptica pasiva"
posicion: "Capítulo 10 de 13"
url: https://aaramirez.github.io/gpon/10-convivencia-y-capacidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# GPON y XGS-PON en la misma fibra: capacidad y migración

*Un puerto GPON reparte 2,5 Gbps entre 64 casas, y funciona porque nadie usa su plan entero todo el tiempo. Cuando ventas lleva a medio barrio al plan de 500 Mbps, esa cuenta empieza a apretar. Este capítulo muestra cuándo se queda corto un puerto y cómo se le suma XGS-PON por la misma fibra, sin abrir la calle.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/10-convivencia-y-capacidad.html.

Dos años después de encender Las Acacias, ventas de Fibra Ejemplo lanza una campaña: «Pásate al plan de 500 Mbps por el mismo precio durante seis meses». Funciona demasiado bien. En el puerto 3, el del sector de edificios, ya casi todas las casas conectadas tienen el plan de 500. Y a las nueve de la noche empiezan a llegar los primeros reclamos: «pago 500 y la prueba de velocidad me da 280».

En la reunión siguiente aparecen dos posturas. Finanzas pregunta si de verdad hace falta invertir: «¿no vendimos 500 a todo el mundo sabiendo que nadie los usa a la vez?». Ingeniería responde que sí, que así es, pero que la cuenta tiene un límite y el puerto 3 lo está tocando. Y propone algo que suena a magia: sumar XGS-PON a ese puerto **sin cambiar un metro de fibra ni un solo splitter**.

Este capítulo explica las dos cosas. Primero, la cuenta de la capacidad compartida: por qué funciona vender más de lo que hay, y qué le hace el salto de 200 a 500 Mbps a un puerto GPON. Después, cómo dos generaciones de PON viajan por la misma fibra con colores distintos, qué cambia en la central y en la casa, y a quién conviene pasar primero.

*Diagrama: **GPON y XGS-PON en la misma planta.** En la franja de la central, dos puertos de OLT: uno GPON, que emite en 1490 nm y escucha en 1310, y uno XGS-PON, que emite en 1577 y escucha en 1270. Los dos entran en un combinador pasivo, el elemento de coexistencia, que junta sus colores en una sola fibra hacia el ODF. En la franja de la calle, la misma troncal y los mismos splitters de siempre, sin ningún cambio. En la franja de las casas, tres ONT: dos GPON y una XGS-PON; cada una tiene un filtro que deja entrar solo su color de bajada y rechaza el otro. Lo resaltado es lo que se agregó: el puerto XGS-PON, el combinador y las ONT nuevas.* ([ver el diagrama](https://aaramirez.github.io/gpon/10-convivencia-y-capacidad.html#10-diagrama-3))

## Capacidad compartida y sobresuscripción: por qué no todos usan su plan a la vez

El capítulo 1 dejó planteada la idea: un puerto GPON tiene unos 2,5 Gbps de bajada para todas las casas que cuelgan de él. Descontado lo que ocupan los encabezados, el mapa de turnos y el control, quedan unos **2,3 Gbps útiles de bajada** y, en la subida, de los 1,25 Gbps quedan unos **1,1 útiles**, por los bytes fijos de cada ráfaga que viste en el capítulo 8.

Si las 64 casas de un puerto descargaran a tope al mismo tiempo, a cada una le tocarían unos 36 Mbps. Y sin embargo, Fibra Ejemplo vende planes de 200 y de 500 Mbps en esos mismos puertos. La suma de lo vendido en un puerto con todas las casas en 500 Mbps es de 32 Gbps: unas catorce veces lo que el puerto tiene.

No es un engaño. Es **sobresuscripción** (*oversubscription*): vender en total más capacidad de la que existe, porque nadie usa todo su plan todo el tiempo. El plan dice qué tan rápido puede ir la conexión cuando se la necesita, no cuánto se usa siempre.

> **Imagínalo así.** Piensa en el estacionamiento de un centro comercial con 300 lugares. El centro tiene miles de clientes, y si todos llegaran a la misma hora no cabrían ni en sueños. Pero no llegan juntos: unos vienen a la mañana, otros a la tarde, la mayoría se queda una hora. El que diseñó el estacionamiento no contó clientes, contó **cuántos autos hay a la vez en la hora más llena**, el sábado a las seis de la tarde, y le sumó un margen. El día que el centro abre un cine con estreno a las siete, esa cuenta cambia, aunque los clientes sean los mismos.

En una red, la hora más llena se llama **hora pico** (*peak hour*), y en una red residencial cae entre las ocho y las once de la noche. Lo que cuenta en el diseño no es lo que vende el plan sino dos números de la hora pico:

- **El tráfico promedio por cliente**: cuánto usa, en promedio, cada casa conectada en la hora pico. Es un número sorprendentemente bajo. Fibra Ejemplo mide alrededor del 2 % del plan: unos 4 Mbps para el de 200 y unos 10 Mbps para el de 500. Es el promedio entre la casa que mira una serie (unos 15 a 25 Mbps), la que tiene todo apagado y la que no está.
- **Las ráfagas a toda velocidad**: en cualquier momento, unas pocas casas del puerto están usando su plan entero: una descarga de un juego, una actualización del celular, alguien haciendo una prueba de velocidad. Son pocas, pero cada una pide su plan completo.

Esa mezcla, mucho tráfico chico y pocas ráfagas grandes, es lo que permite compartir. Se llama **multiplexación estadística** (*statistical multiplexing*): como cada casa usa la capacidad en momentos distintos, la suma real queda muy por debajo de la suma de los planes.

Esta cuenta tiene tres tramos: el puerto PON, la tarjeta de la OLT y el enlace de la OLT hacia la red. Los tres, con los números de Las Acacias, están en el capítulo 3 del curso [OLT](https://aaramirez.github.io/olt/03-puertos-pon-y-subida.html). Aquí nos quedamos con el primero, el que vive en la fibra: **el puerto PON, que comparten las casas de un mismo árbol de splitters**. Es el único de los tres que no se arregla agregando un enlace: su capacidad la fija el estándar.

### Práctica (en la terminal): Mide cuánto usas de tu plan

Vas a leer los contadores de bytes de tu computadora dos veces, con un minuto de diferencia, y calcular cuánto usó de verdad en ese minuto. Solo se leen contadores: no cambia nada.

```
# Windows (PowerShell)
Get-NetAdapterStatistics | Select-Object Name,ReceivedBytes,SentBytes

# macOS
netstat -ib

# Linux
ip -s link
```

1. Ejecuta el comando y anota los bytes recibidos (*ReceivedBytes*, *Ibytes* o *RX bytes*) del adaptador con el que navegas (Wi-Fi o Ethernet).
2. Sigue usando la computadora como siempre durante un minuto, y vuelve a ejecutarlo.
3. Resta los dos valores, multiplica por 8 y divide entre 60 y entre 1.000.000: son los Mbps promedio de ese minuto.
4. Compáralo con la velocidad de tu plan.

**Qué observar:** salvo que estés descargando algo grande o mirando video en alta resolución, tu promedio será una fracción pequeña de tu plan, muchas veces menos del 5 %. Eso es lo que hace funcionar la sobresuscripción. Si repites la medición mientras miras una serie, verás unos pocos Mbps más; si haces una prueba de velocidad en medio, verás un pico que dura segundos. Este contador mide solo esta computadora, no toda tu casa; en macOS y Linux los bytes de cada interfaz aparecen en su fila (columna *Ibytes* en macOS y línea *RX* en Linux).

## El salto de planes de 200 a 500 Mbps y lo que le hace a un puerto GPON

Volvamos al puerto 3 de Las Acacias, ahora con las 64 casas conectadas. Haz la cuenta en dos momentos.

**Antes de la campaña**: el 70 % de las casas en el plan de 200 y el 30 % en el de 500. El plan promedio es de 290 Mbps. En la hora pico:

- Tráfico promedio: 64 casas × 290 Mbps × 2 % = unos **370 Mbps**.
- Ráfagas: unas dos casas a la vez usando su plan entero, en promedio unos **580 Mbps**.
- Total: unos **950 Mbps** de 2.300 útiles: el **41 %** del puerto. Holgado.

**Después de la campaña**: todas las casas en el plan de 500.

- Tráfico promedio: 64 × 500 × 2 % = **640 Mbps**.
- Ráfagas: dos casas a 500, **1.000 Mbps**.
- Total: **1.640 Mbps**, el **71 %** del puerto.

Todavía cabe, pero ya cerca del **umbral** (*threshold*) del 80 % en el que los operadores suelen planificar el crecimiento, porque crecer lleva semanas. Y hay dos cosas que empujan ese número hacia arriba cada año:

1. **El consumo crece solo.** El tráfico por cliente en la hora pico sube año tras año: video en mayor resolución, más pantallas, juegos que se descargan en vez de comprarse en disco. Si crece un 30 % por año, el 2 % del plan se vuelve un 2,6 % al año siguiente y un 3,4 % al otro. Con todas las casas en 500, el puerto pasa del 80 % en el segundo año.
2. **Las ráfagas pesan más.** Con planes de 200, una ráfaga es el 9 % del puerto; con planes de 500, es el 22 %. Tres o cuatro casas descargando a la vez a 500 Mbps ya llenan un puerto GPON, aunque el resto del barrio esté dormido. Ahí aparece el reclamo de «pago 500 y me da 280»: no es el plan, es el puerto lleno en ese momento.

Hay una tercera presión, menos visible: **la subida**. Con solo 1,1 Gbps útiles de subida, GPON no puede ofrecer planes simétricos altos. Un plan de 500/500 en un puerto GPON es una promesa difícil: dos casas subiendo a la vez ya lo llenan. A medida que crecen el teletrabajo con video, las cámaras de seguridad y los respaldos en la nube, la subida suele ser la que se llena primero.

*Diagrama: **Un día en la bajada del puerto 3, antes y después de la campaña.** Un gráfico de 0 a 24 horas. La línea horizontal de arriba es la capacidad útil del puerto GPON, 2,3 Gbps; la línea punteada, el umbral del 80 %. La curva baja, en verde, es el tráfico con la mezcla original de planes: sube por la mañana, se mantiene por la tarde y llega a su pico cerca de las 21 horas, con mucho margen. La curva alta, en naranja, es el mismo barrio con todas las casas en el plan de 500 Mbps y dos años más de crecimiento del consumo: su pico cruza el umbral entre las 20 y las 23 horas. A la derecha, la misma curva naranja sobre un puerto XGS-PON, de 8,5 Gbps útiles, apenas llega a la cuarta parte.* ([ver el diagrama](https://aaramirez.github.io/gpon/10-convivencia-y-capacidad.html#10-diagrama-1))

Mueve tú esos números. Fíjate en qué pesa más: el número de casas, la mezcla de planes o la hora.

> **Laboratorio interactivo: Capacidad del puerto**
>
> Mueve cuántas casas tiene el puerto, qué parte compró el plan de 500 Mbps, la hora del día y cuánto usa cada casa de su plan en la hora pico. Las barras muestran qué tan lleno está el puerto GPON y cuánto ocuparía lo mismo en un puerto XGS-PON; la curva, el día completo. La lectura dice si un cliente de 500 Mbps todavía puede hacer su prueba de velocidad. Empieza con Las Acacias antes de la campaña (64 casas, 30 % en 500, 21 horas, 2 %); pon la mezcla en 100 % y después sube el uso al 3 %.
>
> Modelo simplificado: capacidad útil de bajada de 2.300 Mbps en GPON y 8.500 en XGS-PON; además del uso promedio, en la hora pico un 3 % de las casas descarga a toda velocidad a la vez, y las dos cosas bajan en las horas tranquilas según una curva típica de una red residencial. Por encima de 64 casas, en la práctica la luz casi nunca alcanza (capítulo 4).
>
> Se usa en la página: https://aaramirez.github.io/gpon/10-convivencia-y-capacidad.html#10-lab-1

## Colores distintos en la misma fibra: el combinador de coexistencia

Cuando el puerto 3 se llene, Fibra Ejemplo tiene tres salidas. Podría **partir el sector**: pasar la mitad de las casas a otro puerto GPON, lo que exige trabajo de fibra en la calle para separar el árbol de splitters. Podría **cambiar todo a XGS-PON**: un puerto nuevo y una ONT nueva en cada una de las 64 casas, el mismo día. O podría **sumar XGS-PON al lado de GPON**, en la misma fibra, y pasar a las casas de a una. La tercera es la que eligen casi todos los operadores, y es posible gracias a los colores de la luz.

El capítulo 2 mostró que cada variante PON tiene su par de longitudes de onda: GPON baja en **1490 nm** y sube en **1310 nm**; XGS-PON baja en **1577 nm** y sube en **1270 nm**. Son colores distintos, invisibles para el ojo, que viajan por la misma fibra sin mezclarse, igual que dos estaciones de radio en frecuencias distintas comparten el mismo aire. Una fibra y un splitter no saben de colores: dejan pasar todos. Lo que separa a cada generación son **filtros** en las puntas.

A esa técnica se le llama **multiplexación por división de longitud de onda** (*Wavelength Division Multiplexing*, WDM): varias señales, cada una en su color, por la misma fibra. Y a la convivencia de dos generaciones PON en la misma planta se le llama **coexistencia** (*coexistence*).

*Diagrama: **Los colores que pueden viajar por una misma fibra de Las Acacias.** Una regla de longitudes de onda de 1260 a 1660 nm. En verde, las bandas de subida: XGS-PON de 1260 a 1280 nm y GPON de 1290 a 1330 nm, la banda reducida que la norma pide para convivir. En naranja, las bandas de bajada: GPON de 1480 a 1500 nm y XGS-PON de 1575 a 1581 nm. En gris, la banda de 1550 a 1560 nm que algunos operadores usan para televisión y la de 1650 nm que se usa para medir la fibra sin cortar el servicio. Debajo, los filtros: el de la ONT GPON deja entrar solo 1490; el de la ONT XGS-PON, solo 1577. Encima, en línea punteada, la banda de subida original de GPON, de 1260 a 1360 nm, que se pisaría con la de XGS-PON.* ([ver el diagrama](https://aaramirez.github.io/gpon/10-convivencia-y-capacidad.html#10-diagrama-2))

### Las dos piezas que lo hacen posible

**En la central, el combinador.** Se llama **elemento de coexistencia** (*coexistence element*, CEx), y la norma UIT-T G.984.5 lo describe. Es una caja pasiva, sin electricidad, con tres conectores: uno para el puerto GPON, otro para el puerto XGS-PON y uno común hacia la planta. Adentro tiene filtros de vidrio que juntan las dos bajadas en la fibra común y, en el otro sentido, mandan cada subida a su puerto: lo que llega en 1270 nm, al receptor XGS-PON; lo que llega en 1310 nm, al GPON. Se instala en la central, entre la OLT y el **ODF** (*Optical Distribution Frame*, repartidor óptico) del capítulo 5.

El combinador tiene un costo en luz: agrega una pérdida de alrededor de **1 dB** (entre 0,7 y 1,5 según el modelo), que se suma al presupuesto óptico del capítulo 6. Si a la casa más lejana del puerto le sobraban 3 dB de margen, después del combinador le quedan unos 2. Por eso, antes de sumar XGS-PON, se vuelve a hacer la cuenta.

**En la casa, el filtro de la ONT.** Cada ONT tiene que oír solo su color de bajada. La ONT XGS-PON se fabrica con un filtro para 1577 nm. La ONT GPON necesita uno que **bloquee** los colores ajenos: la misma norma G.984.5 lo pide, con el nombre de **filtro de bloqueo de longitudes de onda** (*wavelength blocking filter*, WBF). Las ONT GPON fabricadas en la última década lo traen. Algunas muy antiguas no, y con XGS-PON en la fibra pueden empezar a tener errores, porque la luz de 1577 nm entra a su receptor como ruido.

Hay un detalle más en la subida. La norma GPON original permitía que el láser de la ONT emitiera en cualquier punto de una banda ancha, de 1260 a 1360 nm, que se pisa con la subida de XGS-PON, de 1260 a 1280. Para convivir, la G.984.5 define una **banda reducida** (*reduced band*), de 1290 a 1330 nm, y las ONT GPON modernas emiten dentro de ella. Antes de sumar XGS-PON a un puerto, el operador revisa en su inventario qué modelos de ONT GPON tiene en ese puerto y si cumplen las dos condiciones: filtro de bloqueo y banda reducida.

> **Laboratorio interactivo: Coexistencia**
>
> Un puerto GPON con tres casas. Agrega XGS-PON con el combinador y mira qué colores viajan por la fibra y qué recibe cada ONT. Cambia el tipo de ONT de cada casa: GPON moderna, GPON antigua sin filtro o XGS-PON. Suma la televisión por 1550 nm si quieres. Mueve el margen de luz que le quedaba a la casa más lejana y mira si el combinador la deja fuera de rango.
>
> El combinador de ejemplo agrega 1 dB de pérdida. Con un puerto combo el combinador va dentro del módulo de la OLT y su pérdida ya viene descontada en la hoja de datos. Las bandas son las de las normas UIT-T G.984.5 y G.9807.1.
>
> Se usa en la página: https://aaramirez.github.io/gpon/10-convivencia-y-capacidad.html#10-lab-2

## Agregar XGS-PON sin tocar la planta: qué cambia en la central y en la casa

Lo más valioso de la coexistencia es lo que **no** cambia: la fibra troncal, los armarios, los splitters, las cajas en los postes, las acometidas y las rosetas de las 64 casas. Todo lo que costó obra se queda igual. Lo que cambia está en las dos puntas.

**En la central:**

- Un **puerto XGS-PON** en la OLT, con su módulo óptico. Puede estar en una tarjeta XGS-PON aparte o, cada vez más, en un **puerto combo** (*combo PON*), que trae en un solo módulo el láser GPON, el XGS-PON y el combinador adentro. Con un puerto combo no hace falta una caja de coexistencia aparte: el combinador ya está en el módulo, y su pérdida viene descontada en la hoja de datos del módulo.
- Si se usa un combinador externo, **un cruce en el ODF**: la fibra del puerto GPON, que iba directo a la planta, ahora entra al combinador, y la salida común del combinador va a la planta. Ese cambio corta la luz del puerto unos minutos, así que se hace en una **ventana de mantenimiento** (*maintenance window*), de madrugada y con aviso.
- **La cuenta de la luz**, otra vez, con el combinador sumado y con la clase óptica del puerto XGS-PON. Las clases de XGS-PON se llaman N1 (hasta 29 dB de pérdida), N2 (hasta 31 dB) y E1 y E2 (más todavía); una N1 tolera algo más que la B+ de GPON, de hasta 28 dB.

**En la casa:**

- **Una ONT XGS-PON** en lugar de la GPON, en la misma roseta y con el mismo cable de conexión. Es el único cambio físico en el cliente, y exige una visita o que el cliente cambie el equipo por su cuenta siguiendo instrucciones.
- **Su alta en el puerto nuevo.** La OLT la ve aparecer en el puerto XGS-PON, la mide con el ranging del capítulo 9 (que en XGS-PON funciona igual) y le aplica su configuración. La ONT GPON vieja se da de baja. Cómo se autoriza y configura es de los cursos [OLT](https://aaramirez.github.io/olt/09-aprovisionamiento.html) y [ONT](https://aaramirez.github.io/ont/temario.html).

Las dos generaciones tienen **subidas por turnos independientes**: el puerto GPON reparte sus turnos en 1310 nm entre sus ONT, y el XGS-PON, los suyos en 1270 nm entre las suyas. Como son colores distintos, sus ráfagas pueden coincidir en el tiempo sin chocar. Es como si sobre el mismo árbol de fibra hubiera dos PON superpuestas, cada una con su capacidad completa.

*Diagrama: **La migración de un cliente, paso a paso.** Cinco participantes: ingeniería, la central, ventas, el técnico de campo y el cliente; el tiempo corre hacia abajo, a lo largo de semanas. En la preparación, ① ingeniería detecta el puerto 3 sobre el umbral y elige qué casas pasar, ② la central instala el puerto XGS-PON y el combinador en una ventana de madrugada y ③ mide la luz con el combinador sumado. En la oferta, ④ ventas le ofrece al cliente el plan nuevo y agenda la visita. En la visita, ⑤ el técnico cambia la ONT en la misma roseta, ⑥ la OLT encuentra la ONT nueva en el puerto XGS-PON, la mide y le da servicio, y da de baja la vieja, y ⑦ el cliente navega. A la derecha, las fases y quién trabaja en cada una. La fibra de la calle no se toca en ningún paso.* ([ver el diagrama](https://aaramirez.github.io/gpon/10-convivencia-y-capacidad.html#10-diagrama-4))

### Práctica (en el navegador): ¿En qué año se llena el puerto? La cuenta en una hoja de cálculo

Vas a proyectar la hora pico de un puerto GPON de 64 casas, año por año, con un crecimiento del consumo que tú eliges. Abre una hoja de cálculo en línea (Google Sheets, Excel en línea o LibreOffice Calc).

1. En A1 escribe `casas` y en B1 `64`. En A2, `plan promedio (Mbps)` y en B2 `500`. En A3, `uso en la hora pico` y en B3 `2%`. En A4, `crecimiento anual` y en B4 `30%`. En A5, `ráfagas a la vez` y en B5 `2`. En A6, `capacidad útil (Mbps)` y en B6 `2300`.
2. En la columna D, de D2 a D12, escribe los años 0 a 10.
3. En E2 escribe `=$B$1*$B$2*$B$3*(1+$B$4)^D2+$B$5*$B$2` y cópialo hasta E12: es la hora pico del puerto en Mbps.
4. En F2 escribe `=E2/$B$6` con formato de porcentaje y cópialo hasta F12.
5. Cambia B6 por `8500`, la capacidad útil de XGS-PON, y mira cuántos años más aguanta.

**Qué observar:** con todas las casas en 500 Mbps y un 30 % de crecimiento anual, el puerto GPON pasa el 80 % en el segundo año y el 100 % en el tercero; el mismo barrio en XGS-PON no llega al 80 % hasta el noveno año, aproximadamente. Prueba con un crecimiento del 20 %: el plazo se estira, pero el final es el mismo. Los números de uso y crecimiento son de ejemplo; cada operador mide los suyos en su propia red.

## Qué clientes migrar primero

Cambiar las 64 ONT de un puerto cuesta 64 visitas. Por suerte, no hace falta: como GPON y XGS-PON conviven, el operador puede elegir **a quién** pasar y **cuándo**. Y cada casa que pasa a XGS-PON no solo mejora ella: **libera capacidad en el puerto GPON** para las que se quedan. Las preguntas que ordenan la decisión son estas:

1. **¿Quién paga por algo que GPON no puede dar?** Los planes de 1 Gbps o más, y los simétricos, no caben en un puerto GPON compartido. Esos clientes van primero, y su ONT XGS-PON se cobra en el plan.
2. **¿Quién usa más?** Las casas que más tráfico generan en la hora pico, y sobre todo las que más suben (teletrabajo con video, creadores de contenido, comercios con cámaras), son las que más alivian al puerto GPON cuando se van. El gestor de la OLT sabe cuáles son.
3. **¿Qué puertos están más calientes?** Se empieza por los que pasaron el umbral, no por todo el barrio. En Las Acacias, el puerto 3, el de los edificios, va antes que el 6, de casas de fin de semana.
4. **¿Quién recibe una visita de todos modos?** Las instalaciones nuevas, las mudanzas y los cambios de equipo por falla son oportunidades de poner una ONT XGS-PON sin una visita extra. Muchos operadores, cuando el precio de la ONT XGS-PON se acerca al de la GPON, empiezan a instalarla en todas las altas nuevas.

Lo que no conviene es lo contrario: cambiar la ONT de un cliente con el plan más bajo, que usa poco y no lo va a notar. Es una visita que no alivia el puerto ni genera ingresos. Con el tiempo, cuando quedan pocas ONT GPON en un puerto, el operador decide si las migra todas y apaga el puerto GPON, o si lo deja convivir unos años más.

> **En la práctica.** Para ventas y para finanzas, la coexistencia cambia la conversación sobre la inversión. Ya no es «cambiar la red», con zanjas y cientos de visitas en una semana, sino una inversión por pasos: un puerto XGS-PON y un combinador en la central por cada puerto caliente, y una ONT por cliente que paga un plan que lo justifica. Para atención, la señal que dispara el proceso es el reclamo de la hora pico: «pago 500 y a la noche me da 280», repetido por varias casas del mismo puerto. Un solo cliente con ese reclamo suele ser su Wi-Fi; muchos del mismo puerto, el puerto.

> **Un caso real.** Un operador FTTH de la región lanzó una campaña agresiva de planes altos y, en pocos meses, tuvo decenas de puertos GPON por encima del umbral en la hora pico. Su primer plan fue partir sectores, pero cada partición exigía trabajo de fibra en la calle y permisos municipales. Cambió de estrategia: compró tarjetas combo para las OLT de esas zonas, cambió los módulos de los puertos calientes en ventanas de madrugada y empezó a migrar a XGS-PON solo a los clientes de los planes más altos, que pagaban la diferencia de la ONT. En la mayoría de los puertos alcanzó con pasar a una de cada cinco casas para volver bajo el umbral. Lo que no previó fue un lote de ONT GPON antiguas sin filtro de bloqueo: en los primeros puertos tuvo errores en esas casas hasta que las cambió. Desde entonces revisa el inventario de modelos antes de cada puerto.

## Las tarjetas y los puertos combo de la OLT

Del lado de la central, la coexistencia se puede armar de tres formas: una tarjeta XGS-PON aparte más un combinador externo por puerto, una tarjeta combo con módulos que traen el combinador adentro, o una OLT nueva para las zonas que crecen. Cada una tiene sus costos, su consumo, su espacio en el chasis y sus límites, como la capacidad de cada ranura frente a una tarjeta XGS-PON de muchos puertos. Esas decisiones, y cómo se configuran los perfiles de un puerto que atiende a las dos generaciones, son del curso [OLT](https://aaramirez.github.io/olt/02-chasis-y-tarjetas.html), que trata los módulos combo en su capítulo 2 y el crecimiento de la OLT en el capítulo 3.

Este curso se queda con lo que pasa en la fibra: que las dos generaciones viajen juntas sin pisarse, y que la planta construida para GPON sirva igual para XGS-PON y, más adelante, para 50G-PON, que el capítulo 2 mostró con colores elegidos justamente para convivir con las anteriores.

La idea con la que cierra este capítulo, y la parte 3 del curso, es la que justifica toda la inversión en planta: **la fibra y los splitters duran décadas; lo que se cambia para crecer son los colores de luz y los equipos de las puntas.**

### Pruébate

- **¿Qué es la sobresuscripción y por qué funciona?**
  Respuesta: Vender en total más capacidad de la que tiene el puerto. Funciona porque las casas no usan su plan entero al mismo tiempo: en la hora pico, cada una usa en promedio una fracción pequeña, y solo unas pocas descargan a toda velocidad a la vez.
- **¿Por qué el paso de planes de 200 a 500 Mbps aprieta un puerto GPON aunque el número de casas no cambie?**
  Respuesta: Porque sube el tráfico promedio de la hora pico y, sobre todo, porque cada ráfaga a toda velocidad pide 500 Mbps: tres o cuatro a la vez ya llenan los 2,3 Gbps útiles del puerto.
- **¿Qué colores usan GPON y XGS-PON, y por qué pueden compartir la fibra?**
  Respuesta: GPON baja en 1490 nm y sube en 1310; XGS-PON baja en 1577 y sube en 1270. Son colores distintos, y unos filtros en la central y en cada ONT los separan.
- **¿Qué hace el elemento de coexistencia y qué le cuesta al presupuesto óptico?**
  Respuesta: Junta en una sola fibra las bajadas de los puertos GPON y XGS-PON y separa sus subidas hacia cada puerto. Agrega una pérdida de alrededor de 1 dB.
- **¿Qué cambia en la calle al sumar XGS-PON a un puerto GPON?**
  Respuesta: Nada: la fibra, los splitters, las cajas, las acometidas y las rosetas quedan iguales. Cambian la central (el puerto y el combinador) y la ONT de cada casa que migra.
- **¿A qué clientes conviene migrar primero?**
  Respuesta: A los que compran planes que GPON no puede dar (1 Gbps o más, simétricos), a los que más usan en la hora pico, a los de los puertos más calientes y a los que reciben una visita por otro motivo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona un filtro dieléctrico de película delgada, la pieza que separa los colores dentro de un combinador?
   Pista: busca «thin film filter WDM».
2. ¿Qué es la fórmula de Erlang y cómo se usaba en la telefonía para dimensionar cuántas líneas hacían falta para muchos clientes?
   Pista: busca «Erlang B dimensionamiento de troncales».
3. ¿Cuánto crece por año el tráfico de Internet en tu país o en tu región, según las estadísticas públicas del regulador o de la UIT?
   Pista: busca «UIT Facts and Figures tráfico de banda ancha».
4. ¿Qué es la televisión por radiofrecuencia sobre fibra (RF overlay) y por qué algunos operadores la siguen usando en 1550 nm?
   Pista: busca «RF video overlay FTTH 1550 nm».
5. ¿Qué tecnologías de PON de 50 Gbps ya se probaron en campo y qué colores usan para convivir con GPON y XGS-PON a la vez?
   Pista: busca «50G-PON field trial coexistence».

### Para saber más

- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [Puertos PON y enlaces de subida: dimensionar la OLT, capítulo 3 del curso OLT](https://aaramirez.github.io/olt/03-puertos-pon-y-subida.html) · lectura
- [Recomendación UIT-T G.984.5: bandas de mejora para la coexistencia en GPON](https://www.itu.int/rec/T-REC-G.984.5) · norma
- [Recomendación UIT-T G.9807.1: XGS-PON](https://www.itu.int/rec/T-REC-G.9807.1) · norma
- [10G-PON y XGS-PON (Wikipedia, inglés)](https://en.wikipedia.org/wiki/10G-PON) · lectura
