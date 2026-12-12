---
titulo: "El OTDR: el radar de la fibra"
curso: "GPON: la red óptica pasiva"
posicion: "Capítulo 12 de 13"
url: https://aaramirez.github.io/gpon/12-otdr.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El OTDR: el radar de la fibra

*Un medidor dice cuánta luz llega; no dice dónde se perdió. Para eso hay un equipo que manda pulsos de luz por la fibra y escucha el eco: dibuja kilómetros de vidrio enterrado en una pantalla y dice a cuántos metros está el problema.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/12-otdr.html.

Un jueves a las 14:20, las 205 ONT de Las Acacias (el primer año contrató el 40 % de las 512 casas) pierden la luz en el mismo segundo: los ocho puertos del barrio a la vez. La tarjeta de la OLT no reporta ninguna falla, y el NOC de Fibra Ejemplo lo lee rápido: si cayeron juntos los ocho puertos y nada más, el problema está en lo único que comparten, el cable troncal que lleva sus ocho fibras de la central al armario (el capítulo 13 explica esa lectura). En la avenida que recorre ese cable hay obras: una máquina abre una zanja para cambiar un caño de agua.

La troncal mide 3 km, gran parte bajo tierra. Abrir la vereda a ciegas no es una opción. Jorge, el técnico de planta de guardia, va a la central, desconecta del ODF la fibra del puerto 5, una de las ocho, y le conecta un equipo del tamaño de una tablet gruesa. Dos minutos después tiene la respuesta en la pantalla: la fibra se termina a 2.740 metros. Con el mapa de la planta, ese número se convierte en un punto de la avenida, a pocos metros de la zanja.

Ese equipo es el **OTDR**.

## La analogía del eco en una cueva: gritar y medir cuánto tarda en volver

> **Imagínalo así.** Estás en la entrada de una cueva oscura y no sabes cuán profunda es. Gritas «¡hola!» y cuentas: el eco vuelve en un segundo. Como el sonido viaja a unos 340 metros por segundo y tu grito fue y volvió, la pared del fondo está a unos 170 metros. Si gritas en un túnel con varias curvas, oyes varios ecos: uno por cada recodo, más débil cuanto más lejos. Con un buen oído y un reloj, podrías dibujar el túnel sin entrar.

El **OTDR** (*Optical Time-Domain Reflectometer*, reflectómetro óptico en el dominio del tiempo) hace lo mismo con luz. Se conecta a una punta de la fibra y manda un **pulso** (*pulse*), un destello muy corto de un láser, de unos pocos nanosegundos a algunos microsegundos. Después se queda escuchando lo que vuelve por la misma fibra.

Vuelven dos tipos de luz, y conviene distinguirlas desde el principio:

- **El susurro de todo el vidrio.** El vidrio no es perfecto: tiene variaciones microscópicas que desvían una pequeñísima parte de la luz en todas direcciones. Una parte de esa luz desviada vuelve hacia el OTDR. Se llama **retrodispersión** (*backscatter*), y su versión principal, **dispersión de Rayleigh** (*Rayleigh scattering*). Es muy débil, pero llega de **cada metro** de fibra, así que el OTDR recibe un susurro continuo que se va apagando a medida que el pulso avanza y pierde fuerza.
- **Los gritos de las superficies.** Cuando la luz encuentra un cambio brusco entre vidrio y aire, como un conector o el extremo cortado de una fibra, rebota una parte mucho mayor. Se llama **reflexión de Fresnel** (*Fresnel reflection*), y en la pantalla aparece como un pico.

### Del tiempo a la distancia

El OTDR cuenta el tiempo entre el disparo y cada luz que vuelve. Para convertirlo en metros necesita un dato: a qué velocidad viaja la luz en ese vidrio. En el vacío viaja a unos 300.000 km por segundo; en la fibra, más lento, porque el vidrio la frena. Cuánto la frena lo dice el **índice de grupo** (*group index*), un número cercano a 1,47 que trae la hoja de datos de cada fibra y que el técnico carga en el OTDR. Con 1,468, la luz recorre unos 204 metros por microsegundo.

La cuenta es la de la cueva: **distancia = velocidad × tiempo ÷ 2**, porque la luz fue y volvió. Un eco que tarda 10 microsegundos viene de unos 1.020 metros. Es el mismo número que aparece en el ranging del capítulo 9, unos 5 microsegundos por kilómetro de ida, usado al revés.

Si el índice cargado está mal, todas las distancias salen corridas en la misma proporción. Un error de 1 % parece poco, pero a 3 km son 30 metros: la diferencia entre cavar en la esquina correcta o en la de enfrente.

*Diagrama: **Un disparo del OTDR, eco por eco.** Cuatro participantes: el OTDR en la central, un conector a 500 m, un empalme a 1.230 m y el extremo de la fibra. El tiempo corre hacia abajo, en microsegundos. ① El OTDR dispara un pulso. ② A los 4,9 µs vuelve un eco fuerte del conector: un pico. ③ El pulso sigue, y de cada metro de vidrio vuelve un susurro débil (flechas finas). ④ A los 12 µs vuelve el susurro de más allá del empalme, un poco más débil: un escalón. ⑤ A los 34 µs vuelve el último grito, del extremo. ⑥ Después no vuelve nada más: ruido. A la derecha, la regla de conversión: cada 10 µs de ida y vuelta son unos 1.020 m de fibra.* ([ver el diagrama](https://aaramirez.github.io/gpon/12-otdr.html#12-diagrama-1))

### El precio de ver lejos: pulso, alcance y zona muerta

El técnico elige el ancho del pulso, y esa elección es un equilibrio:

- **Un pulso largo**, de 1 microsegundo o más, lleva mucha energía: el susurro que vuelve es más fuerte y el OTDR «ve» más lejos. Pero un pulso de 1 µs ocupa unos 200 metros de fibra, y dos eventos más cercanos que eso se mezclan en uno.
- **Un pulso corto**, de 10 nanosegundos, ocupa unos 2 metros: separa eventos muy juntos, pero su eco es débil y se pierde en el ruido a menor distancia.

El rango de pérdida que el equipo puede recorrer antes de que el susurro se hunda en el ruido se llama **rango dinámico** (*dynamic range*), y es el número grande de cada hoja de datos de OTDR. Para una PON importa mucho, porque cada splitter 1:8 se come de golpe buena parte de ese rango.

Hay un último efecto: después de cada grito fuerte, el receptor del OTDR queda unos instantes «aturdido», como tus oídos después de un portazo, y no puede ver lo que viene justo detrás. Ese tramo ciego se llama **zona muerta** (*dead zone*). La del primer conector, el del propio OTDR, es la más molesta: el equipo no puede ver los primeros metros de la fibra. Por eso los técnicos conectan siempre una **bobina de lanzamiento** (*launch cable*), un rollo de 300 a 1.000 metros de fibra de prueba entre el OTDR y la fibra a medir. La zona muerta cae dentro de la bobina, y el primer conector de verdad, el del ODF, se ve entero.

## Leer una traza: la pendiente de la fibra, los escalones de los empalmes y los picos de los conectores

El resultado de una medición es la **traza** (*trace*): una línea con la distancia en el eje horizontal y la potencia del eco en el vertical, en decibeles. Una traza sana de una fibra con un conector y dos empalmes tiene cuatro rasgos, y cada uno se lee igual en cualquier OTDR del mundo:

| Lo que se ve | Qué es | Valor típico |
|---|---|---|
| **Pendiente** recta que baja | La fibra: pierde un poco de luz por cada kilómetro | 0,33 a 0,35 dB/km a 1310 nm; 0,19 a 0,22 a 1550 nm |
| **Escalón hacia abajo**, sin pico | Un **evento no reflectivo** (*non-reflective event*): un empalme por fusión o una curva | 0,02 a 0,1 dB un empalme bueno |
| **Pico** seguido de un escalón | Un **evento reflectivo** (*reflective event*): un conector o un empalme mecánico | 0,2 a 0,5 dB de pérdida un conector bueno |
| **Pico final** y caída al **ruido** | El extremo de la fibra | — |

Cada evento tiene además una medida que el OTDR calcula sola: la **reflectancia** (*reflectance*), cuánta luz devuelve el pico, en decibeles negativos. Un conector APC limpio refleja muy poco, menos de −55 dB; uno sucio o un UPC, bastante más.

El OTDR moderno no deja la lectura al ojo: detecta los eventos y arma una **tabla de eventos** (*event table*) con la distancia, el tipo, la pérdida y la reflectancia de cada uno. El técnico revisa la tabla y la contrasta con la traza.

*Diagrama: **Una traza, rasgo por rasgo.** La traza de referencia de la troncal del puerto 5 de Las Acacias, la que se guardó al construir, medida desde la central a 1310 nm con una bobina de lanzamiento de 500 m. De izquierda a derecha: el pico del conector del OTDR y su zona muerta; la pendiente de la bobina; el pico y el escalón del conector del ODF a los 500 m; la pendiente de la troncal; dos escalones sin pico en los empalmes de 1.230 y 2.150 m; un escalón más grande a 2.580 m que a 1550 nm crece (una curva); y el pico final a 3.500 m, la entrada del armario. Abajo, la tabla de eventos que arma el OTDR con la misma información.* ([ver el diagrama](https://aaramirez.github.io/gpon/12-otdr.html#12-diagrama-2))

### Dos trucos de los técnicos

**Medir en dos colores.** Un empalme pierde casi lo mismo a 1310 que a 1550 nm. Una **macrocurva** (*macrobend*), una fibra doblada más de la cuenta en una caja o en un poste, pierde **mucho más a 1550** que a 1310, porque las luces de mayor longitud de onda se escapan con más facilidad de una curva (capítulo 3). Por eso los OTDR de planta miden en dos o tres colores: un escalón que crece al pasar de 1310 a 1550 nm es una curva, no un empalme. Esa curva se arregla abriendo la caja y acomodando la fibra, sin empalmar.

**Medir desde las dos puntas.** A veces un empalme aparece como un escalón **hacia arriba**, como si «ganara» luz: una **ganancia aparente** (*gainer*), que pasa al empalmar dos fibras que devuelven susurros distintos. La pérdida real se obtiene midiendo desde los dos extremos y promediando.

Ahora lee una traza tú.

> **Laboratorio interactivo: Lee la traza**
>
> La troncal del puerto 5 de Las Acacias, medida desde la central después de la caída del jueves. Toca cada evento marcado con una letra y di qué es: conector, empalme, curva, corte o final. Cambia entre 1310 y 1550 nm para desenmascarar la curva. Cuando encuentres el corte, mira dónde cae en el mapa de la avenida, con y sin las correcciones de la sección «De metros en la traza a un punto en el mapa».
>
> Distancias medidas desde el conector del ODF (la traza muestra también la bobina de lanzamiento de 500 m). Pérdidas y reflectancias de ejemplo, en el orden de las fibras G.652 y los conectores APC.
>
> Se usa en la página: https://aaramirez.github.io/gpon/12-otdr.html#12-lab-1

### Práctica (en el navegador): Lee trazas reales en la guía de la FOA

La Fiber Optic Association (FOA) publica gratis su guía sobre OTDR, con trazas reales y dibujadas. Abre la página [OTDRs de la guía de referencia de la FOA](https://www.thefoa.org/tech/ref/testing/OTDR/OTDR.html) (en inglés; el traductor del navegador sirve).

1. Busca la traza que la guía usa para explicar las partes: identifica el pico del conector del equipo, la pendiente de la fibra, un empalme, un conector y el final.
2. Busca qué dice de la bobina de lanzamiento (*launch cable*) y de la bobina de recepción (*receive cable*), y por qué recomienda las dos.
3. Busca la sección de los **fantasmas** (*ghosts*): ¿qué son y cómo se reconocen?
4. Compara la pendiente que muestra la guía con los valores de la tabla de esta sección.

**Qué observar:** las trazas reales tienen los mismos cuatro rasgos que el laboratorio, pero con ruido: la línea tiembla, sobre todo al final, y los eventos pequeños se confunden con ese temblor. Por eso el OTDR promedia miles de disparos. Los fantasmas son reflejos dobles de un conector muy reflectivo, que aparecen como picos falsos a una distancia múltiplo de un evento real: un error de lectura típico de principiante.

## El final de la fibra y el corte: cómo se ven

Toda fibra termina en algún lado. La pregunta del técnico es si termina **donde debe**.

Un **extremo sano**, con un conector en la punta, se ve como un **pico** seguido de una **caída al ruido** (*noise floor*), la franja temblorosa donde ya no vuelve nada útil y solo queda el ruido electrónico del receptor. Si el conector está suelto al aire, el pico es alto, porque el salto entre vidrio y aire refleja bastante luz.

Un **corte** también es un final, y se ve casi igual: la traza se interrumpe y cae al ruido. A veces el corte deja un pico, si la fibra se partió en una superficie plana, y a veces no, si se rompió en astillas o quedó aplastada. Por eso la diferencia entre «final» y «corte» no está en la forma: está en **la distancia**. La troncal del puerto 5 debería terminar a 3.500 m, en el armario. Si la traza cae al ruido a 3.240 m, a 2.740 m del ODF, algo pasó en ese punto.

Por eso vale tanto la **traza de referencia** que se guarda al construir (capítulo 11): el técnico superpone la de hoy sobre ella y mira **dónde se separan**. Lo que coincide era así desde el principio; lo que cambió es la falla.

Tres formas más de terminar antes de tiempo, que el capítulo 13 retoma:

- **Una curva muy cerrada**, por ejemplo un cable aplastado por una puerta de gabinete: un escalón enorme, a veces tan grande que la traza cae al ruido como si fuera un corte. Con el localizador de luz roja del capítulo 11 se ve brillar.
- **Agua en una caja de empalme**: escalones en los empalmes de esa caja que crecen de una medición a otra.
- **Un empalme que se rompió dentro de la bandeja**: un final reflectivo justo a la distancia de una caja de empalme conocida.

## Medir a través de un splitter: lo que el OTDR ve y lo que no

Hasta aquí la fibra era una línea. En una PON, después del armario, es un árbol, y el OTDR fue pensado para líneas. Ahí aparecen sus límites.

**Desde la central hacia las casas**, el pulso llega al splitter 1:8 del armario y se reparte en las ocho ramas, una por cada mitad de manzana. De cada rama vuelve su susurro, y los ocho se suman en el splitter antes de volver al OTDR. El resultado:

- El splitter se ve como un **escalón grande**, pero **no del tamaño de su pérdida real**: en un splitter ideal, el escalón aparece de cerca de la mitad, porque el OTDR recibe la suma de los ecos de todas las ramas.
- Detrás del splitter, **las ramas se mezclan**. Un empalme o un corte en una de las ocho ramas apenas mueve una línea que es la suma de las ocho. El OTDR no puede decir en qué rama está el evento.
- Cada splitter come rango dinámico. Después de los dos 1:8 de Las Acacias, unos 21 dB de pérdida en cada sentido, al OTDR le queda poco susurro para mirar las acometidas.

**Desde la casa hacia la central** pasa lo contrario. El pulso sale de una sola acometida, entra al splitter 1:8 de la caja por una de sus 8 salidas y sigue por una sola fibra hacia el armario. No hay mezcla: el OTDR ve la acometida, el splitter de la caja como un escalón de su pérdida real, la distribución y, si le alcanza el rango, el armario. Por eso, cuando la falla está en una caja o en una acometida, el técnico mide **desde la casa o desde la caja**, no desde la central.

*Diagrama: **El mismo splitter, medido desde los dos lados.** Arriba, el OTDR en la central mira hacia las casas: el splitter aparece como un escalón de cerca de la mitad de su pérdida y, detrás, las ocho ramas del splitter 1:8 del armario se suman en una sola línea; un corte en la rama 3 (en naranja) casi no se nota. Abajo, el OTDR en la caja de la manzana 14 mira hacia la central: hay un solo camino, el splitter 1:8 de la caja se ve con su pérdida real, unos 10,5 dB, y cualquier evento de esa rama aparece claro. A la derecha, la regla práctica: si la falla está detrás de un splitter, se mide desde el lado de la casa.* ([ver el diagrama](https://aaramirez.github.io/gpon/12-otdr.html#12-diagrama-3))

### Reflectores: marcar el final de cada rama

Hay una forma de ver las ramas desde la central. Se instala en cada acometida, junto a la roseta, un **reflector** (*reflector*), un pequeño filtro que deja pasar la luz del servicio y **refleja de vuelta casi toda la luz del color que usa el OTDR**. En la traza, cada casa aparece como un pico al final de su rama. Si las acometidas tienen largos distintos, cada pico cae a una distancia distinta, y el OTDR puede vigilar cada casa por separado: si un pico baja o desaparece, esa rama tiene un problema. La UIT-T describe este tipo de medición, dentro del mantenimiento de las redes de acceso, en la Recomendación **L.310**.

## De metros en la traza a un punto en el mapa

El OTDR dice «2.740 metros». El técnico necesita una dirección: «frente al número 1.850 de la avenida». La traducción tiene tres trampas, y las tres hacen que el punto real esté **antes** de lo que parece:

1. **La fibra es más larga que el cable.** Dentro del cable, las fibras van en tubos que dan vueltas en hélice, para que el cable se pueda doblar sin estirarlas. Por eso un kilómetro de cable lleva algo más que un kilómetro de fibra: la diferencia, el **factor de hélice** (*helix factor*), suele estar entre 0,5 y 2 %, y lo trae la hoja de datos del cable.
2. **El cable es más largo que la calle.** En cada caja de empalme, en la salida de la central y en algunos postes se dejan **reservas** (*slack loops*): rollos de 20 a 50 metros de cable de sobra, para poder bajar la caja a un vehículo o rehacer un empalme sin tender cable nuevo. El OTDR los cuenta como distancia; la calle, no.
3. **La calle no es la línea recta del mapa.** El cable sube y baja por los postes, cruza la calzada y baja a las cámaras subterráneas. El mapa de la planta debe medir el recorrido real, no la distancia en línea recta.

La cuenta de Jorge para la troncal del puerto 5, con datos de ejemplo:

| Paso | Cuenta | Resultado |
|---|---|---|
| Distancia en la traza | Fin de la traza menos la bobina de 500 m | 2.740 m de fibra |
| Factor de hélice | Fibra 1,5 % más larga que el cable: 2.740 ÷ 1,015 | 2.700 m de cable |
| Reservas antes del corte | 30 m en la salida de la central, 30 en la cámara de 1.230 m, 30 en la de 2.150 m | − 90 m |
| **Recorrido por la calle** |  | **2.610 m** |

Sin las correcciones, Jorge habría ido a buscar el corte 130 metros más allá: tres o cuatro postes de distancia, o una cuadra de vereda abierta de más.

Los técnicos tienen dos ayudas más. Los cables llevan **marcas de metraje** (*length markings*) impresas en la cubierta cada metro: abriendo una cámara cercana y leyendo la marca, se sabe con precisión cuánto cable falta hasta el corte. Y los eventos conocidos de la traza, como un empalme en una cámara cuya posición está en el mapa, sirven de **mojones** (*landmarks*): se mide desde el último evento conocido antes del corte, no desde la central, y el error se achica.

*Diagrama: **De la traza al mapa.** Tres reglas una debajo de la otra, alineadas a la izquierda en la central. Arriba, la fibra según el OTDR: el corte a 2.740 m. En el medio, el cable: más corto por el factor de hélice, con tres rollos de reserva marcados como lazos. Abajo, la calle en el mapa: la avenida con sus cámaras y postes, donde el corte cae a 2.610 m, frente a la zanja de la obra. Las líneas punteadas unen cada empalme de la traza con su cámara. Una flecha naranja muestra el error de no corregir: 130 m.* ([ver el diagrama](https://aaramirez.github.io/gpon/12-otdr.html#12-diagrama-4))

### Práctica (en el navegador): Convierte metros de cable en un punto de la calle

Vas a hacer la cuenta de Jorge en una calle que conozcas, con la herramienta de medir distancias de [Google Maps](https://www.google.com/maps), que funciona sin iniciar sesión.

1. Elige una avenida larga y un punto de partida, por ejemplo una esquina conocida: será la «central».
2. Haz clic derecho sobre ese punto y elige «Medir distancia». Ve haciendo clic a lo largo de la avenida, siguiendo la vereda, hasta sumar unos 2.610 metros: ese es el corte con las correcciones.
3. Sigue midiendo hasta 2.740 metros: ese es el punto al que habrías ido sin corregir. Mira cuántas cuadras, postes o negocios hay entre los dos puntos.
4. Si tienes Street View en esa zona, arrastra el muñeco amarillo hasta cada punto y mira qué hay: cámaras en la vereda, postes con cajas, árboles.

**Qué observar:** 130 metros en una avenida suelen ser una cuadra entera. Con la diferencia a la vista se entiende por qué los mapas de planta registran cada reserva y cada cámara, y por qué un buen técnico mide desde el último mojón conocido. Si Street View no tiene imágenes de tu ciudad, el resto de la práctica funciona igual con el mapa.

Con la cuenta corregida, Jorge llegó al punto en veinte minutos. La zanja de la obra estaba dos metros más allá: la máquina había enganchado el ducto y arrancado el cable. La cuadrilla tendió un tramo nuevo entre las dos cámaras más cercanas, empalmó las fibras una por una y, a las 18:05, las 205 ONT volvieron solas. Antes de irse, Jorge midió de nuevo cada fibra con el OTDR y guardó las trazas: ahora cada una tiene dos empalmes más, en lugares que el mapa ya registra, y son la nueva referencia de esas fibras.

## Monitoreo permanente de la fibra desde la central

El jueves, entre la caída y la traza pasó una hora. Para las troncales que alimentan a cientos de casas, muchos operadores no esperan: dejan **un OTDR instalado en la central** que mide solo, todo el tiempo.

A ese sistema se le llama **monitoreo remoto de fibra** (*remote fiber monitoring*) o **RFTS** (*Remote Fiber Test System*, sistema remoto de prueba de fibra). Sus piezas:

- **Un OTDR de bastidor**, sin pantalla, gobernado por un servidor.
- **Un conmutador óptico** (*optical switch*), que conecta ese único OTDR a muchas fibras, una por vez, en un ciclo que recorre todas las troncales en minutos.
- **Un acoplador** (*WDM coupler*, acoplador por división de longitud de onda) en cada fibra vigilada, que mete la luz del OTDR en la misma fibra que lleva el servicio. Para no molestar a la PON, el OTDR usa un color fuera de los del servicio: la **banda de mantenimiento**, entre 1625 y 1675 nm, casi siempre en 1650. Las ONT llevan un filtro que bloquea ese color, así que el cliente no nota nada. La UIT-T trata estas pruebas con el servicio en marcha en la Recomendación **L.313**.
- **Las trazas de referencia** de cada fibra, guardadas al construir, y **reflectores** al final de las ramas si se quiere vigilar cada casa.
- **La conexión con el mapa de la planta**: el sistema no dice «2.740 m», dice «frente a la cámara 14 de la avenida» y lo dibuja.

El sistema compara cada traza nueva con la de referencia. Si aparece un evento nuevo, crece uno viejo o la fibra se acorta, levanta una alarma con la distancia y el punto en el mapa. Lo valioso es que **no espera a que caiga el servicio**: un empalme que se moja y pierde 0,5 dB más cada semana se ve en la traza antes de que las ONT lo sientan.

*Diagrama: **Un ciclo del monitoreo permanente.** Cinco participantes: el servidor de monitoreo, el OTDR con su conmutador óptico, la fibra troncal vigilada, el mapa de la planta y el NOC. El tiempo corre hacia abajo. ① El servidor pide medir la fibra 5; ② el conmutador la conecta y el OTDR dispara en 1650 nm, que pasa por el acoplador sin tocar el servicio; ③ vuelve la traza. ④ El servidor la compara con la de referencia: aparece un final nuevo a 2.740 m. ⑤ Le pide al mapa la ubicación; ⑥ el mapa contesta con la cámara y la calle. ⑦ El servidor manda una alarma al NOC con la distancia y el punto. Si la traza coincide con la referencia, el ciclo sigue con la fibra siguiente.* ([ver el diagrama](https://aaramirez.github.io/gpon/12-otdr.html#12-diagrama-5))

Fabricantes como EXFO, VIAVI, Yokogawa o Anritsu ofrecen sistemas así, como ejemplos públicos del mercado. Por su costo, los operadores suelen ponerlos solo en las troncales, donde una falla afecta a cientos de casas. Las alarmas que el sistema genera llegan al NOC por los mismos caminos que las de la OLT; cómo se juntan y se convierten en un incidente es del curso [NMS](https://aaramirez.github.io/nms/temario.html).

Pruébalo en una fibra simulada: rompe cosas y mira cómo las ve el OTDR.

> **Laboratorio interactivo: Provoca la falla**
>
> Una fibra de 5 km sana, con su traza de referencia en gris. Agrega una curva, un empalme malo, un conector sucio o un corte en el punto que elijas, y mira cómo cambia la traza. Cambia el color de la medición y el ancho del pulso: con un pulso largo verás más lejos, pero dos fallas cercanas se fundirán en una.
>
> Modelo simplificado: la fibra pierde 0,35 dB/km a 1310 nm y 0,20 a 1550; una curva pierde 0,3 dB a 1310 y 1,5 a 1550; un empalme malo, 1,2 dB; un conector sucio, 1,5 dB y un pico alto. El pulso fija cuánto se separan dos eventos (unos 1, 10 o 100 m) y dónde empieza el ruido.
>
> Se usa en la página: https://aaramirez.github.io/gpon/12-otdr.html#12-lab-2

> **Un caso real.** Un operador FTTH de la región tenía un tramo de troncal que se cortaba dos o tres veces por año en el mismo sector, una avenida con obras frecuentes. Cada corte costaba unas cuatro horas: el aviso, el traslado del técnico con el OTDR, la medición y la búsqueda. Instaló un sistema de monitoreo permanente sobre las troncales de esa central, con las trazas de referencia de obra y el GIS de planta conectado. En el siguiente corte, la alarma llegó al NOC con la ubicación ya dibujada en el mapa a los pocos minutos, y la cuadrilla salió directamente al punto. Un beneficio inesperado vino de las alarmas de degradación: el sistema encontró dos cajas de empalme con agua, cuyos escalones crecían semana a semana, meses antes de que algún cliente lo notara.

La idea con la que cierra este capítulo cabe en una línea: **el OTDR convierte una fibra invisible en un dibujo con distancias, y ese dibujo dice dónde cavar.** Bien leído, con la traza de referencia al lado y el mapa corregido, ahorra horas de búsqueda y metros de vereda abierta.

### Pruébate

- **¿Qué dos tipos de luz vuelven al OTDR?**
  Respuesta: La retrodispersión, un susurro débil que devuelve cada metro de vidrio y forma la pendiente de la traza, y las reflexiones, ecos fuertes en conectores, cortes y extremos, que forman los picos.
- **¿Cómo convierte el OTDR un tiempo en distancia?**
  Respuesta: Multiplica el tiempo por la velocidad de la luz en ese vidrio, que sale del índice de grupo cargado, y divide entre dos porque la luz fue y volvió. Unos 10 µs de ida y vuelta son unos 1.020 m.
- **En una traza hay un escalón sin pico que a 1310 nm mide 0,15 dB y a 1550 nm mide 0,9 dB. ¿Qué es?**
  Respuesta: Una macrocurva: las curvas pierden mucho más a 1550 que a 1310 nm; un empalme perdería casi lo mismo en los dos colores.
- **¿Para qué sirve la bobina de lanzamiento?**
  Respuesta: Para que la zona muerta del primer conector caiga dentro de la bobina y el OTDR pueda ver entero el primer conector real de la fibra.
- **¿Por qué no conviene medir desde la central una falla que está en una rama, detrás de un splitter?**
  Respuesta: Porque desde ese lado los ecos de todas las ramas se suman y la falla de una sola casi no se nota; desde la casa o la caja hay un solo camino y la falla se ve clara.
- **El OTDR marca un corte a 2.740 m de fibra. ¿Por qué el punto en la calle suele estar más cerca?**
  Respuesta: Porque la fibra es más larga que el cable (factor de hélice) y el cable es más largo que la calle (reservas en cajas y postes); hay que restar las dos cosas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la dispersión de Rayleigh y por qué es más fuerte con luz de longitud de onda más corta?
   Pista: busca «dispersión de Rayleigh dependencia con la longitud de onda».
2. ¿Qué es un archivo SOR y para qué sirve la norma Bellcore/Telcordia SR-4731?
   Pista: busca «OTDR SOR file format SR-4731».
3. ¿Cómo funciona un OTDR de conteo de fotones o un OTDR de alta resolución, y para qué se usan?
   Pista: busca «photon counting OTDR» y «high resolution OTDR PON».
4. ¿Qué es la reflectometría óptica en el dominio de la frecuencia (OFDR) y en qué se diferencia del OTDR?
   Pista: busca «OFDR vs OTDR».
5. ¿Cómo se usan las fibras como sensores de vibración para detectar una excavadora antes de que corte el cable?
   Pista: busca «distributed acoustic sensing fiber DAS».

### Para saber más

- [La fibra y la red de distribución óptica, capítulo 17 de Cómo funciona un telco](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html) · lectura
- [Cuando se corta la fibra, capítulo 45 de Cómo funciona un telco](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html) · lectura
- [OTDRs, guía de referencia de la FOA (inglés)](https://www.thefoa.org/tech/ref/testing/OTDR/OTDR.html) · referencia
- [Reflectómetro óptico en el dominio del tiempo (Wikipedia)](https://es.wikipedia.org/wiki/OTDR) · lectura
- [Recomendación UIT-T L.310: mantenimiento de la fibra según la topología de la red de acceso (inglés)](https://www.itu.int/rec/T-REC-L.310) · norma
- [Recomendación UIT-T L.313: pruebas de fibra con el servicio en marcha en redes de acceso (inglés)](https://www.itu.int/rec/T-REC-L.313) · norma
