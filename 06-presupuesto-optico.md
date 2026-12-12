---
titulo: "El presupuesto óptico: ¿llega la luz a la casa más lejana?"
curso: "GPON: la red óptica pasiva"
posicion: "Capítulo 06 de 13"
url: https://aaramirez.github.io/gpon/06-presupuesto-optico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El presupuesto óptico: ¿llega la luz a la casa más lejana?

*Antes de tender un metro de fibra, el diseñador hace una resta: la luz que sale de la OLT menos todo lo que se pierde en el camino. Si lo que queda no alcanza para la casa más lejana, con margen para los próximos veinte años, el diseño no sirve. Este capítulo hace esa cuenta para Las Acacias.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/06-presupuesto-optico.html.

En la oficina de ingeniería de Fibra Ejemplo, la diseñadora de la red de Las Acacias tiene el plano terminado: el troncal, el armario con sus splitters de 1:8, las 32 cajas NAP con sus splitters de 1:8 y el recorrido de cada acometida. Antes de mandarlo a construir le falta una firma, y esa firma depende de una sola cuenta: **¿le llega suficiente luz a la casa 12-15, la del fondo del barrio, a 4,6 km de la central?**

La pregunta tiene dos puntas. De un lado está la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que emite la luz; del otro, la **ONT** (*Optical Network Terminal*, terminal de red óptica), la caja de la casa que la recibe. En el medio, todo lo que el capítulo 5 instaló: fibra, conectores, empalmes, el splitter del armario y el de la **caja NAP** (*Network Access Point*, punto de acceso a la red) de la manzana. La luz se mide en **dBm** (decibeles referidos a un milivatio) y lo que se pierde en el camino, en **dB** (decibeles), las dos unidades que explicó el capítulo 3.

Si la respuesta es «sí, con margen», el diseño se construye. Si es «sí, pero justo», hay que decidir qué cambiar antes de gastar un peso. Y si es «no», el plano vuelve a la mesa. Esa cuenta se llama **presupuesto óptico** (*optical power budget*, o *link budget*), y es la única cuenta de la planta que nadie se salta. Este capítulo la arma paso a paso, con las piezas que el capítulo 5 puso en la calle y las pérdidas que midieron los capítulos 3 y 4.

## La analogía del tanque de agua

> **Imagínalo así.** Piensa en un tanque de agua en lo alto de un cerro que abastece a un barrio. El agua sale del tanque con una presión; en el camino, cada metro de cañería la frena un poco, cada codo un poco más, cada unión pierde algo y, sobre todo, cada vez que la cañería se divide en ramales la presión se reparte. En la llave de la última casa, la del fondo, tiene que quedar una presión mínima, o la ducha no funciona. Pero tampoco puede llegar con demasiada presión, porque revienta la manguera de la lavadora. Y un buen ingeniero no diseña para que llegue justo el mínimo: deja un sobrante, porque sabe que con los años las cañerías se ensucian, que algún día habrá que cortar y unir un tramo roto y que en invierno el agua se comporta distinto.

La traducción es directa:

| En el agua | En la fibra |
|---|---|
| La presión con que sale del tanque | La **potencia de salida** del láser de la OLT, en dBm |
| Lo que frena cada metro de cañería | La atenuación de la fibra, en dB por kilómetro |
| Los codos y las uniones | Los conectores y los empalmes |
| Los ramales que reparten la presión | Los splitters |
| La presión mínima en la llave | La **sensibilidad** (*sensitivity*) del receptor: la luz mínima con la que todavía entiende |
| La presión que revienta la manguera | La **sobrecarga** (*overload*): la luz máxima que el receptor aguanta |
| El sobrante para el futuro | El **margen** (*margin*) |

Y como el capítulo 3 explicó, en fibra estas cuentas no se hacen multiplicando sino **sumando y restando decibeles**: la potencia que llega, en dBm, es la potencia que sale, en dBm, menos la suma de todas las pérdidas, en dB.

**Potencia que llega = potencia que sale − pérdidas del camino**

*Diagrama: **La escalera de la luz.** De izquierda a derecha, el camino de la casa más lejana de Las Acacias, y arriba, la potencia de la luz en cada punto, en dBm. La luz sale de la OLT con +3 dBm y baja un escalón en cada elemento: casi nada en el ODF y en los kilómetros de fibra, un escalón grande en el splitter 1:8 del armario y otro igual en el splitter 1:8 de la caja NAP. Llega a la roseta con −21,6 dBm. La franja verde es lo que una ONT clase B+ puede oír, entre −8 y −27 dBm; entre la luz que llega y el borde de abajo sobran 5,4 dB. Ojo: eso es con un láser que emite +3 dBm, un valor típico. El margen de diseño se calcula con el peor caso, como se verá más abajo, y da menos.* ([ver el diagrama](https://aaramirez.github.io/gpon/06-presupuesto-optico.html#06-diagrama-1))

## Clases ópticas: B+ y C+

El capítulo 2 presentó las **clases ópticas** (*optical classes*) de la norma **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits). Están en la **G.984.2**, la parte que fija la capa física, publicada por la **UIT-T** (*ITU Telecommunication Standardization Sector*, sector de normalización de la Unión Internacional de Telecomunicaciones). Ahora hay que usarlas.

Una clase óptica es un contrato entre los dos extremos de la red. Dice: «si la pérdida total del camino entre la OLT y la ONT está dentro de este rango, garantizo que se entienden en los dos sentidos». Para cumplirlo, la clase fija cuánta luz emite como mínimo y como máximo cada láser, y cuánta necesita y cuánta aguanta cada receptor. Las dos más usadas en GPON son la **B+**, agregada a la norma en 2006, y la **C+**, de 2008:

|  | Clase B+ | Clase C+ |
|---|---|---|
| **Pérdida del camino que admite** | **13 a 28 dB** | **17 a 32 dB** |
| La OLT emite (bajada, 1490 nm) | +1,5 a +5 dBm | +3 a +7 dBm |
| La ONT oye (bajada) | **−27 a −8 dBm** | −30 a −8 dBm |
| La ONT emite (subida, 1310 nm) | +0,5 a +5 dBm | +0,5 a +5 dBm |
| La OLT oye (subida) | −28 a −8 dBm | −32 a −12 dBm |

Tres lecturas de esa tabla.

**La ONT de la casa oye entre −27 y −8 dBm.** Ese es el rango de una ONT GPON clase B+, y es el número que más se repite en el trabajo de campo. Por debajo de −27 dBm la ONT empieza a equivocarse al leer la luz y el cliente ve cortes y lentitud; muy por debajo, pierde la señal. Por encima de −8 dBm la luz la encandila.

**La clase se resume en un solo número: la pérdida máxima.** La resta entre lo mínimo que emite un láser y lo mínimo que oye el receptor del otro lado da la pérdida que se puede tolerar. En B+, la OLT emite al menos +1,5 dBm y la ONT oye hasta −27 dBm: son 28,5 dB, de los que la norma reserva medio decibel para pequeños defectos del camino, y quedan los **28 dB** de la clase. Por eso el diseñador no necesita mirar la tabla entera: le basta con comparar su pérdida total con 28 (B+) o con 32 (C+).

**C+ cuesta más y alcanza más.** Sus láseres emiten más fuerte y sus receptores oyen más débil. Esos 4 dB extra permiten llevar la luz más lejos, dividirla más o tener más margen. A cambio, los módulos C+ son más caros. En la práctica, muchos operadores ponen el módulo C+ solo en la OLT y siguen usando ONT B+, que son las más baratas y comunes: la subida aprovecha todo el receptor C+ de la OLT, y la bajada queda limitada por la ONT, en unos 29 dB.

Hay clases todavía más altas, para redes muy divididas o muy largas, y las variantes de 10 gigabits tienen las suyas, como las **N1, N2, E1 y E2** de XGS-PON que nombró el capítulo 2. La lógica es la misma en todas: un rango de pérdida dentro del cual el enlace funciona.

*Diagrama: **Las ventanas de las clases B+ y C+.** Una regla de potencia de +8 a −34 dBm, de arriba hacia abajo. Para cada clase, dos pares de barras: en naranja, lo que emite la OLT y lo que oye la ONT en la bajada; en verde, lo que emite la ONT y lo que oye la OLT en la subida. La flecha entre el borde de abajo de lo que se emite y el borde de abajo de lo que se oye es la pérdida máxima que admite la clase: 28 dB en B+ y 32 dB en C+. La franja de lo que oye una ONT B+, de −27 a −8 dBm, está resaltada.* ([ver el diagrama](https://aaramirez.github.io/gpon/06-presupuesto-optico.html#06-diagrama-2))

### Práctica (en el navegador): Busca las clases en la norma

La UIT-T publica la G.984.2 gratis. Vas a encontrar en ella los números de la tabla de esta sección. Solo se lee un documento público.

1. Abre la página de la [G.984.2](https://www.itu.int/rec/T-REC-G.984.2) y mira la lista de versiones: la original de 2003, la enmienda 1 de 2006 (la que agregó la clase B+), la enmienda 2 de 2008 (la que agregó la C+) y la versión de 2019, que las junta.
2. Descarga el PDF de la versión en vigor (es gratis; elige el idioma que prefieras).
3. Busca las tablas de parámetros de la interfaz óptica (en inglés, *optical interface parameters*). Encuentra la potencia media emitida (*mean launched power*) mínima y máxima, la sensibilidad mínima (*minimum sensitivity*) y la sobrecarga mínima (*minimum overload*) de la clase B+, en la bajada y en la subida.

**Qué observar:** los números de la tabla de esta sección salen de ahí: +1,5 a +5 dBm de la OLT, −27 dBm de sensibilidad de la ONT, −8 dBm de sobrecarga. Verás también que la norma define las clases A, B y C originales, de 2003, que casi no se usan: la red real pidió más pérdida, y la norma se amplió con enmiendas. Si la página cambió de diseño, busca «G.984.2» en el buscador de la UIT.

## Sumar pérdidas: fibra, splitters, conectores y empalmes

El presupuesto se hace con la casa que peor la pasa: la **más lejana**, o mejor dicho, la que tiene más pérdida en su camino, que casi siempre es la misma. Si la luz le alcanza a ella, les alcanza a todas.

Cada elemento del camino tiene un valor de diseño. No es lo que pierde una pieza buena en un día bueno, sino un valor prudente que cubre la mayoría de las piezas reales:

| Elemento | Valor de diseño | De dónde sale |
|---|---|---|
| Fibra G.652, bajada (1490 nm) | **0,25 dB por km** | Capítulo 3 |
| Fibra G.652, subida (1310 nm) | **0,35 dB por km** | Capítulo 3. El color de la subida pierde más por kilómetro |
| Splitter 1:8 | **10,5 dB** | Capítulo 4 |
| Conector SC/APC | **0,4 dB** | Capítulo 5 |
| Empalme por fusión | **0,1 dB** | Capítulo 5 |

Y esta es la cuenta de la casa 12-15, con las piezas que recorrió el capítulo 5. Como cada sentido usa su color de luz, se hace dos veces: la bajada con la fibra a 1490 nm y la subida a 1310 nm.

| Elemento | Cuenta | Bajada (1490 nm) | Subida (1310 nm) |
|---|---|---|---|
| Fibra | 4,6 km × 0,25 o × 0,35 dB/km | 1,15 dB | 1,61 dB |
| Splitter del armario | 1:8 | 10,5 dB | 10,5 dB |
| Splitter de la caja NAP | 1:8 | 10,5 dB | 10,5 dB |
| Conectores | 4 × 0,4 dB (ODF, salida del armario, puerto de la caja NAP, roseta) | 1,6 dB | 1,6 dB |
| Empalmes | 8 × 0,1 dB | 0,8 dB | 0,8 dB |
| **Total** |  | **24,55 dB** | **25,0 dB** |

En la bajada, la luz sale de la OLT con +3 dBm y llega a la roseta con +3 − 24,55 = **−21,6 dBm**, la misma cifra que adelantó el capítulo 3. Para el diseño manda el sentido que más pierde: la subida, con 25,0 dB.

Mira la proporción. De 25,0 dB, los dos splitters se llevan 21,0: el 84 %. Los 4,6 km de fibra, apenas 1,6. Es la lección que se repite en todo el curso: **en una PON, lo que pesa es la división, no la distancia**. Una casa 2 km más lejos agrega 0,7 dB; un nivel más de división, más de 3.

Con ese total, la resta que importa:

- **Con clase B+**: 28 − 25,0 = **3,0 dB de margen**. La luz llega: aun con la OLT emitiendo su mínimo de +1,5 dBm, a la ONT le llegan unos −23 dBm, dentro del rango. Pero el margen es exactamente el mínimo que se recomienda (próxima sección): el primer imprevisto se lo come.
- **Con clase C+**: 32 − 25,0 = **7,0 dB de margen**. Holgado.

La diseñadora de Fibra Ejemplo tiene tres salidas: poner módulos C+ en los ocho puertos del barrio, cambiar el diseño para que la casa del fondo tenga menos pérdida (por ejemplo, con un splitter desbalanceado, como mostró el capítulo 4) o aceptar el margen al borde para las casas del fondo. Elige la primera: el módulo C+ cuesta algo más, pero se paga una sola vez por puerto, mientras que el margen escaso se paga con visitas durante veinte años. Es la misma decisión que se ve del lado del equipo en el curso [OLT](https://aaramirez.github.io/olt/temario.html), donde la tarjeta de Las Acacias lleva módulos C+.

Ahora haz tú la cuenta, con cualquier diseño.

> **Laboratorio interactivo: Calculadora de presupuesto óptico**
>
> Elige la clase óptica, los kilómetros de fibra, los splitters, los conectores y los empalmes. Mira la escalera de pérdidas, la luz que llega a la ONT (con la OLT emitiendo lo mínimo y lo máximo de su clase) y el semáforo: verde si queda al menos 3 dB de margen, amarillo si la luz llega pero justa, rojo si no llega o si llega demasiada. Prueba con un solo splitter de 1:64 a 20 km, y con una casa a 300 metros de la central con un solo 1:8.
>
> Valores de diseño: fibra 0,25 dB/km en la bajada (1490 nm) y 0,35 en la subida (1310 nm), conector 0,4 dB, empalme 0,1 dB, splitters PLC 1:2 3,4 · 1:4 7,3 · 1:8 10,5 · 1:16 13,5 · 1:32 16,7 · 1:64 20,4 dB. Potencias de la UIT-T G.984.2. La barra de la luz va de lo que llega con el láser más débil de la clase a lo que llega con el más fuerte.
>
> Se usa en la página: https://aaramirez.github.io/gpon/06-presupuesto-optico.html#06-lab-1

### Práctica (en la terminal): Tu propio presupuesto óptico en Python

Vas a guardar la cuenta de esta sección en un pequeño programa de Python y a jugar con sus números. Necesitas Python 3 (en Windows se instala gratis desde python.org o desde la Microsoft Store). Copia este programa en un archivo llamado `presupuesto.py`:

```
# presupuesto.py: el presupuesto óptico de la casa más lejana de Las Acacias
km = 4.6                   # kilómetros de fibra
splitters = [10.5, 10.5]   # 1:8 en el armario y 1:8 en la caja NAP
conectores = 4
empalmes = 8
clases = {"B+": 28, "C+": 32}

resto = sum(splitters) + conectores * 0.4 + empalmes * 0.1
bajada = km * 0.25 + resto       # 1490 nm
perdida = km * 0.35 + resto      # 1310 nm, la subida: la que manda
print(f"Pérdida de la bajada: {bajada:.2f} dB; de la subida: {perdida:.2f} dB")
for nombre, maximo in clases.items():
    margen = maximo - perdida
    if margen >= 3:
        estado = "bien"
    elif margen >= 0:
        estado = "justo: sin margen para reparaciones"
    else:
        estado = "fuera de rango"
    print(f"Clase {nombre}: margen de {margen:.1f} dB ({estado})")
print(f"Luz en la ONT si la OLT emite +3 dBm: {3 - bajada:.1f} dBm")
```

Ejecútalo desde la carpeta donde lo guardaste:

```
# Windows
python presupuesto.py

# macOS y Linux
python3 presupuesto.py
```

1. Mira la salida: tiene que coincidir con la tabla de esta sección (Python escribe los decimales con punto).
2. Cambia `splitters = [20.4]` (un solo 1:64) y `km = 20`, guarda y vuelve a ejecutarlo.
3. Prueba `splitters = [16.7]` (un 1:32) con `km = 20`, y después agrega `empalmes = 14` para simular tres reparaciones.

**Qué observar:** la primera vez, B+ queda con 3.0 dB, justo en el borde, y la luz en la ONT da −21.6 dBm. Con 1:64 a 20 km la subida pierde casi 30 dB y B+ queda fuera de rango: solo C+ lo salva, y justo. Con 1:32 a 20 km, B+ todavía funciona pero sin el margen recomendado, y las reparaciones lo acercan al borde. Fíjate en que cambiar `km` mueve el resultado de a poco, y cambiar un splitter lo mueve de a varios decibeles.

## El margen de seguridad: envejecimiento, reparaciones futuras y temperatura

Un diseño que llega justo el día de la inauguración es un diseño que va a fallar. La red de Las Acacias tiene que funcionar veinte o treinta años, y en ese tiempo la pérdida del camino solo puede subir. Por eso los diseñadores dejan un **margen de seguridad** (*safety margin*, o *system margin*), casi siempre **3 dB**, a veces más en zonas difíciles. Ese margen se gasta en cuatro cosas:

- **Reparaciones.** Cada vez que una retroexcavadora o un camión corta un cable, la cuadrilla lo repara empalmando: dos empalmes nuevos por cada corte, a veces con un tramo de cable agregado. Son 0,2 dB o más por reparación, y en una red aérea expuesta puede haber varias en la vida del troncal.
- **Envejecimiento** (*aging*). Los conectores se desgastan con cada enchufada, los empalmes mecánicos se degradan, y el propio láser de la OLT y de la ONT pierde un poco de fuerza con los años.
- **Suciedad y descuidos.** Un conector que se ensució al reconectarlo puede sumar 1 o 2 dB; una acometida mal sujeta puede quedar con una curva que roba luz. Son fallas que hay que corregir (capítulos 11 y 13), pero el margen da tiempo a que el cliente no las note.
- **Temperatura.** Los láseres, los receptores y, en menor medida, la fibra y los splitters cambian un poco con el calor y el frío. Un cable aéreo pasa del sol del mediodía al frío de la madrugada todos los días.

Con 3,0 dB de margen, la casa 12-15 en clase B+ empezaría el primer día justo en el borde de lo recomendado: la primera reparación ya la dejaría por debajo, y dos conectores sucios bastarían para dejarla al límite del rango. Ese cliente no se queja de «no tengo luz», que es fácil de diagnosticar, sino de «se me corta a la noche» o «a veces anda lento», que es lo más caro de resolver. Pruébalo.

> **Laboratorio interactivo: La casa más lejana**
>
> Empieza con la casa 12-15 de Las Acacias el día de la inauguración y agrega lo que le pasa a su camino con los años: reparaciones del troncal o de la distribución, una acometida reparada con un empalme mecánico, un conector sucio, una curva, el envejecimiento. Mira cómo baja la luz que llega y en qué momento el cliente queda fuera de rango, con clase B+ y con clase C+.
>
> Día de la inauguración: 25,0 dB de pérdida en la subida y 24,55 en la bajada (capítulo 6). Valores de ejemplo para cada evento; en la calle varían. La luz en la ONT se estima con un láser de OLT típico de la clase (+3 dBm en B+, +5 dBm en C+).
>
> Se usa en la página: https://aaramirez.github.io/gpon/06-presupuesto-optico.html#06-lab-2

> **Un caso real.** Un operador FTTH de la región diseñó sus primeros barrios para que la casa más lejana llegara a −26 dBm, dentro del rango de la ONT, sin margen explícito. Durante el primer año todo funcionó. Al segundo, el área de atención empezó a ver un patrón: clientes del fondo de algunos barrios con cortes intermitentes, sobre todo después de lluvias y en las madrugadas frías, en zonas donde el troncal había tenido reparaciones. Cada visita encontraba la luz entre −27 y −28 dBm: ningún elemento estaba roto, pero la suma de pequeñas pérdidas ya había pasado el borde. La solución fue cara: cambiar módulos de OLT por otros de clase superior en los puertos afectados y rediseñar algunas cajas. Desde entonces, su regla de diseño exige al menos 3 dB de margen para la casa más lejana, y el sistema de diseño no deja aprobar un proyecto que no los tenga.

## Demasiada luz también es un problema: cuándo hace falta un atenuador

La analogía de la manguera que revienta no es un adorno. Un receptor óptico tiene un techo: la **sobrecarga** (*overload*). En una ONT GPON es −8 dBm. Si recibe más luz que eso, el receptor se **satura** (*saturates*): ya no distingue bien los unos de los ceros, como un ojo deslumbrado que no distingue formas, y aparecen errores. Con mucha más luz, puede dañarse.

Por eso cada clase tiene una **pérdida mínima**: 13 dB en B+ y 17 dB en C+. Si el camino pierde menos, la luz llega demasiado fuerte. En la calle no es común, porque los splitters solos ya pierden más que eso. Pero pasa en tres situaciones:

- **Una casa o un edificio pegados a la central**, con poca división. Un edificio a 300 metros de la central de Fibra Ejemplo, alimentado con un solo splitter de 1:8, pierde unos 13 dB en total en la bajada. Con clase B+ está justo en el mínimo; con un módulo C+, que emite hasta +7 dBm, a la ONT le llegarían unos −6 dBm: demasiada luz.
- **En el laboratorio o en el taller**, cuando un técnico conecta una ONT directo a un puerto de OLT con un cordón para probarla: le entran +3 dBm o más, muy por encima de −8.
- **Con láseres nuevos y caminos cortos**, que suman los dos extremos favorables.

La solución es un **atenuador** (*attenuator*): una pieza pasiva, del tamaño de un conector, que se intercala en el camino y quita una cantidad fija de luz, por ejemplo 5 o 10 dB. Los hay con forma de adaptador, macho de un lado y hembra del otro, que se enchufan en la roseta o en el puerto. En el taller, todo banco de pruebas de ONT debe tener uno en el cordón. Y si en una casa la medición da más de −8 dBm, el técnico no se va contento porque «hay mucha luz»: pone el atenuador.

*Diagrama: **La ventana del receptor.** Una barra vertical de potencia, de +5 a −35 dBm. Arriba de −8 dBm, la zona roja de sobrecarga: la ONT se encandila. Entre −8 y −27 dBm, la zona verde: la ONT trabaja bien; dentro de ella, la franja de −24 a −27 dBm, marcada como «sin margen». Debajo de −27 dBm, la zona roja de poca luz: errores y cortes. Tres casos con una flecha: la casa más lejana de Las Acacias en −21,6 dBm, en la zona verde; el edificio pegado a la central con un módulo C+, en −6 dBm, en sobrecarga, y el mismo con un atenuador de 5 dB, en −11 dBm; y una ONT de taller conectada directo a la OLT, en +3 dBm.* ([ver el diagrama](https://aaramirez.github.io/gpon/06-presupuesto-optico.html#06-diagrama-3))

## Alcance: por qué 20 km es la cifra que se repite

En todas las hojas de datos de GPON aparece la misma cifra: **20 km** de alcance. No es una casualidad ni un límite de la fibra, que lleva la luz cientos de kilómetros en otras redes. Sale de tres razones que se juntan.

**La primera es el presupuesto.** Con la división típica de 1:32 o 1:64, los splitters ya se comen entre 17 y 21 dB de los 28 de una clase B+. Lo que queda, descontados conectores, empalmes y margen, alcanza para unos pocos kilómetros o unas decenas, según la división. Haz la cuenta con la fibra a 1310 nm, 4 conectores, 8 empalmes y 3 dB de margen:

| División | B+ (28 dB) | C+ (32 dB) |
|---|---|---|
| 1:16 | más de 20 km | más de 20 km |
| 1:32 | unos 16,9 km | más de 20 km |
| 1:64 | **unos 6,3 km** | unos 17,7 km |

Con 1:64 y B+, el alcance con margen es de apenas unos 6 km. Por eso Las Acacias, con una división total de 64 a 4,6 km, quedaba al borde en B+.

**La segunda es el protocolo.** En la subida, la OLT tiene que medir a qué distancia está cada ONT para que sus turnos encajen. Esa medición, el **ranging** del capítulo 9, está pensada para que entre la ONT más cercana y la más lejana de un mismo puerto haya como mucho **20 km de diferencia**. La norma permite distancias lógicas de hasta 60 km, pero la ventana de medición y los tiempos de espera se diseñaron alrededor de esos 20 km.

**La tercera es la costumbre.** Como las dos primeras coinciden, toda la industria diseña con 20 km como techo: los equipos, las calculadoras y los planes de red. Más allá hay soluciones especiales, como los **extensores de alcance** (*reach extenders*) de la norma G.984.6, que llevan la PON a 60 km con un equipo activo en el medio, pero dejan de ser una red pasiva.

*Diagrama: **¿Hasta dónde llega cada diseño?** Barras horizontales: el alcance máximo con 3 dB de margen, 4 conectores y 8 empalmes, para cuatro divisiones (1:8, 1:16, 1:32 y 1:64) y dos clases (B+ y C+). Las barras se cortan en 20 km, el techo que fija el protocolo, marcado con una línea punteada. En 1:64, B+ llega a unos 6,3 km y C+ a unos 17,7. La marca de 4,6 km es la casa más lejana de Las Acacias.* ([ver el diagrama](https://aaramirez.github.io/gpon/06-presupuesto-optico.html#06-diagrama-4))

## Calcular en el diseño y verificar en la instalación

El presupuesto óptico tiene dos momentos, y los dos importan.

**En el diseño** es una predicción. La diseñadora la hace casa por casa, o por lo menos para la más lejana de cada caja, con los valores de diseño y el recorrido del GIS (capítulo 5). Las herramientas de diseño de planta del mercado la hacen solas: se dibuja el recorrido y el sistema suma la fibra, los splitters y los conectores de cada camino, y avisa cuando un cliente queda sin margen. El resultado se guarda: **la luz esperada en cada caja NAP y en cada roseta**.

**En la instalación** es una medición. El instalador lleva un medidor de potencia (capítulo 11) y mide la luz real en la caja NAP y en la roseta, antes de conectar la ONT. La compara con la esperada. Si la diferencia es pequeña, de 1 o 2 dB, todo está bien. Si la luz llega mucho más baja de lo calculado, hay algo mal en el camino: un conector sucio, una curva, un empalme malo. Se corrige antes de irse, porque es diez veces más barato que volver.

Después de la instalación queda un tercer momento: **la vigilancia**. Cada ONT mide la luz que recibe y se la informa a la OLT, y la OLT mide la que recibe de cada ONT. Esos números permiten ver desde la central si una casa se va degradando con los meses, antes de que el cliente llame. Cómo la OLT recoge esos valores es del curso [OLT](https://aaramirez.github.io/olt/temario.html); las alarmas que se arman con ellos, del curso [NMS](https://aaramirez.github.io/nms/temario.html).

*Diagrama: **Del cálculo a la medición: el presupuesto en tres momentos.** Cuatro participantes: la diseñadora, el GIS, el técnico con su medidor y la OLT. En el diseño (① y ②), la diseñadora calcula la pérdida de cada camino y guarda en el GIS la luz esperada: −21,6 dBm en la roseta de la casa 12-15. En la instalación (③ a ⑥), el GIS pasa ese valor a la orden de trabajo; el técnico mide −21,2 dBm en la caja NAP y −22,0 en la roseta, compara con lo esperado y, como la diferencia es de 0,4 dB, registra la medición. En la vigilancia (⑦ y ⑧), la ONT ya conectada informa a la OLT la luz que recibe, y la OLT guarda ese valor como punto de partida para comparar mes a mes. A la derecha, qué se descubre en cada fase.* ([ver el diagrama](https://aaramirez.github.io/gpon/06-presupuesto-optico.html#06-diagrama-5))

> **En la práctica.** Para ventas y atención, el presupuesto óptico explica dos frases que se oyen en la operación. «No hay factibilidad técnica» a veces no quiere decir que no haya caja cerca, sino que la casa queda tan lejos o tan dividida que la luz no llegaría con margen: venderla sería vender un cliente con cortes. Y «el cliente está en −26» es una alerta temprana: está dentro del rango, pero al borde, y cualquier reparación lo sacará. Conviene revisarlo antes de que llame.

La idea con la que cierra este capítulo es la que firma cada diseño de planta: **la potencia de salida menos las pérdidas del camino tiene que quedar dentro del rango del receptor, con margen para el futuro**. Con eso, la parte 2 del curso termina: la luz llega. La parte 3 abre la fibra y mira qué viaja en esa luz, empezando por la bajada.

### Pruébate

- **¿Cuál es la fórmula del presupuesto óptico?**
  Respuesta: Potencia que llega (dBm) = potencia que sale (dBm) − suma de las pérdidas del camino (dB). El resultado tiene que quedar dentro del rango del receptor, con margen.
- **¿Entre qué valores tiene que llegar la luz a una ONT GPON clase B+?**
  Respuesta: Entre −27 dBm (sensibilidad) y −8 dBm (sobrecarga).
- **¿Cuánta pérdida admiten las clases B+ y C+?**
  Respuesta: B+, de 13 a 28 dB; C+, de 17 a 32 dB.
- **En la casa más lejana de Las Acacias, ¿qué pesa más: los 4,6 km de fibra o los splitters?**
  Respuesta: Los splitters: suman 21,0 dB de los 25,0 de la subida (el 84 %), contra 1,6 dB de la fibra.
- **Un diseño da 26,5 dB de pérdida con clase B+. ¿Funciona? ¿Lo aprobarías?**
  Respuesta: Funciona, porque 26,5 es menos que 28, pero deja 1,5 dB de margen, menos que los 3 dB recomendados: no se aprobaría sin cambiar algo (clase C+, menos división o un recorrido más corto).
- **¿Por qué se necesita un atenuador en una ONT de taller conectada directo a la OLT?**
  Respuesta: Porque le llegarían +3 dBm o más, muy por encima de la sobrecarga de −8 dBm: el receptor se satura y puede dañarse. El atenuador quita una cantidad fija de luz.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la tasa de error de bits (BER) y qué valor usa la norma GPON para definir la sensibilidad de un receptor?
   Pista: busca «BER 10^-10 sensibilidad receptor óptico».
2. ¿Qué es la corrección de errores hacia adelante (FEC) y cuántos decibeles de presupuesto agrega en una PON?
   Pista: busca «FEC coding gain GPON Reed-Solomon».
3. ¿Por qué un fotodiodo APD es más sensible que un PIN, y cuál se usa en las clases más altas?
   Pista: busca «APD vs PIN photodiode sensibilidad».
4. ¿Cómo cambia la atenuación de la fibra con la temperatura y qué dice la norma sobre las pruebas de ciclo térmico de un cable?
   Pista: busca «temperature cycling optical cable attenuation IEC 60794».
5. ¿Qué es la dispersión cromática y por qué empieza a importar en las PON de 25 y 50 Gbps?
   Pista: busca «chromatic dispersion 50G-PON 1342 nm».

### Para saber más

- [UIT-T G.984.2: la capa física de GPON, con las clases ópticas](https://www.itu.int/rec/T-REC-G.984.2) · norma
- [Presupuesto de pérdidas de un enlace de fibra, Fiber Optic Association (inglés)](https://www.thefoa.org/tech/lossbudg.htm) · referencia
- [La fibra y la red de distribución óptica, capítulo 17 de Cómo funciona un telco](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html) · lectura
- [FTTH y PON, Fiber Optic Association (inglés)](https://www.thefoa.org/tech/ref/appln/FTTH-PON.html) · referencia
