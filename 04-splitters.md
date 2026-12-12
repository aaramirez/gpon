---
titulo: "Splitters: repartir la luz sin electricidad"
curso: "GPON: la red óptica pasiva"
posicion: "Capítulo 04 de 13"
url: https://aaramirez.github.io/gpon/04-splitters.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Splitters: repartir la luz sin electricidad

*Un pedazo de vidrio del tamaño de un fósforo reparte la luz de un puerto entre 2, 8 o 64 casas, sin enchufe y sin software. Este capítulo explica cómo lo hace, cuánta luz cobra por cada división y cómo Fibra Ejemplo decide dónde ponerlos en Las Acacias.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/04-splitters.html.

En la oficina de ingeniería de Fibra Ejemplo, el plano de Las Acacias tiene ya la central, el troncal de 3 km y un armario dibujado en la entrada del barrio. Falta la decisión que más va a pesar en los próximos veinte años: **dónde se divide la luz y en cuántas partes**. Hay dos propuestas sobre la mesa. La de Pablo, el diseñador más antiguo: «un splitter grande en el armario, 1:64, y una fibra por casa; todo en un solo lugar». La de Andrea, que viene de construir edificios: «dos etapas, 1:8 en el armario y 1:8 en cada caja; menos fibra por las calles». Finanzas pregunta cuál es más barata. Operaciones pregunta cuál es más fácil de reparar. Y los dos diseñadores coinciden en algo: la cuenta de la luz da casi igual.

Este capítulo explica por qué da casi igual, qué es lo que de verdad cambia entre una propuesta y la otra y cuál elige Fibra Ejemplo.

## Qué hace un splitter: la analogía del prisma

Un **splitter** (divisor óptico) es una pieza pasiva que toma la luz que entra por una fibra y la reparte entre varias fibras de salida. No tiene electricidad, ni circuitos, ni software: divide la luz por la forma del vidrio. Es la pieza que hace posible la **PON** (*Passive Optical Network*, red óptica pasiva): gracias a ella, un solo puerto de la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central, alimenta a decenas de **ONT** (*Optical Network Terminal*, terminal de red óptica), los equipos de cada casa.

> **Imagínalo así.** Piensa en un prisma de vidrio que reparte un rayo de sol en varios rayos. Cada rayo que sale es más débil que el que entró: la luz no se multiplica, se reparte. Si lo divides en dos, cada mitad tiene la mitad de la luz; en ocho, una octava parte. Y el prisma no sabe nada de lo que lleva la luz: no elige a quién le manda qué. Todo lo que entra sale por todas partes. Un splitter hace lo mismo, con una diferencia: no separa colores, sino que copia **todos** los colores a todas sus salidas en partes iguales.

De la analogía salen las tres propiedades que importan en el resto del curso:

1. **Divide la potencia, no la información.** Cada salida recibe una copia completa de todo lo que manda la OLT, con menos luz. Por eso todas las ONT reciben la bajada de todas las demás, y hace falta identificar y cifrar lo de cada una (capítulo 7).
2. **No distingue colores.** Un splitter de PON está hecho para trabajar igual en toda la ventana, de 1260 a unos 1625 nanómetros (nm, la unidad con que se nombran los colores de luz, capítulo 3). Por eso la misma planta sirve para **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits), para **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits) y para lo que venga (capítulo 10).
3. **Funciona en los dos sentidos.** En la bajada, reparte; en la subida, junta la luz de todas las ONT en la fibra que va a la central. Y en los dos sentidos cobra la misma pérdida: la luz de una casa que sube por un splitter 1:8 también llega con unos 10,5 dB menos (dB, decibeles, la unidad de pérdida que explica el capítulo 3).

Ese tercer punto sorprende a mucha gente. Parece que, al «juntar» ocho fibras en una, la luz de las ocho se sumara. No: cada ONT habla en su turno, sola, y de su luz solo una octava parte, más o menos, entra en la fibra de subida. El resto se pierde en el vidrio. Un splitter es simétrico: cobra lo mismo de ida que de vuelta.

*Diagrama: **Un splitter, de ida y de vuelta.** Cinco participantes: la OLT, el splitter 1:8 del armario, el splitter 1:8 de la caja y dos ONT, la de la casa 12 y la de la casa 13; el tiempo corre hacia abajo. En la bajada (① a ③), la OLT emite +3 dBm (decibeles referidos a un milivatio, capítulo 3); el armario copia esa luz a sus ocho salidas, cada una con unos 10,5 dB menos, y la caja la vuelve a copiar a sus ocho: las dos ONT reciben lo mismo. En la subida (④ a ⑥), la casa 12 emite en su turno +2 dBm; al cruzar la caja y el armario pierde los mismos 10,5 dB en cada uno, y a la OLT le llega una luz débil pero suficiente. La luz de la casa 12 casi no sale por la salida de la casa 13: el splitter la manda hacia la central. A la derecha, las fases y lo que hace el splitter en cada una: copiar o juntar, y cobrar lo mismo.* ([ver el diagrama](https://aaramirez.github.io/gpon/04-splitters.html#04-diagrama-5))

## PLC y FBT: dos formas de fabricarlo

Hay dos tecnologías para fabricar un splitter, y en la planta se ven las dos.

### FBT: fibras fundidas y estiradas

El **FBT** (*Fused Biconical Taper*, cono bicónico fundido) es la técnica más antigua. Se toman dos fibras, se tuercen juntas, se calientan hasta que el vidrio se ablanda y se estiran. En la zona estirada, los núcleos quedan tan juntos que la luz de uno «se pasa» al otro. Según cuánto se estire, la luz se reparte mitad y mitad o en cualquier otra proporción: 70/30, 90/10.

- **A favor:** es barato para divisiones chicas (1:2, 1:4) y permite hacer **splitters desbalanceados** (*unbalanced splitters*), que reparten la luz en partes desiguales, con mucha facilidad.
- **En contra:** su reparto cambia un poco con el color de la luz, y para divisiones grandes hay que encadenar muchos, con lo que la uniformidad empeora y el tamaño crece.

### PLC: un circuito de luz en un chip

El **PLC** (*Planar Lightwave Circuit*, circuito óptico plano) es un chip de vidrio sobre una base de silicio, con caminos de luz grabados como las pistas de un circuito. Cada camino se bifurca en dos, cada rama vuelve a bifurcarse, y así: tres bifurcaciones seguidas dan 8 salidas; seis, 64. En una punta del chip se pega la fibra de entrada y en la otra, una fila de fibras de salida.

- **A favor:** reparte la luz de forma pareja entre todas las salidas, funciona casi igual en todos los colores de la ventana y cabe en un tubito de pocos centímetros aunque tenga 32 o 64 salidas.
- **En contra:** es más caro para divisiones chicas y no se presta para repartos desiguales.

En la práctica, **las redes PON usan PLC para casi todo** (1:4 en adelante) y FBT para los 1:2 y para los desbalanceados. Las dos tecnologías siguen normas comunes, como la **G.671** de la **UIT-T** (*ITU Telecommunication Standardization Sector*, sector de normalización de la Unión Internacional de Telecomunicaciones), que fija las características de los componentes ópticos pasivos, y las **Telcordia GR-1209** y **GR-1221**, que fijan sus ensayos y su confiabilidad.

*Diagrama: **Dos formas de dividir la luz.** Arriba, un splitter FBT: dos fibras torcidas, fundidas y estiradas en el centro; la luz que entra por una sale repartida por las dos, en la proporción que dejó el estiramiento. Abajo, un chip PLC visto desde arriba: un camino de luz que se bifurca en dos, en cuatro y en ocho, grabado en vidrio sobre silicio, con una fibra pegada a la entrada y ocho a la salida. A la derecha, lo que conviene de cada uno: FBT para 1:2 y repartos desiguales; PLC para 1:4 en adelante y repartos parejos.* ([ver el diagrama](https://aaramirez.github.io/gpon/04-splitters.html#04-diagrama-1))

Los splitters vienen en varios formatos: el **chip desnudo** dentro de un tubo de acero, para meter en una bandeja de empalmes; una **cajita con colas de fibra** (*pigtails*) que salen ya con conectores; o un **casete** que se enchufa en un bastidor del armario. El formato no cambia la luz, pero sí cuánto cuesta instalarlo y reemplazarlo.

## La pérdida de cada división

Repartir la luz en N partes iguales deja en cada salida una N-ésima parte. En decibeles, eso es `10 × log10(N)`: 3 dB para 1:2, 9 dB para 1:8, 18 dB para 1:64. Es la **pérdida ideal** (*ideal splitting loss*), lo que se pierde solo por repartir, y no hay forma de evitarla: es física pura.

Un splitter real pierde un poco más. El chip no es perfecto, las uniones de fibra cuestan algo y no todas las salidas reciben exactamente lo mismo. Ese extra se llama **pérdida en exceso** (*excess loss*). Sumadas, dan la **pérdida de inserción** (*insertion loss*), la que publica el fabricante como máximo garantizado. Este curso, como toda la biblioteca, usa como referencia los valores de la hoja de datos pública de un splitter PLC sin conectores:

| División | Pérdida ideal | Pérdida de inserción de referencia | Extra del propio splitter | Luz que llega a cada salida |
|---|---|---|---|---|
| 1:2 | 3,0 dB | **3,4 dB** | 0,4 dB | 46 % |
| 1:4 | 6,0 dB | **7,3 dB** | 1,3 dB | 19 % |
| 1:8 | 9,0 dB | **10,5 dB** | 1,5 dB | 8,9 % |
| 1:16 | 12,0 dB | **13,5 dB** | 1,5 dB | 4,5 % |
| 1:32 | 15,1 dB | **16,7 dB** | 1,6 dB | 2,1 % |
| 1:64 | 18,1 dB | **20,4 dB** | 2,3 dB | 0,9 % |

*Diagrama: **Lo que cobra cada división.** Seis pares de barras, de 1:2 a 1:64. La barra clara es la pérdida ideal, solo por repartir: sube 3 dB cada vez que la división se duplica. La barra oscura agrega lo que pierde el propio splitter: de 0,4 dB en el 1:2 a 2,3 dB en el 1:64. A la derecha de cada par, la pérdida de inserción de referencia y, en gris, qué parte de la luz llega a cada casa. La línea punteada marca 28 dB, la pérdida que tolera un enlace GPON clase B+: un 1:64 solo ya se lleva casi tres cuartos de ese presupuesto.* ([ver el diagrama](https://aaramirez.github.io/gpon/04-splitters.html#04-diagrama-2))

Dos cosas más de la hoja de datos que conviene saber leer:

- **Uniformidad** (*uniformity*): cuánto puede variar la pérdida de una salida a otra. En un 1:32, hasta 1,5 dB. Por eso el diseño se hace con el máximo, no con el promedio: alguna casa va a quedar en la peor salida.
- **Con o sin conectores.** Si el splitter trae sus colas con conectores, la hoja suma la pérdida de esos conectores: un 1:8 con conectores ronda los 11 dB en lugar de 10,5. Al hacer la cuenta completa hay que saber cuál de los dos números se usó, para no contar dos veces los conectores (capítulo 6).

### Práctica (en el navegador): Lee la hoja de datos de un splitter PLC

Abre la [hoja de datos pública de una familia de splitters PLC](https://www.prysmian.com/sites/www.prysmian.com/files/media/documents/AC005-06_PLC_Splitters.pdf) de un fabricante del mercado (Prysmian, uno entre muchos; se usa solo como ejemplo público). Es un PDF de dos páginas, en inglés.

1. En la primera página, busca la tabla de modelos: ¿qué tecnología usa el 1x2 y cuál el resto?
2. En la segunda página hay dos tablas: sin conectores (*Un-connectorised*) y con conectores (*Pre-connectorised*). Anota la pérdida de inserción (*Insertion Loss*) del 1x8 y del 1x64 en cada una.
3. Anota la uniformidad (*Uniformity of I.L*) del 1x8 y del 1x64.
4. Busca el rango de longitudes de onda (*Wavelength Range*) y compáralo con los colores de la PON del capítulo 3.

**Qué observar:** el 1x2 es «FB», fibra fundida (FBT), y del 1x4 en adelante todos son PLC, como dice el texto. La tabla sin conectores trae justo los valores de referencia de este curso (10,5 dB el 1x8, 20,4 dB el 1x64), y la de conectores suma alrededor de medio decibel. La uniformidad crece con la división: 1,0 dB en el 1x8 y 1,8 dB en el 1x64. Y el rango, de 1260 a 1600 nm, cubre todos los colores de servicio pero no la luz de prueba de 1625 o 1650 nm: un detalle que importa si algún día se quiere vigilar la fibra con esa luz a través del splitter (capítulo 12). La hoja también ofrece splitters 2xN, con dos entradas, que se usan para proteger el troncal o para conectar un equipo de medición.

## Centralizado o en cascada: 1:64 en un punto frente a 1:8 × 1:8

Volvamos a la mesa de Pablo y Andrea. Para llegar a 64 casas por puerto se puede dividir una sola vez o en dos etapas.

- **Centralizado** (*centralized split*): un solo splitter grande, 1:64, en un punto, normalmente el armario. De él sale **una fibra por casa** que recorre las calles hasta cada acometida.
- **En cascada** (*cascaded split*), o distribuido: un primer splitter en el armario y un segundo en cada caja de la calle. Con 1:8 × 1:8, del armario salen 8 fibras por puerto, cada una hasta una caja, y la caja reparte entre sus 8 casas. Otras combinaciones dan el mismo 64: 1:4 × 1:16, 1:2 × 1:32, 1:16 × 1:4.

¿Y la luz? Como los decibeles se suman, la cuenta es inmediata:

| Diseño | Pérdida de los splitters |
|---|---|
| 1:64 centralizado | 20,4 dB |
| 1:2 × 1:32 | 3,4 + 16,7 = 20,1 dB |
| 1:4 × 1:16 | 7,3 + 13,5 = 20,8 dB |
| 1:8 × 1:8 | 10,5 + 10,5 = 21,0 dB |

Las cuatro quedan dentro de un decibel. La cascada suma además un par de conectores en la caja, unos 0,8 dB más. **La luz casi no decide entre los diseños; deciden la fibra, el costo y la operación.**

|  | Centralizado 1:64 | Cascada 1:8 × 1:8 |
|---|---|---|
| Fibras que salen del armario hacia las calles | una por casa: 512 en Las Acacias | una por caja: 64 en Las Acacias |
| Cables de distribución | gruesos, de muchas fibras | delgados |
| Dónde buscar una falla de splitter | en un solo lugar | en el armario o en la caja |
| Puertos de OLT bien aprovechados | sí: cualquier casa puede ir a cualquier puerto con un cordón en el armario | menos: las casas de una caja quedan atadas al puerto de su splitter |
| Inversión inicial | todos los cables de distribución desde el día uno | los splitters de las cajas se pueden instalar a medida que se vende |
| Conectores en el camino | menos | dos más por casa |
| Dónde conviene | edificios y zonas muy densas, con distancias cortas | barrios de casas y zonas extensas |

*Diagrama: **Las Acacias con dos diseños.** Arriba, centralizado: de la central sale el troncal hasta el armario de la entrada, donde ocho splitters 1:64, uno por puerto, reparten la luz; del armario sale un cable de distribución grueso, con una fibra por casa, que recorre las 32 manzanas. Abajo, en cascada: en el armario, ocho splitters 1:8; de cada uno salen ocho fibras, por cables delgados, hasta las cajas de las manzanas, y cada caja tiene dos splitters 1:8, uno para cada mitad de la manzana. A la derecha, la cuenta de los dos: 8 puertos y unos 21 dB de splitters en ambos; 512 fibras de distribución frente a 64.* ([ver el diagrama](https://aaramirez.github.io/gpon/04-splitters.html#04-diagrama-3))

Fibra Ejemplo elige **la cascada 1:8 × 1:8**. En el armario de la entrada, ocho splitters 1:8, uno por cada puerto de la OLT. En cada una de las 32 manzanas, una caja con lugar para **dos splitters 1:8**, cada uno alimentado por una fibra distinta desde el armario: 16 salidas para las 16 casas. Cada puerto de la OLT, entonces, atiende a cuatro manzanas.

Las razones de Andrea convencieron a finanzas y a operaciones a la vez: los cables de las calles son de pocas fibras, más baratos y fáciles de tender por los postes; y el segundo splitter de cada caja se instala recién cuando la manzana pasa de ocho clientes, así que buena parte de los splitters se compra cuando ya hay quien los pague. Pablo dejó anotado su punto, que es cierto: en los dos edificios de departamentos que se construirán en el lote del fondo, el diseño será centralizado, en el sótano.

Prueba tú los diseños para el barrio y fíjate en qué cambia y qué no.

> **Laboratorio interactivo: Diseñador de splitters**
>
> Elige la división del armario y la de cada caja para las 512 casas de Las Acacias, y cuántas de esas casas contratan el servicio. Mira la pérdida total de los splitters, cuántos puertos de OLT se usan, cuántas fibras salen del armario hacia las calles, cuánta luz llega a la casa más lejana y cuántos splitters de caja hacen falta el primer año. Compara 1:64 centralizado, 1:8 × 1:8 y 1:4 × 1:16; después prueba 1:8 × 1:16 y mira qué pasa con la luz y con la velocidad por casa.
>
> Las Acacias: 512 casas en 32 manzanas de 16; casa más lejana a 4,6 km. Bajada de GPON a 1490 nm, láser de +3 dBm, 0,25 dB/km, pérdidas de referencia de los splitters y 0,4 dB por conector (uno en la central, dos por cada splitter, uno en la roseta). Rango de la ONT clase B+: −8 a −27 dBm; se pide un margen de 3 dB.
>
> Se usa en la página: https://aaramirez.github.io/gpon/04-splitters.html#04-lab-1

### Práctica (en la terminal): Todas las cascadas que llegan a 64, en una línea

Vas a pedirle a la terminal que sume las pérdidas de referencia de todas las combinaciones de dos splitters que dan 64 casas por puerto. Solo calcula: no toca ninguna red.

```
# Windows (PowerShell)
$p=@{2=3.4;4=7.3;8=10.5;16=13.5;32=16.7;64=20.4}; foreach($a in 2,4,8,16,32){$b=64/$a; "1:$a x 1:$b = $($p[$a]+$p[$b]) dB"}

# macOS y Linux
awk 'BEGIN{p[2]=3.4;p[4]=7.3;p[8]=10.5;p[16]=13.5;p[32]=16.7;p[64]=20.4;for(a=2;a<=32;a*=2){b=64/a;print "1:" a " x 1:" b " = " p[a]+p[b] " dB"}}'
```

1. Compara cada resultado con los 20,4 dB del 1:64 centralizado.
2. Cambia el `64` del comando por `128` y agrega `128=24.0` a la lista de pérdidas (un valor típico de un 1:128): ¿cuánto cuesta duplicar la división?
3. Resta 28, la pérdida que tolera un enlace GPON clase B+, menos cada resultado: es lo que queda para la fibra, los conectores y el margen.

**Qué observar:** todas las cascadas quedan entre 20,1 y 21 dB, a menos de un decibel del 1:64: por eso la decisión se toma por la fibra y la operación, no por la luz. Con 128 casas la cuenta sube unos 3 dB, la mitad de la luz, y con clase B+ quedan menos de 4 dB para todo lo demás: muy justo. Por eso 1:128 casi siempre pide ópticas clase C+.

## Splitters desbalanceados: más luz para el tramo largo

Un splitter parejo le da a cada salida lo mismo. Eso tiene sentido cuando todas las casas están más o menos a la misma distancia, como en un barrio. Pero imagina una carretera que sale de Las Acacias hacia un caserío a 12 km, con un grupo de casas a la salida del barrio y otro al final del camino. Con un splitter parejo, el grupo cercano recibe luz de sobra y el lejano, la justa.

Un **splitter desbalanceado** (*unbalanced* o *asymmetric splitter*) reparte la luz en partes desiguales: 70/30, 80/20, 90/10. La salida pequeña, el **derivador** (*tap*), alimenta a las casas cercanas; la grande sigue por la carretera hacia las lejanas. Se fabrican con la técnica FBT. Estas son sus pérdidas aproximadas, que salen de la parte ideal más unos 0,4 dB del propio acoplador:

| Reparto | Salida grande | Salida pequeña |
|---|---|---|
| 50/50 | 3,4 dB | 3,4 dB |
| 60/40 | 2,6 dB | 4,4 dB |
| 70/30 | 2,0 dB | 5,6 dB |
| 80/20 | 1,4 dB | 7,4 dB |
| 90/10 | 0,9 dB | 10,4 dB |
| 95/5 | 0,6 dB | 13,4 dB |

El truco es **pagar con luz que sobra**. Las casas cercanas tienen pocos kilómetros de fibra, así que pueden aceptar un derivador que les quita más; a cambio, la salida grande pierde muy poco y la luz llega con fuerza al final del camino. Los diseños de carretera encadenan varios: en cada caja, un derivador saca un poco para ese tramo y el resto sigue, como una tubería que va dejando agua en cada casa.

*Diagrama: **Una carretera con derivadores.** De izquierda a derecha, la central, 3 km de troncal y una fibra que sigue por la carretera. En el kilómetro 3, un acoplador 70/30 saca el 30 % hacia la caja de la salida del barrio, con un splitter 1:16; el 70 % sigue. En el kilómetro 8, otro acoplador 80/20 saca el 20 % hacia una caja 1:8 a mitad de camino. Al final, en el kilómetro 15, el resto llega a la caja 1:32 del caserío. Debajo de cada caja, la luz que recibe su casa con el láser de la OLT en su mínimo (+1,5 dBm): las tres quedan entre −20 y −24 dBm. Con acopladores parejos, 50/50, la del caserío caería a −27,4 dBm, fuera de rango.* ([ver el diagrama](https://aaramirez.github.io/gpon/04-splitters.html#04-diagrama-4))

El precio de este diseño es la rigidez. Cada caja vive de lo que le dejaron pasar las anteriores: si un día se cambia un derivador, o se agrega una caja en el medio, hay que rehacer la cuenta de todas las que vienen detrás. Y la luz de cada casa depende de todo el camino, así que documentar bien qué reparto hay en cada punto es obligatorio.

> **Laboratorio interactivo: Desbalanceado o parejo**
>
> Reparte la luz de un acoplador entre una caja cercana, a la salida del barrio, y una lejana, en un caserío. Mueve el reparto, la distancia del caserío y la división de cada caja, y mira cuánta luz llega a la casa de cada una frente al rango de la ONT. Empieza con 50/50 y el caserío a 17 km; después busca el reparto que deja a las dos casas con margen.
>
> Bajada de GPON a 1490 nm (0,25 dB/km), troncal de 3 km, la caja cercana a 0,5 km del acoplador, cuatro conectores de 0,4 dB en cada camino. Pérdidas del acoplador aproximadas: la parte ideal más 0,4 dB. Verde: con 3 dB de margen sobre −27 dBm; naranja punteado: dentro del rango pero sin margen; rojo: fuera de rango.
>
> Se usa en la página: https://aaramirez.github.io/gpon/04-splitters.html#04-lab-2

## Cuántos clientes por puerto: la división y la ocupación esperada

La división fija un techo: con 1:64, un puerto no puede tener más de 64 casas. Pero un puerto rara vez está lleno. Las 512 casas de Las Acacias son **casas pasadas** (*homes passed*), casas frente a las que ya pasa la fibra; las que contratan son **casas conectadas** (*homes connected*). La proporción entre las dos es la **penetración** (*take rate*). Fibra Ejemplo espera un 40 % el primer año y un 60 % al tercero: unos 26 clientes por puerto al principio y unos 38 después.

¿Por qué no elegir 1:32 y tener puertos más holgados? Se puede, y algunos operadores lo hacen donde esperan muchos planes altos. Tiene dos ventajas: 3 dB más de luz para la casa más lejana y la mitad de casas compartiendo la capacidad del puerto. Pero cuesta el doble de puertos de OLT, la mitad de ellos con poca gente durante años. La decisión es una apuesta sobre el futuro:

- **División grande (1:64)**: menos puertos y menos inversión en la central; si la penetración o los planes crecen mucho, habrá que dividir el sector más adelante.
- **División chica (1:32 o 1:16)**: más luz y más capacidad por casa desde el primer día, y más puertos parados al principio.

La cascada deja una salida intermedia. Si un día un puerto de Las Acacias se llena de tráfico, en el armario se pueden separar sus ocho fibras hacia las cajas: cuatro siguen en el splitter de ese puerto y las otras cuatro pasan a un splitter nuevo, conectado a un puerto libre de la OLT. Es trabajo de una tarde en el armario, sin tocar las cajas ni las casas. Cuántos clientes caben en la capacidad de un puerto es del capítulo 10, y cómo se vigila la ocupación de cada puerto desde la central, del curso [OLT](https://aaramirez.github.io/olt/temario.html).

> **En la práctica.** Para ventas, la división se traduce en una pregunta concreta: «¿hay lugar en la caja?». Una caja con sus salidas ocupadas no admite otra casa aunque el puerto tenga capacidad de sobra. Por eso los sistemas de planta registran qué salida de qué splitter tiene cada cliente, y por eso antes de vender en una manzana alguien revisa si su caja tiene salidas libres o si hace falta instalar el segundo splitter. Para finanzas, la cascada convierte una parte de la inversión de construcción en un gasto que llega con cada venta.

## Dónde se instalan: armario, caja en el poste o sótano del edificio

Un splitter cabe en cualquier lugar donde la fibra esté protegida. Los lugares habituales son cuatro, y cada uno tiene su lógica:

| Lugar | Qué splitter suele llevar | Por qué ahí |
|---|---|---|
| **La central**, en el repartidor de fibra | casi nunca; a veces un 1:2 o un 1:4 | solo cuando las casas están muy cerca de la central; si no, se llenaría la central de fibras |
| **El armario de calle** (*cabinet*), un gabinete en la vereda | la primera etapa de una cascada, o el 1:64 de un diseño centralizado | es el punto donde el troncal se abre hacia las calles; tiene espacio para bandejas y cordones |
| **La caja del poste o de la fachada** | la segunda etapa: 1:8 o 1:16 | queda a pocos metros de cada casa; de ahí salen las acometidas |
| **El sótano o el cuarto técnico de un edificio** | un 1:16 o 1:32 centralizado para todo el edificio | las distancias son cortas y cada departamento recibe su fibra por la columna del edificio |

Dentro de esas cajas, el splitter va en una **bandeja** (*tray*) junto a los empalmes, o como casete enchufable. En el poste también hay cajas de empalme cerradas, herméticas, que pueden guardar un splitter sin dar salidas a clientes. Cómo son las cajas por dentro, cómo se rotulan y qué es cada tramo de la planta es el tema del capítulo 5.

> **Un caso real.** Un operador FTTH de la región construyó sus primeros barrios con un solo splitter 1:32 en cada caja de poste, alimentado directo desde la central: una etapa, cajas grandes y un puerto de OLT por caja. Funcionó, pero con poca gente por caja los puertos quedaron casi vacíos durante años. En los barrios siguientes pasó a una cascada con la primera etapa en armarios de calle, que le permitió llenar cada puerto con cuatro u ocho cajas. La lección que dejó escrita en su manual de diseño: decidir la división pensando en la casa más lejana, y decidir dónde ponerla pensando en cuántas casas van a contratar de verdad.

La idea con la que cierra este capítulo es la regla que se usa en todo diseño de PON: **cada vez que la luz se divide a la mitad se pierden unos 3 dB; la división se elige pensando en la casa más lejana**, y el lugar del splitter, pensando en la fibra, el costo y cómo se va a crecer.

### Pruébate

- **¿Qué le pasa a la información cuando la luz cruza un splitter?**
  Respuesta: Nada: cada salida recibe una copia completa de todo, con menos luz. El splitter divide la potencia, no la información.
- **¿En qué se diferencian un splitter PLC y uno FBT, y para qué se usa cada uno?**
  Respuesta: El PLC es un chip con caminos de luz que se bifurcan: reparte parejo en todos los colores y se usa de 1:4 en adelante. El FBT son fibras fundidas y estiradas: barato para 1:2 y fácil de hacer desbalanceado.
- **Un 1:64 pierde 20,4 dB y un 1:8 × 1:8, 21 dB. Si la luz es casi igual, ¿qué decide entre los dos?**
  Respuesta: La cantidad de fibra que recorre las calles, la inversión inicial, la facilidad para crecer y reparar, y la densidad de la zona.
- **¿Cuánto pierde la luz de una ONT que sube por un splitter 1:8?**
  Respuesta: Lo mismo que en la bajada, unos 10,5 dB: el splitter es simétrico, no suma la luz de las casas.
- **¿Para qué sirve un splitter 90/10 en una carretera?**
  Respuesta: Para sacar un 10 % de la luz hacia casas cercanas, que tienen luz de sobra, y dejar seguir el 90 % hacia las lejanas, perdiendo menos de un decibel en ese camino.
- **Con una penetración del 40 %, ¿cuántos clientes tiene en promedio un puerto 1:64?**
  Respuesta: Unos 26: el 40 % de 64.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las normas Telcordia GR-1209 y GR-1221 y qué ensayos le hacen a un splitter antes de venderlo?
   Pista: busca «GR-1221 reliability passive optical components».
2. ¿Qué es la pérdida dependiente de la polarización (PDL) que aparece en las hojas de datos de los splitters?
   Pista: busca «polarization dependent loss splitter».
3. ¿Qué es la directividad de un splitter y por qué una ONT no ve directamente la luz de subida de su vecina?
   Pista: busca «directivity optical splitter».
4. ¿Cómo se fabrica un chip PLC: qué tiene que ver con la fotolitografía de los chips electrónicos?
   Pista: busca «PLC splitter fabrication silica on silicon».
5. ¿Qué es un splitter 2xN y cómo se usa para proteger el troncal de una PON?
   Pista: busca «2xN splitter PON type B protection».

### Para saber más

- [La fibra y la red de distribución óptica, capítulo 17 de Cómo funciona un telco](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html) · lectura
- [Hoja de datos pública de splitters PLC de Prysmian (inglés)](https://www.prysmian.com/sites/www.prysmian.com/files/media/documents/AC005-06_PLC_Splitters.pdf) · referencia
- [Fiber-optic splitter (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Fiber-optic_splitter) · lectura
- [FTTH y redes PON, de la Fiber Optic Association (inglés)](https://www.thefoa.org/tech/ref/appln/FTTH-PON.html) · lectura
- [Recomendación UIT-T G.671: componentes ópticos pasivos](https://www.itu.int/rec/T-REC-G.671) · norma
