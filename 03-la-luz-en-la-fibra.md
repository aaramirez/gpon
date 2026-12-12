---
titulo: "La luz en la fibra: longitudes de onda, atenuación y curvas"
curso: "GPON: la red óptica pasiva"
posicion: "Capítulo 03 de 13"
url: https://aaramirez.github.io/gpon/03-la-luz-en-la-fibra.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La luz en la fibra: longitudes de onda, atenuación y curvas

*Una fibra no es un tubo perfecto: cada kilómetro, cada curva y cada conector se quedan con un poco de luz, y no con la misma cantidad para cada color. Este capítulo enseña a contar esas pérdidas en decibeles, la unidad con que se diseña y se repara toda la planta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/03-la-luz-en-la-fibra.html.

En Las Acacias ya hay fibra tendida en tres calles. Una mañana, la jefa de planta de Fibra Ejemplo recibe dos reportes del mismo técnico. El primero: «la casa de la manzana 4 recibe −21,7; todo bien». El segundo: «la casa de la manzana 9 recibe −26,5; la acometida pasa por detrás de un ropero y la dejé enrollada en un lazo apretado». La casa 9 está más cerca de la central que la 4, y sin embargo le llega menos luz. Y el técnico agrega una frase que confunde a la gente de ventas que lee el reporte: «el lazo le quita casi 5 dB; si fuera solo un poco más cerrado, la casa se cae».

Para entender ese reporte hay que saber qué fibra se usa, qué «colores» de luz viajan por ella, cuánto se pierde por kilómetro y por cada curva, y qué quieren decir números como −21,7 o «5 dB». Este capítulo las cuenta en ese orden y termina con la luz que rebota en los conectores.

## Monomodo G.652 y la fibra resistente a curvas G.657

El capítulo 17 de «Cómo funciona un telco», [La fibra y la red de distribución óptica](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html), explica la fibra por dentro. En resumen: una **fibra óptica** (*optical fiber*) es un hilo de vidrio de 125 micras con dos partes, el **núcleo** (*core*), por donde viaja la luz, y el **revestimiento** (*cladding*), un vidrio un poco distinto que la devuelve hacia adentro cada vez que intenta salir. Los operadores usan fibra **monomodo** (*single-mode*), con un núcleo de unas 9 micras, tan fino que la luz va por un solo camino y llega limpia a decenas de kilómetros.

Dentro de la monomodo, la **UIT-T** (*ITU Telecommunication Standardization Sector*, sector de normalización de la Unión Internacional de Telecomunicaciones) define varios tipos con recomendaciones de la serie G. A una red **PON** (*Passive Optical Network*, red óptica pasiva), la que lleva la luz desde la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central, hasta la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de cada casa, le importan dos:

- **G.652**, la fibra monomodo «de siempre», la más instalada del mundo. Su versión actual, la **G.652.D**, tiene además **bajo pico de agua** (*low water peak*): en su fabricación se eliminó casi toda la humedad del vidrio, que antes robaba luz alrededor de 1383 nm, y por eso sirve en todos los colores de 1260 a 1625 nm. Es la de los cables troncales y de distribución.
- **G.657**, la fibra **resistente a curvas** (*bend-insensitive*). Tiene el mismo núcleo y el mismo grosor que la G.652, pero un diseño del revestimiento (a menudo con un anillo de vidrio de índice más bajo alrededor del núcleo, una «zanja», *trench*) que encierra mejor la luz cuando la fibra se dobla. Es la de las **acometidas** (*drop cables*), los cables finos que entran a la casa, y la del cableado dentro de los edificios.

La G.657 tiene subcategorías según qué tan cerrada se puede doblar. Las que más se ven son tres:

| Tipo | Radio de curva mínimo de referencia | Dónde se usa | ¿Se empalma con G.652.D sin problema? |
|---|---|---|---|
| G.652.D | unos 30 mm | troncal y distribución | — |
| G.657.A1 | 10 mm | cables de distribución y acometidas | sí |
| G.657.A2 | 7,5 mm | acometidas y cajas pequeñas | sí |
| G.657.B3 | 5 mm | dentro de edificios, esquinas y molduras | casi siempre; conviene revisar la hoja de datos |

La categoría **A** está hecha para mezclarse con la G.652.D: mismas medidas, mismos empalmes, misma forma de trabajar. La **B** prioriza la curva y puede apartarse un poco de esas medidas. Un **radio de curva** (*bend radius*) de 10 mm es un círculo del tamaño de una moneda grande; uno de 5 mm, el de un lápiz.

*Diagrama: **Dos fibras que se ven iguales.** Arriba, el corte de cada una: la G.652.D y la G.657 tienen el mismo revestimiento de 125 micras y un núcleo de unas 9; la G.657 suma un anillo oscuro alrededor del núcleo, la «zanja» que retiene la luz en las curvas. Abajo, los círculos son, a escala, el radio mínimo de referencia de cada tipo: 30 mm para la G.652.D, 10 para la G.657.A1, 7,5 para la A2 y 5 para la B3. A la derecha de cada círculo, el tramo de la red donde suele usarse.* ([ver el diagrama](https://aaramirez.github.io/gpon/03-la-luz-en-la-fibra.html#03-diagrama-1))

En Las Acacias, Fibra Ejemplo usa G.652.D en el troncal y en los cables de distribución, y G.657.A2 en todas las acometidas. No es un lujo: la acometida es el tramo que más se dobla, el que pasa por marcos de puertas, cajas de paso y detrás de muebles, y el que menos control tiene una vez que el técnico se va.

## La ventana de colores: 1310, 1490, 1550, 1270 y 1577 nm

La luz que viaja por la fibra no es visible: es **infrarroja** (*infrared*), de un «color» que el ojo no ve. Cada color se nombra por su **longitud de onda** (*wavelength*), la distancia entre una cresta y la siguiente de la onda de luz, medida en **nanómetros** (nm, la millonésima parte de un milímetro). La luz roja que vemos ronda los 650 nm; la de la fibra va de unos 1260 a 1650 nm.

Ese rango no se eligió al azar: es donde el vidrio es más transparente. Por eso se le llama **ventana** (*transmission window*), y la industria la divide en **bandas** (*bands*) con letras. La tabla nombra las dos variantes de PON que más se instalan, que el capítulo 2 presenta: **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits) y su sucesora, **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits).

| Banda | Rango (nm) | Qué viaja por ella en una PON |
|---|---|---|
| O (*original*) | 1260 a 1360 | la subida de GPON (1310) y la de XGS-PON (1270); también la bajada de 50G-PON (1342) |
| E (*extended*) | 1360 a 1460 | casi siempre libre: ahí estaba el pico de agua de las fibras antiguas |
| S (*short*) | 1460 a 1530 | la bajada de GPON (1490) |
| C (*conventional*) | 1530 a 1565 | el video por la fibra (1550 a 1560) |
| L (*long*) | 1565 a 1625 | la bajada de XGS-PON (1577) |
| U (*ultra-long*) | 1625 a 1675 | la luz de prueba para vigilar la fibra en servicio (1625 o 1650) |

Los cinco colores del título son los que un técnico de PON oye nombrar todos los días:

- **1310 nm**: la subida de GPON, de la casa a la central.
- **1490 nm**: la bajada de GPON, de la central a la casa.
- **1550 nm**: el color «clásico» de las fibras largas. En una PON lo usan algunos operadores para llevar **televisión por la fibra** (*RF video overlay*): la señal de un sistema de televisión por cable montada sobre luz, que la ONT convierte de vuelta en señal para el televisor. También es el color con que se miden las curvas, como se verá enseguida.
- **1270 nm**: la subida de XGS-PON.
- **1577 nm**: la bajada de XGS-PON.

Hay una lógica detrás del reparto. La subida la emite un láser en cada casa, que tiene que ser barato porque hay miles, y por eso va en la banda O, donde los láseres son más simples. Y cada generación nueva tomó colores que la anterior dejó libres, para que las dos viajen juntas por la misma fibra (capítulo 2).

*Diagrama: **La ventana de colores y lo que pierde cada uno.** El eje horizontal es la longitud de onda, de 1250 a 1650 nm, con las bandas O, E, S, C, L y U arriba. La curva muestra cuánta luz se pierde por kilómetro en una fibra G.652.D: alta a la izquierda, mínima alrededor de 1550 y otra vez en subida hacia la derecha. La línea punteada es la fibra antigua, con su «pico de agua» cerca de 1383 nm. Las marcas verticales son los colores de la PON: subidas en verde (1270 y 1310), bajadas en naranja (1490 y 1577), el video en 1550 y la luz de prueba en 1650.* ([ver el diagrama](https://aaramirez.github.io/gpon/03-la-luz-en-la-fibra.html#03-diagrama-2))

## Atenuación por kilómetro: cuánto se pierde a 1310 y a 1550 nm

Incluso en una fibra recta, perfecta y sin un solo conector, la luz se va apagando con la distancia. A esa pérdida se le llama **atenuación** (*attenuation*). Tiene dos causas principales:

- **Dispersión de Rayleigh** (*Rayleigh scattering*). El vidrio tiene diminutas irregularidades, mucho más chicas que la longitud de onda, que desvían una pequeña parte de la luz en todas direcciones. Es el mismo fenómeno que hace azul el cielo: afecta mucho más a los colores de onda corta. Por eso, en la fibra, **1310 nm pierde más que 1550 nm**.
- **Absorción** (*absorption*). El propio vidrio absorbe luz más allá de unos 1600 nm, y las impurezas, sobre todo el agua, absorben en colores puntuales. Por eso la curva vuelve a subir en el extremo derecho.

La atenuación se mide en **decibeles por kilómetro** (dB/km). La sección «El decibel sin miedo» explica a fondo el decibel; por ahora basta con dos reglas: **3 dB menos es la mitad de la luz, y 10 dB menos es la décima parte**.

Estos son los valores típicos de una fibra G.652.D, y los que Fibra Ejemplo usa para diseñar, que son un poco más altos para dejar lugar a los empalmes de fábrica y al envejecimiento del cable:

| Color | Uso en la PON | Fibra nueva, típica (dB/km) | Valor de diseño de Fibra Ejemplo (dB/km) |
|---|---|---|---|
| 1270 nm | subida XGS-PON | 0,34 a 0,38 | 0,40 |
| 1310 nm | subida GPON | 0,32 a 0,35 | 0,35 |
| 1490 nm | bajada GPON | 0,21 a 0,24 | 0,25 |
| 1550 nm | video | 0,18 a 0,20 | 0,22 |
| 1577 nm | bajada XGS-PON | 0,19 a 0,21 | 0,25 |

La norma G.652 fija los máximos para un cable: 0,4 dB/km en toda la ventana y 0,3 dB/km a 1550 nm.

Pon los números de Las Acacias. La casa más lejana está a 4,6 km de fibra de la central. En la bajada de GPON, a 1490 nm, pierde 4,6 × 0,25 = **1,15 dB**: algo menos de una cuarta parte de la luz. En la subida, a 1310 nm, pierde 4,6 × 0,35 = **1,61 dB**. Comparado con lo que se pierde en los **splitters** (divisores ópticos) del barrio, más de 20 dB (capítulo 4), la distancia es casi nada. Esa es una idea que conviene llevarse temprano: **en una PON de ciudad, la luz la gastan sobre todo los splitters, no los kilómetros**. Los kilómetros empiezan a pesar en zonas rurales, cuando la casa está a 15 o 20 km.

## Macrocurvas y microcurvas: la fibra doblada que roba luz

La luz se queda dentro del núcleo porque choca con el borde del revestimiento en un ángulo rasante y rebota hacia adentro. Si la fibra se dobla, el borde de afuera de la curva se «aleja» y la luz llega a él en un ángulo más empinado; una parte ya no rebota y escapa al revestimiento. Esa luz no vuelve. Hay dos maneras de doblar una fibra, y las dos roban luz.

### Macrocurvas: las que se ven

Una **macrocurva** (*macrobend*) es una curva que se ve a simple vista: la acometida que da la vuelta a un marco de puerta, el lazo apretado detrás del ropero, el cable que sobra enrollado demasiado chico en una caja. La pérdida depende de tres cosas:

1. **El radio.** La pérdida crece muy rápido cuando el radio baja: no es lineal, sino casi exponencial. Una fibra G.657.A1 que pierde 0,03 dB en una vuelta de 15 mm de radio pierde unos 0,75 dB en una vuelta de 10 mm y varios decibeles en una de 7 mm.
2. **Las vueltas.** Cada vuelta suma su pérdida. Diez vueltas de cable enrollado cuestan diez veces una.
3. **El color.** Los colores de onda larga escapan antes. Una misma curva que casi no se nota a 1310 nm puede quitar el doble a 1625 nm que a 1550, y varias veces más a 1550 que a 1310.

Ese tercer punto tiene dos consecuencias muy prácticas. La primera: en una casa con una curva cerrada, **la bajada de GPON (1490 nm) sufre más que la subida (1310 nm)**, y el video en 1550, todavía más. La segunda: los técnicos usan esa diferencia para encontrar curvas. Si miden la fibra con 1310 y con 1550 nm y la pérdida a 1550 es bastante mayor en un punto, ese punto es una curva, no un empalme. El capítulo 12 lo aplica con el **OTDR** (*Optical Time-Domain Reflectometer*, reflectómetro óptico en el dominio del tiempo), el instrumento que dibuja la fibra entera.

La norma G.657 fija cuánto puede perder cada subcategoría en una vuelta a 1550 nm: hasta 0,75 dB con 10 mm de radio la A1, hasta 0,5 dB con 7,5 mm la A2 y hasta 0,15 dB con 5 mm la B3. Una G.652.D, en cambio, se especifica con curvas de 30 mm de radio, y doblada a 10 mm puede perder varios decibeles por vuelta.

*Diagrama: **Macrocurva y microcurva.** Arriba, una fibra doblada en una curva amplia: la luz (línea naranja) rebota en el borde y sigue. En el centro, la misma fibra en una curva cerrada: en el lado de afuera, parte de la luz sale en flechas hacia el revestimiento y se pierde; la más afectada es la de onda larga. Abajo, una microcurva: el cable se ve recto, pero la fibra, apretada contra una superficie irregular, tiene ondulaciones diminutas, y en cada una se escapa un poco de luz.* ([ver el diagrama](https://aaramirez.github.io/gpon/03-la-luz-en-la-fibra.html#03-diagrama-3))

### Microcurvas: las que no se ven

Una **microcurva** (*microbend*) es una deformación diminuta, de micras, que no se ve: la fibra apretada contra algo irregular. Aparecen cuando el cable se aplasta con una brida demasiado ajustada, cuando se pisa, cuando una grapa lo muerde contra la pared o cuando el frío contrae la cubierta del cable más que el vidrio. Su pérdida se reparte a lo largo del tramo afectado, también crece con la longitud de onda y suele **cambiar con la temperatura**: una casa que «se cae de noche en invierno» puede estar sufriendo microcurvas.

Una fibra muy doblada, además, se fatiga y se puede romper meses después: por eso las cajas tienen guías que obligan a enrollar la reserva en círculos amplios.

Pruébalo con distintas fibras y radios.

> **Laboratorio interactivo: Dobla la fibra**
>
> Elige el tipo de fibra, achica el radio de la curva y suma vueltas. Mira cuánta luz se pierde en cada color (1310, 1490, 1550 y 1625 nm) y qué le pasa a la casa de la manzana 4, que recibía −21,7 dBm en la bajada. Empieza con una G.657.A2 a 15 mm; baja a 7 mm; después cambia a G.652.D con el mismo radio.
>
> Modelo aproximado, ajustado a los máximos de la norma G.657 a 1550 nm (A1: 0,75 dB por vuelta de 10 mm; A2: 0,5 dB a 7,5 mm; B3: 0,15 dB a 5 mm) y al de la G.652 (0,1 dB en 100 vueltas de 30 mm a 1625 nm). Una fibra real puede perder menos; la forma de la curva es la misma.
>
> Se usa en la página: https://aaramirez.github.io/gpon/03-la-luz-en-la-fibra.html#03-lab-2

> **Un caso real.** Un operador FTTH de la región empezó a llevar televisión por la misma fibra, en 1550 nm, a clientes que ya tenían Internet por GPON. En la mayoría de las casas funcionó sin tocar nada. En unas pocas, Internet seguía perfecto pero la imagen se pixelaba. Todas tenían algo en común: acometidas viejas, de fibra G.652, con curvas cerradas en las esquinas y lazos detrás de los muebles. A 1490 nm la curva costaba unas décimas y el servicio de Internet tenía margen; a 1550 nm costaba varias veces más y la señal de video, que necesita más luz, quedaba por debajo de su mínimo. La solución fue cambiar esas acometidas por G.657 y revisar las curvas en cada visita. Desde entonces, en ese operador cada instalación nueva se certifica midiendo también a 1550 nm.

## El decibel sin miedo: por qué las pérdidas se suman y la potencia se mide en dBm

Hasta aquí aparecieron números como «pierde 0,25 dB por km», «el lazo le quita 5 dB» o «la casa recibe −21,7». Todos usan el **decibel** (dB, *decibel*), y conviene perderle el miedo, porque es la unidad con que se diseña, se mide y se repara toda la planta.

> **Imagínalo así.** Piensa en una fotocopia de una fotocopia. Cada copia sale con un porcentaje del contraste de la anterior: el 90 %, digamos. Después de tres copias, ¿cuánto queda? Hay que multiplicar: 0,9 × 0,9 × 0,9 = 0,73. Con diez copias de distintas máquinas, cada una con su porcentaje, la cuenta se vuelve tediosa. Ahora imagina que, en lugar de porcentajes, cada máquina tuviera escrito cuántos «puntos» de contraste quita: 0,5 esta, 1,2 aquella. Para saber cuánto quitan todas juntas, sumas los puntos. Eso es el decibel: **un puntaje que convierte las multiplicaciones en sumas**.

### El decibel: cuánto se pierde

La luz que atraviesa un tramo sale multiplicada por una fracción: la fibra deja pasar el 94 %, el splitter un octavo, el conector el 91 %. En decibeles, cada fracción se convierte en un número que se resta. La cuenta es `pérdida en dB = 10 × log10(potencia que entra ÷ potencia que sale)`, pero no hace falta hacerla: alcanza con una tabla y dos reglas.

| Pérdida | Luz que queda | Cómo recordarlo |
|---|---|---|
| 0,1 dB | 97,7 % | un buen empalme |
| 0,4 dB | 91 % | un conector, en el diseño |
| 1 dB | 79 % |  |
| 3 dB | 50 % | **la mitad** |
| 6 dB | 25 % | la mitad de la mitad |
| 10 dB | 10 % | **la décima parte** |
| 20 dB | 1 % | la centésima parte |
| 30 dB | 0,1 % | la milésima parte |

Las dos reglas: **cada 3 dB, la mitad; cada 10 dB, una décima parte**. Con ellas se estima casi todo de cabeza. Un splitter 1:8 reparte la luz en ocho: la mitad tres veces, 3 + 3 + 3 = 9 dB, más lo que pierde el propio chip; por eso la tabla del capítulo 4 dice 10,5 dB.

Y la ventaja de fondo: **las pérdidas se suman**. Si la luz cruza 4,6 km de fibra a 1490 nm (1,15 dB), dos splitters 1:8 (10,5 + 10,5 dB), cuatro conectores (4 × 0,4 = 1,6 dB) y ocho empalmes (8 × 0,1 = 0,8 dB), la pérdida total es 1,15 + 21 + 1,6 + 0,8 = 24,55 dB, sin multiplicar nada.

### El dBm: cuánta luz hay

El decibel dice cuánto se pierde, pero no cuánta luz hay. Para eso se usa el **dBm** (*decibel-milliwatt*, decibeles referidos a un milivatio): la potencia comparada con 1 milivatio (mW, la milésima parte de un vatio). Cero dBm es exactamente 1 mW; lo que está por encima es positivo y lo que está por debajo, negativo.

| Potencia | En dBm | Dónde aparece |
|---|---|---|
| 2 mW | +3 dBm | un láser típico de OLT GPON clase B+ |
| 1 mW | 0 dBm | la referencia |
| 0,1 mW = 100 µW | −10 dBm |  |
| 0,16 mW = 160 µW | −8 dBm | lo máximo que tolera una ONT GPON clase B+ |
| 6,8 µW | −21,7 dBm | la casa de la manzana 4 |
| 2 µW | −27 dBm | lo mínimo que oye bien una ONT GPON clase B+ |
| 1 µW | −30 dBm |  |

(µW es un **microvatio**, la millonésima parte de un vatio.)

Los dBm se combinan con los dB con una resta: **potencia que llega (dBm) = potencia que sale (dBm) − pérdidas (dB)**. Un láser de +3 dBm con 24,55 dB de pérdidas entrega +3 − 24,55 = −21,55 dBm. Es la cuenta que, con todo detalle, hace el capítulo 6.

El rango de una ONT GPON clase B+ va de **−8 a −27 dBm** (UIT-T G.984.2). Parecen 19 «puntos»; en milivatios es de 0,16 a 0,002: una recibe 80 veces más luz que la otra, y las dos funcionan. El decibel comprime esa enorme diferencia en números manejables. Por debajo de −27 dBm, la ONT empieza a confundir unos con ceros; por encima de −8, la luz la encandila, y hace falta un **atenuador** (*attenuator*), una pieza que resta luz a propósito (capítulo 6).

*Diagrama: **Dos reglas para el mismo número.** A la izquierda, una escala vertical de dBm, de +5 arriba a −35 abajo; la franja verde es el rango de una ONT GPON clase B+, de −8 a −27 dBm, y la marca naranja es la casa de la manzana 4, en −21,7. A la derecha, la misma escala en microvatios, en una regla común: 2.000 µW arriba y apenas 2 µW en el borde de abajo de la franja; casi toda la regla lineal queda vacía, y por eso los técnicos prefieren los dBm. Las líneas punteadas unen el mismo valor en las dos reglas. Abajo, en un recuadro, las dos reglas de bolsillo: «−3 dB = la mitad» y «−10 dB = la décima parte».* ([ver el diagrama](https://aaramirez.github.io/gpon/03-la-luz-en-la-fibra.html#03-diagrama-4))

*Diagrama: **El viaje de un destello de luz, de la central a la casa más lejana.** Cinco participantes: el láser de la OLT, el armario de la entrada del barrio, la caja de la manzana, la roseta de la casa y la ONT; el tiempo corre hacia abajo. ① La luz sale con +3 dBm y cruza el conector del repartidor. ② Recorre 3 km de troncal y llega al splitter 1:8 del armario. ③ Sale de él con una octava parte, y algo menos, por el cable de distribución. ④ Llega al splitter 1:8 de la caja, que vuelve a dividirla. ⑤ Recorre la acometida hasta la roseta. ⑥ La ONT recibe unos −21,6 dBm. A la derecha, la potencia en cada punto, en dBm y en microvatios: se pierde el 99,7 % de la luz, y aun así queda dentro del rango. Las flechas punteadas que vuelven son los ecos de cada conector, que la próxima sección explica.* ([ver el diagrama](https://aaramirez.github.io/gpon/03-la-luz-en-la-fibra.html#03-diagrama-6))

Juega con la cuenta. Fíjate en lo distinto que se ven los mismos pasos en decibeles y en milivatios.

> **Laboratorio interactivo: El decibel en la mano**
>
> Elige la potencia del láser y agrega elementos al camino: kilómetros de fibra, conectores, empalmes y splitters. Arriba verás la potencia en dBm, que baja en escalones que se suman; abajo, la misma luz en microvatios, que se desploma. Prueba el botón «El camino de Las Acacias» y luego agrega un splitter 1:2: mira cómo la luz cae a la mitad y el dBm baja solo 3,4.
>
> Valores de diseño de ejemplo, para la bajada de GPON a 1490 nm. El rango verde es el de una ONT GPON clase B+: de −8 a −27 dBm.
>
> Se usa en la página: https://aaramirez.github.io/gpon/03-la-luz-en-la-fibra.html#03-lab-1

### Práctica (en el navegador): Convierte decibeles en luz con la consola del navegador

La consola de las herramientas de desarrollador (*DevTools*) de cualquier navegador es una calculadora científica. Ábrela con F12 (o Cmd+Opción+J en un Mac con Chrome) y elige la pestaña *Console*. Escribe cada línea y pulsa Enter; solo calcula, no cambia nada.

```
10 * Math.log10(0.5)
10 * Math.log10(1/8)
Math.pow(10, -10.5 / 10)
3 - (0.4 + 4.6 * 0.25 + 10.5 + 10.5 + 5 * 0.4)
Math.pow(10, -21.55 / 10) * 1000
Math.pow(10, -27 / 10) * 1000
```

1. La primera línea da la pérdida de dividir la luz a la mitad; la segunda, la de dividirla en ocho sin pérdidas del chip.
2. La tercera dice qué fracción de la luz sale por cada salida de un splitter 1:8 real, de 10,5 dB.
3. La cuarta es la cuenta de la casa más lejana de Las Acacias, en dBm.
4. Las dos últimas pasan dBm a microvatios: la casa más lejana y el mínimo de la ONT.

**Qué observar:** dividir a la mitad son −3,01 dB y dividir en ocho, −9,03 dB; el splitter real deja pasar 0,089, menos de un octavo (0,125), porque el chip también se queda con algo. La casa más lejana recibe unos −21,55 dBm, que son unos 7 microvatios, frente a los 2 microvatios del mínimo: más del triple de lo necesario, aunque en decibeles parezca «solo» 5,45 de diferencia. Si tu navegador muestra muchos decimales, es normal.

## Reflexiones y conectores en ángulo (APC)

Hasta aquí, toda la luz que se pierde «desaparece»: escapa en una curva o se dispersa en el vidrio. Pero en cada lugar donde la luz cruza de un vidrio a otro, o del vidrio al aire, una pequeña parte **rebota y vuelve hacia atrás**. Es una **reflexión** (*reflection*), como el reflejo tenue que ves en una ventana de noche. En la fibra pasa en cada conector, en cada punta suelta y en cada empalme mal hecho.

La luz reflejada causa dos problemas:

1. **Perturba al láser que la emitió.** Un láser es un instrumento delicado: si le vuelve su propia luz, se pone «nervioso» y su señal se ensucia con ruido.
2. **Se suma como un eco.** La luz reflejada puede rebotar otra vez y llegar a la ONT un poco después que la original. Para Internet es un problema menor; para el video en 1550 nm es grave, porque el eco se ve en la imagen.

La cantidad de luz que vuelve se mide como **pérdida de retorno** (*return loss*), en dB: cuántos decibeles más débil que la luz original vuelve el reflejo. Cuanto **más alto**, mejor: 50 dB de pérdida de retorno quiere decir que vuelve una cienmilésima parte. La norma G.984.2 pide que la red de distribución completa tenga una pérdida de retorno de al menos 32 dB.

### Por qué los conectores PON son verdes

Un **conector** (*connector*) une dos fibras enfrentando sus puntas pulidas dentro de un adaptador. Lo que decide cuánto refleja es la forma de esa punta:

- **PC** (*Physical Contact*, contacto físico): punta levemente redondeada, para que los núcleos se toquen sin aire en el medio. Refleja bastante: pérdida de retorno de unos 40 dB. Hoy casi no se usa en las redes de operador.
- **UPC** (*Ultra Physical Contact*, contacto físico ultra): el mismo redondeo, con un pulido más fino. Llega a unos 50 dB o más. Es **azul** por convención.
- **APC** (*Angled Physical Contact*, contacto físico en ángulo): la punta está pulida con una inclinación de **8 grados**. La luz que rebota no vuelve por el núcleo: sale en ángulo y se pierde en el revestimiento. Llega a 60 dB o más, y es **verde** por convención.

En una PON se usa APC casi en todas partes, por tres razones: hay muchos conectores en el camino y sus reflexiones se suman; el láser de la ONT es barato y sensible a la luz que le vuelve; y si algún día el operador agrega video en 1550 nm, necesita una planta con muy pocos reflejos. El tipo de conector más común es el **SC/APC**, un conector **SC** (*Subscriber Connector*, conector de abonado) con pulido APC: el conector verde y cuadrado que se ve en las cajas y las rosetas; el capítulo 5 cuenta los tipos de conectores y de empalmes.

*Diagrama: **Una punta plana y una en ángulo.** Arriba, dos conectores UPC enfrentados: la luz (naranja) cruza la unión y una pequeña parte rebota de vuelta por el mismo núcleo, hacia el láser (flecha roja punteada); pérdida de retorno de unos 50 dB. Abajo, dos conectores APC con sus caras a 8 grados: el reflejo sale inclinado, choca con el revestimiento y se pierde; pérdida de retorno de 60 dB o más. A la derecha, la regla de color: azul para UPC, verde para APC, y una cruz sobre la mezcla de los dos.* ([ver el diagrama](https://aaramirez.github.io/gpon/03-la-luz-en-la-fibra.html#03-diagrama-5))

### La regla de oro: nunca mezclar verde con azul

Un conector APC y uno UPC entran en el mismo adaptador, pero no encajan bien: una cara está inclinada y la otra no, así que entre los núcleos queda una cuña de aire. El resultado es una pérdida de varios decibeles, un reflejo fuerte y, muchas veces, las puntas rayadas, que ya no sirven aunque después se conecten bien. Un cordón azul en un puerto verde es una de las causas de «potencia baja» que un técnico revisa primero.

### Práctica (en el navegador): Busca en la norma cuánto puede perder una curva

Las recomendaciones vigentes de la UIT-T se descargan gratis. Abre la página de la [G.657](https://www.itu.int/rec/T-REC-G.657), la fibra resistente a curvas, elige la versión en vigor (*In force*) y descarga el PDF en inglés. No necesitas registrarte.

1. Busca la tabla de las fibras de categoría A (*Table A*, «G.657.A attributes») y, dentro de ella, la fila de pérdida por macrocurvas (*Macrobending loss*).
2. Anota, para la A1 y la A2, el radio (*Radius*), el número de vueltas (*Number of turns*) y la pérdida máxima a 1550 y a 1625 nm.
3. Haz lo mismo en la tabla de la categoría B para la B3.
4. Compara cada pérdida a 1625 nm con la de 1550 nm.

**Qué observar:** con una vuelta de 10 mm de radio, la A1 puede perder hasta 0,75 dB a 1550 nm y el doble a 1625; la A2, con 7,5 mm, hasta 0,5 dB, y la B3, con 5 mm, solo 0,15 dB. En todas, el color de onda más larga pierde más: es la razón por la que las curvas se detectan midiendo a 1550 o 1625 nm. Fíjate también en que la norma no promete que una curva no cueste nada: promete un máximo. Si la página de la UIT cambió de diseño, busca «G.657» en su buscador de recomendaciones.

> **En la práctica.** Cuando un cliente llama porque «se corta de vez en cuando» y la OLT muestra que su ONT recibe −26 o −27 dBm, está en el borde: cualquier cambio de temperatura o un mueble que se movió contra la acometida lo saca de rango. Atención no puede ver la curva, pero puede preguntar algo útil: «¿movieron algo cerca del cable blanco fino que entra a la casa?». Y el técnico que llega sabe por dónde empezar: las curvas de la acometida, el conector de la roseta (¿verde con verde?) y el de la caja. Cómo lee la OLT la potencia de cada ONT se cuenta en los cursos [OLT](https://aaramirez.github.io/olt/temario.html) y [ONT](https://aaramirez.github.io/ont/temario.html).

Volvamos al reporte del principio. La casa de la manzana 9 está más cerca que la de la 4, pero el lazo apretado detrás del ropero le quitaba casi 5 dB a 1490 nm: dos tercios de la luz. Con −26,5 dBm, al borde del mínimo, bastaba que alguien empujara el ropero para que se cayera. El técnico volvió, deshizo el lazo, lo reemplazó por una vuelta amplia en una caja de reserva y midió −21,9 dBm.

La idea con la que cierra este capítulo es la que se usará en todo el curso: **en fibra todo se cuenta en decibeles: cada tramo, cada curva y cada conector restan, y las pérdidas se suman.**

### Pruébate

- **¿En qué se diferencia una fibra G.657 de una G.652.D, y dónde se usa cada una?**
  Respuesta: Tienen el mismo grosor y casi el mismo núcleo, pero la G.657 está diseñada para perder mucha menos luz en curvas cerradas. La G.652.D se usa en el troncal y la distribución; la G.657, en acometidas y dentro de los edificios.
- **¿Qué colores usa GPON y cuáles XGS-PON, y en qué sentido va cada uno?**
  Respuesta: GPON baja en 1490 nm y sube en 1310 nm; XGS-PON baja en 1577 nm y sube en 1270 nm.
- **¿Por qué 1310 nm pierde más luz por kilómetro que 1550 nm?**
  Respuesta: Por la dispersión de Rayleigh: las diminutas irregularidades del vidrio desvían mucho más la luz de onda corta.
- **Una curva cerrada en la acometida, ¿afecta más a la bajada o a la subida de GPON?**
  Respuesta: A la bajada, en 1490 nm: los colores de onda larga escapan antes en las curvas. La subida, en 1310 nm, sufre menos.
- **Una casa recibe −24 dBm y se le agrega un conector sucio que pierde 3 dB. ¿Cuánto recibe ahora y qué fracción de la luz perdió?**
  Respuesta: −27 dBm: perdió la mitad de la luz y quedó justo en el mínimo de una ONT GPON clase B+.
- **¿Por qué no se debe conectar un cordón azul en un adaptador verde?**
  Respuesta: Porque el azul es UPC, de punta plana, y el verde es APC, de punta a 8 grados: no encajan, queda aire entre los núcleos, se pierden varios decibeles, se refleja mucha luz y las puntas se pueden rayar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la dispersión cromática y por qué empieza a ser un problema en las PON de 10 Gbps y más?
   Pista: busca «dispersión cromática fibra G.652 1310 1550».
2. ¿Cómo se fabrica una fibra de bajo pico de agua y por qué el agua absorbe luz justo cerca de 1383 nm?
   Pista: busca «OH absorption peak 1383 nm fibra».
3. ¿Qué es el diámetro de campo modal (*mode field diameter*) y por qué un empalme entre fibras distintas puede mostrar una «ganancia» falsa en un OTDR?
   Pista: busca «OTDR gainer mode field diameter mismatch».
4. ¿Qué otras unidades usan decibeles, como dBi, dBµV o dB SPL, y a qué se refiere cada una?
5. ¿Qué es la interferencia Raman entre la bajada de 1490 nm y el video de 1550 nm cuando viajan juntos?
   Pista: busca «Raman crosstalk RF video overlay GPON».

### Para saber más

- [La fibra y la red de distribución óptica, capítulo 17 de Cómo funciona un telco](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html) · lectura
- [Recomendación UIT-T G.652: fibra monomodo](https://www.itu.int/rec/T-REC-G.652) · norma
- [Recomendación UIT-T G.657: fibra resistente a curvas para la red de acceso](https://www.itu.int/rec/T-REC-G.657) · norma
- [El decibel en la fibra óptica, de la Fiber Optic Association (inglés)](https://www.thefoa.org/tech/ref/basic/dB.html) · lectura
- [Reflectancia y pérdida de retorno, de la Fiber Optic Association (inglés)](https://www.thefoa.org/tech/ref/testing/test/reflectance.html) · lectura
- [Decibelio (Wikipedia)](https://es.wikipedia.org/wiki/Decibelio) · lectura
