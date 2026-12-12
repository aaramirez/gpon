---
titulo: "Medir la potencia: medidor, inspección y limpieza"
curso: "GPON: la red óptica pasiva"
posicion: "Capítulo 11 de 13"
url: https://aaramirez.github.io/gpon/11-medir-la-potencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Medir la potencia: medidor, inspección y limpieza

*La red de Las Acacias ya está encendida, y desde ahora la pregunta de cada visita técnica es la misma: ¿cuánta luz llega aquí? Este capítulo presenta las herramientas del técnico de planta y el hábito que más fallas evita: mirar y limpiar cada conector antes de enchufarlo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/11-medir-la-potencia.html.

Las Acacias lleva tres meses en servicio. Un lunes, una clienta de la manzana 27 llama: Internet se le corta varias veces al día. En la pantalla de la OLT su ONT aparece en línea, pero recibe la luz a −25,8 dBm, cuando sus vecinas de la misma caja están cerca de −21. Fibra Ejemplo manda a Marta, técnica de planta, con una mochila que casi no pesa: un medidor de potencia, un lápiz de luz roja, un pequeño microscopio y un estuche de limpieza.

En veinte minutos Marta encuentra la causa: el conector de la roseta tiene una mancha de grasa justo sobre el centro de la fibra. Lo limpia, lo mira de nuevo, lo conecta, y el medidor marca −21,1 dBm. La visita completa costó menos que la llamada de reclamo que vendría la semana siguiente.

Este capítulo abre esa mochila: con qué se mide, dónde y qué número esperar, y la causa más común de que el número salga mal, el conector sucio.

## El medidor de potencia y el medidor PON que mide sin cortar el servicio

> **Imagínalo así.** Piensa en un plomero que revisa la presión del agua en un edificio. No necesita ver las tuberías: pone un manómetro en la llave del sótano, en la del tercer piso y en la del departamento. Si en el sótano la presión está bien y en el tercer piso ya llega floja, la fuga está entre los dos. El medidor de potencia es ese manómetro, y la luz es el agua.

El instrumento básico es el **medidor de potencia óptica** (*optical power meter*, OPM): un aparato del tamaño de un control remoto, con un conector en la punta y una pantalla. Se le conecta una fibra y dice cuánta luz llega por ella, en **dBm** (decibeles referidos a un milivatio), la unidad que el capítulo 3 explica: 0 dBm es un milivatio, los números negativos son luz más débil y cada 3 dB menos es la mitad de la luz. Un medidor de campo típico lee entre unos +10 y −50 dBm.

Por dentro tiene un **fotodetector** (*photodetector*), un sensor que convierte la luz en corriente. Como no responde igual a todos los colores, el medidor viene **calibrado** (*calibrated*) para 1310, 1490, 1550 y 1625 nm, y el técnico elige en la pantalla el color que va a leer.

### Lo que el medidor común no puede hacer en una PON

Para medir con un medidor común hay que **desconectar** la ONT y conectar la fibra al medidor: el cliente se queda sin servicio mientras tanto. Y hay tres límites:

- **Solo ve la bajada.** El medidor recibe la luz de 1490 nm que manda la OLT. La luz de subida no la puede medir, porque una ONT desconectada de la red no transmite: espera la señal de la OLT antes de encender su láser.
- **Mezcla los colores.** Si el operador manda televisión en la misma fibra con luz de 1550 nm, el medidor común suma las dos luces y muestra un número más alto que la potencia real de los datos.
- **No ve las ráfagas.** En la subida cada ONT habla en turnos cortísimos (capítulo 8). Un medidor común promedia y no sabe cuándo empieza ni termina cada turno.

### El medidor PON

Para eso existe el **medidor PON** (*PON power meter*). Tiene dos conectores y se coloca **en el medio**, entre la fibra de la calle y la ONT. La luz lo atraviesa, como el agua a un medidor de consumo, y el servicio sigue funcionando: es un medidor **de paso** (*pass-through*).

Adentro lleva filtros que separan los colores y lee cada uno por su lado:

- la bajada de datos, en **1490 nm**;
- la bajada de video, en **1550 nm**, si existe;
- la subida de la ONT, en **1310 nm**, ráfaga por ráfaga, porque detecta cuándo empieza y termina cada turno.

Le «roba» a la línea un poco de luz (lo dice su hoja de datos), así que no se deja instalado. Fabricantes como EXFO, VIAVI, Fluke Networks o VeEX los venden; se nombran solo como ejemplos públicos del mercado.

*Diagrama: **El medidor PON, en el medio de la conversación.** Tres participantes: la OLT, en la central; el medidor PON, intercalado en la roseta; y la ONT de la casa. El tiempo corre hacia abajo. ① La OLT manda la bajada en 1490 nm, continua; ② el medidor la lee y la deja pasar hacia la ONT. ③ En su turno, la ONT manda una ráfaga de subida en 1310 nm; ④ el medidor detecta la ráfaga, la mide y la deja pasar hacia la central. ⑤ La pantalla muestra las dos potencias a la vez. Abajo, en gris, lo que pasaría con un medidor común: hay que desconectar la ONT, se ve solo la bajada y el cliente pierde el servicio mientras se mide.* ([ver el diagrama](https://aaramirez.github.io/gpon/11-medir-la-potencia.html#11-diagrama-1))

### La ONT también mide, pero no reemplaza al medidor

La ONT tiene su propio receptor y sabe con cuánta luz le llega la bajada. La OLT puede pedirle ese dato y, a su vez, mide la luz de subida de cada ONT. Así se ve la potencia de cada casa desde la oficina, sin salir a la calle: es el tablero que describe el capítulo [Vigilar la OLT](https://aaramirez.github.io/olt/11-vigilar-la-olt.html) del curso [OLT](https://aaramirez.github.io/olt/temario.html), y es lo que miró el NOC antes de mandar a Marta.

Ese dato es valioso, pero menos preciso que un instrumento, y sobre todo **la ONT solo sabe lo que llega a su puerta**: no puede decir si la luz se pierde en la troncal, en la caja o en la acometida. Para eso hay que medir en varios puntos del camino.

## Dónde medir: salida de la OLT, caja NAP y roseta

Como el plomero, **se mide en puntos conocidos y se compara con lo que debería haber**, según el presupuesto óptico del capítulo 6. Para la casa más lejana de Las Acacias, la del fondo de la manzana 32, a 4,6 km de fibra, el diseño queda así (valores de ejemplo):

| Punto de medición | Qué hay antes | Pérdida del tramo | Potencia esperada |
|---|---|---|---|
| **Salida del puerto de la OLT** | El módulo óptico del puerto | — | +3,0 dBm |
| **Entrada del armario** | Conector del ODF (0,4), 3 km de troncal (0,75) y 3 empalmes (0,3) | 1,45 dB | +1,55 dBm |
| **Salida de la caja NAP** | Splitter 1:8 del armario (10,5), conector de salida del armario (0,4), 1,4 km de distribución (0,35), 3 empalmes (0,3), splitter 1:8 de la caja (10,5) y conector del puerto de la caja (0,4) | 22,45 dB | −20,9 dBm |
| **Roseta de la casa** | 200 m de acometida (0,05), 2 empalmes (0,2) y el conector de la roseta (0,4) | 0,65 dB | −21,6 dBm |

El diseño de Las Acacias es la cascada 1:8 × 1:8 del capítulo 4: un splitter 1:8 por puerto en el armario de la entrada y, en la caja de cada manzana, dos splitters 1:8, uno por cada mitad de la manzana. La fibra resta unos 0,25 dB por kilómetro a 1490 nm, cada uno de los 4 conectores del camino 0,4 dB y cada uno de los 8 empalmes por fusión 0,1 dB (capítulos 5 y 6): en total, 24,55 dB de pérdida, los valores de diseño del capítulo 4.

Fíjate dónde está casi toda la pérdida: **en los dos splitters**, 10,5 dB cada uno. Los 4,6 km de fibra restan poco más de un decibel: cuando un número sale mal, rara vez la culpa es de la distancia.

*Diagrama: **La escalera de la luz en Las Acacias.** De izquierda a derecha, el camino de la bajada de la OLT a la casa más lejana, con cuatro puntos de medición marcados con un medidor: la salida del puerto, la entrada del armario, la salida de la caja NAP y la roseta. La línea naranja es la potencia: casi plana en la fibra y con dos escalones grandes en los splitters. Debajo de cada punto, el valor esperado. La franja verde de la derecha es la ventana del receptor de una ONT clase B+, de −8 a −27 dBm; la casa queda unos 5,4 dB por encima del borde. Los dos escalones son los splitters 1:8 del armario y de la caja.* ([ver el diagrama](https://aaramirez.github.io/gpon/11-medir-la-potencia.html#11-diagrama-2))

### Cómo se busca el tramo

El técnico mide en la roseta: si el número es el esperado, la planta está bien y el problema es de la ONT o de la casa. Si es bajo, sube a la caja: si allí está bien, el daño está en la acometida o en sus conectores. Si la caja también está baja, sube al armario, y así hasta que la luz «aparece». **El tramo dañado es el que queda entre el último punto malo y el primero bueno.**

Dos detalles prácticos hacen la búsqueda más rápida:

- **En la caja se compara con las vecinas.** El técnico puede medir el puerto libre de la caja, si hay uno, o mirar en la OLT las demás ONT de su mismo splitter y las del otro splitter de la caja. Si todas están bien, la caja está bien, y solo queda la acometida de esa casa.
- **La salida de la OLT casi nunca se mide en la calle.** Se mide en la central, con un latiguillo, cuando hay sospecha del módulo del puerto. Si todas las ONT de un puerto bajaron a la vez, la primera pregunta es para la central, no para la calle (capítulo 13).

Prueba la búsqueda tú. El laboratorio esconde una falla distinta cada vez.

> **Laboratorio interactivo: Mide en tres puntos**
>
> Elige un caso y lleva el medidor a la OLT, al armario, a la caja y a la roseta. Compara cada lectura con el valor esperado y marca el tramo donde se pierde la luz. Intenta encontrarlo con el menor número de mediciones.
>
> Valores esperados de la casa más lejana de Las Acacias (capítulo 6): splitter 1:8 en el armario y otro 1:8 en la caja (capítulo 4). Cada lectura tiene un error de medición de ±0,1 dB, como un instrumento real.
>
> Se usa en la página: https://aaramirez.github.io/gpon/11-medir-la-potencia.html#11-lab-1

### Práctica (en la terminal): Convierte las lecturas del medidor a milivatios

El medidor muestra dBm porque así las pérdidas se restan. Vas a pasar algunas lecturas de este capítulo a milivatios para ver cuánta luz es de verdad. Solo es una cuenta: no toca nada de tu computadora.

```
# Windows (PowerShell)
[math]::Pow(10, 3/10)
[math]::Pow(10, -21.6/10)
[math]::Pow(10, -27/10)
[math]::Pow(10, 3/10) / [math]::Pow(10, -21.6/10)

# macOS y Linux
awk 'BEGIN{print 10^(3/10)}'
awk 'BEGIN{print 10^(-21.6/10)}'
awk 'BEGIN{print 10^(-27/10)}'
awk 'BEGIN{print 10^(3/10) / 10^(-21.6/10)}'
```

1. La primera línea convierte los +3 dBm de la salida de la OLT: anota el resultado en milivatios.
2. La segunda y la tercera convierten la luz que llega a la casa más lejana (−21,6 dBm) y el borde de la ventana de la ONT (−27 dBm). Multiplica por 1.000 para leerlas en microvatios.
3. La cuarta dice cuántas veces más luz sale de la OLT que la que llega a la roseta.
4. Repite la segunda línea con −25,8, la lectura de la clienta del principio, y compárala con −21,6.

**Qué observar:** de unos 2 mW que salen de la OLT llegan unos 7 microvatios a la casa: la luz se divide unas 290 veces en el camino, y casi todo eso lo hacen los splitters. Los 4,2 dB de diferencia entre −21,6 y −25,8 parecen pocos en la pantalla, pero son más de dos veces y media menos luz. Por eso un medidor que lee décimas de decibel importa, y por eso un conector sucio que se come «solo» 3 dB se lleva la mitad de la luz.

## El localizador visual (luz roja) para fibras cortas

El medidor dice cuánta luz llega, pero no dónde se escapa. Para tramos cortos, como un latiguillo, una acometida o las fibras dentro de una caja, el técnico tiene una herramienta más simple: el **localizador visual de fallas** (*visual fault locator*, VFL), un lápiz con un láser rojo, visible, de 650 nm.

Se conecta a una punta de la fibra y se enciende. La luz roja viaja por el vidrio y, donde la fibra está rota, doblada de más o mal empalmada, **se escapa y se ve**: la cubierta del cable brilla como una brasa en ese punto. Si la fibra está sana, la luz sale por la otra punta como un puntito rojo. Así se resuelven en segundos tres preguntas de cada día:

- **¿Esta fibra tiene continuidad?** Si la luz sale por la otra punta, sí.
- **¿Cuál de estas fibras es?** En una caja con muchas fibras, la que se ilumina es la que se busca.
- **¿Dónde está la curva?** Un cable apretado por una grapa o doblado detrás de un mueble brilla justo en el lugar del daño.

El localizador tiene un límite claro: la luz roja se pierde mucho más rápido que la de 1310 o 1490 nm, y su alcance útil es de pocos kilómetros, según su potencia. Además, solo se ve si la cubierta deja pasar algo de luz: en un cable grueso de planta externa, con varias capas, no se ve nada. Para tramos largos o enterrados hace falta el OTDR del capítulo 12.

### La luz que no se ve no se mira

La luz del VFL se ve; la de la PON, no. La bajada de 1490 nm, la subida de 1310 y sobre todo el video de 1550, que algunos operadores amplifican bastante, son **infrarrojas** (*infrared*), invisibles para el ojo. Por eso la regla de todos los técnicos es **nunca mirar la punta de una fibra a simple vista**, aunque parezca apagada: para eso está el microscopio de inspección, que muestra la imagen en una pantalla.

## El conector sucio: la falla más común y la más barata de evitar

Volvamos a la roseta de la manzana 27. ¿Por qué una mancha de grasa se puede comer cinco decibeles?

Es una cuestión de tamaño. La luz de una fibra monomodo viaja por un **núcleo** (*core*) de unas 9 micras de diámetro, rodeado por un **revestimiento** (*cladding*) de 125 micras. Una micra es la milésima parte de un milímetro: un cabello humano mide entre 50 y 100. Una mota de polvo del aire mide justamente entre 1 y 10 micras, el tamaño del núcleo. **Una sola partícula sobre el núcleo puede tapar una buena parte del camino de la luz.**

En un conector, dos fibras se enfrentan punta con punta dentro de un **adaptador** (*adapter*), un pequeño tubo que las alinea. Para que la luz pase de una a otra, las dos caras tienen que tocarse. Cualquier cosa entre ellas desvía la luz, la absorbe o la refleja hacia atrás:

- **Polvo**, que llega del aire en cuanto el conector queda sin su **tapa guardapolvo** (*dust cap*). Suele estar hecho de sílice, el mismo material del vidrio, y si se aprieta entre dos caras las **raya**.
- **Grasa de los dedos**, de tocar la punta «para ver si está limpia». Forma una película que se corre al conectar.
- **Restos de limpieza mal hecha**: pelusa de un pañuelo de papel, alcohol que se secó con marcas, polvo arrastrado de un lado al otro.
- **Daños**: rayones, astillas y **picaduras** (*pits*) que deja una partícula dura aplastada al conectar. No se limpian: el conector se cambia.

Y la suciedad **se contagia**: un latiguillo sucio le deja polvo al adaptador, y el adaptador ensucia al siguiente conector. Por eso se limpia de los dos lados, cada vez.

Hay una segunda falla que se confunde con la suciedad: **mezclar tipos de pulido**. Los conectores de la PON son casi siempre **SC/APC** (*Angled Physical Contact*, contacto físico en ángulo), verdes, con la punta pulida en un ángulo de 8 grados para que la luz reflejada no vuelva al láser (capítulo 3). Existen también los **SC/UPC** (*Ultra Physical Contact*, contacto físico ultrapulido), azules, con la punta recta. Encajan en el mismo adaptador, pero al enfrentarse dejan un hueco en cuña: la pérdida sube varios decibeles y la reflexión se dispara. Un técnico de PON mira el color antes de enchufar.

> **En la práctica.** Fabricantes de instrumentos y asociaciones del sector coinciden en que la suciedad en los conectores es la causa número uno de los problemas de luz en la fibra. Para un supervisor de planta eso son tres compras baratas (tapas guardapolvo, un limpiador de un clic por mochila y un microscopio por cuadrilla) y una regla: ningún conector se enchufa sin mirarlo.

## Inspeccionar con microscopio y limpiar antes de conectar

La herramienta para mirar es el **microscopio de inspección de fibra** (*fiber inspection probe* o *fiberscope*). Los de hoy son una sonda del tamaño de un lápiz grueso que se apoya en el conector o se mete en el adaptador, y muestran la punta en la pantalla de un teléfono, de una tablet o del propio medidor, aumentada unas 200 a 400 veces. Muchos traen **análisis automático** (*auto-analysis*): comparan cada mancha con una norma y dicen **pasa** o **falla**.

### Las zonas de la cara del conector

La norma que se usa en todo el mundo para decidir es la **IEC 61300-3-35**, de la **IEC** (*International Electrotechnical Commission*, Comisión Electrotécnica Internacional). Divide la cara del conector en anillos, del centro hacia afuera, y le pone a cada uno una tolerancia distinta:

- **Zona A, el núcleo** (*core*), un círculo de 25 micras alrededor del centro: es por donde pasa la luz. En monomodo, la tolerancia es mínima: una partícula o un rayón ahí casi siempre hacen fallar el conector.
- **Zona B, el revestimiento** (*cladding*), hasta unas 110 micras de diámetro en la edición de 2022 (115 en las anteriores): se admiten algunas marcas pequeñas, pero no grandes.
- **Zona C, el adhesivo** (*adhesive*), el anillo de pegamento que sujeta la fibra en la **férula** (*ferrule*), el cilindro de cerámica de 2,5 mm que lleva la fibra en el centro.
- **Zona D, el contacto** (*contact*), el resto de la cara de la férula, hasta 250 micras. La edición de 2022 ya no decide con estas dos zonas si el conector pasa o falla, pero recomienda limpiarlas: el polvo suelto de afuera migra hacia el centro al conectar.

*Diagrama: **La punta de un conector al microscopio.** A la izquierda, la cara de la férula vista de frente, a escala: el núcleo de 9 micras en el centro, dentro de la zona A de 25 micras; el revestimiento de 125 micras, con la zona B; el anillo del adhesivo (zona C) y la zona de contacto (zona D) hasta 250 micras. Arriba, a la misma escala, una mota de polvo de 8 micras, casi del tamaño del núcleo; abajo, una barra de 100 micras, el grosor de un cabello. A la derecha, la regla de cada zona, de la más estricta (núcleo) a la más tolerante (contacto).* ([ver el diagrama](https://aaramirez.github.io/gpon/11-medir-la-potencia.html#11-diagrama-3))

### Mirar, limpiar, volver a mirar

El procedimiento es siempre el mismo, y su orden importa:

1. **Inspeccionar** las dos caras: la del conector y la del adaptador o del puerto donde va a entrar. Mirar solo una no sirve, porque la suciedad se contagia.
2. Si las dos están limpias, **conectar**.
3. Si hay suciedad, **limpiar en seco** (*dry cleaning*): con un **limpiador de un clic** (*one-click cleaner*), una herramienta del tamaño de un marcador que arrastra una cinta limpia sobre la punta al apretarla, o con un casete de cinta. La limpieza en seco resuelve casi todo el polvo.
4. **Inspeccionar otra vez.** Nunca se da por limpio un conector sin volver a mirarlo.
5. Si la mancha sigue, sobre todo si es grasa, **limpiar en húmedo** (*wet cleaning*): una gota de alcohol isopropílico de alta pureza en un paño sin pelusa, pasar la punta de lo húmedo a lo seco, para no dejar marcas, e inspeccionar de nuevo.
6. Si después de dos o tres intentos queda un rayón o una picadura en el núcleo, **no se conecta**: se cambia el latiguillo o se rehace el conector.

Nunca se sopla la punta, se frota en la ropa, se usa algodón o papel, ni se toca con el dedo.

*Diagrama: **Mirar, limpiar, volver a mirar.** El procedimiento de cada conexión como un diagrama de decisiones, de arriba abajo. Empieza en «inspeccionar las dos caras». Si están limpias, la flecha verde lleva a «conectar». Si no, se limpia en seco y se vuelve a inspeccionar; si la mancha sigue, se limpia en húmedo y se vuelve a inspeccionar. Si después de dos o tres vueltas queda un daño en el núcleo, la flecha naranja lleva a «cambiar el conector». A la derecha, cuánto tarda cada paso: segundos, comparados con la hora de una visita repetida.* ([ver el diagrama](https://aaramirez.github.io/gpon/11-medir-la-potencia.html#11-diagrama-4))

Ahora mira tú. Los conectores del laboratorio son dibujos esquemáticos, pero siguen la misma lógica que un microscopio real con análisis automático.

> **Laboratorio interactivo: ¿Limpio o sucio?**
>
> Elige un conector de la bandeja y míralo al microscopio, con sus zonas marcadas. Decide: conectarlo, limpiarlo en seco, limpiarlo en húmedo o descartarlo. Después de limpiar, vuelve a mirar. Abajo verás cuánta pérdida agrega cada conector que decidiste conectar y si tu instalación queda dentro del margen.
>
> Imágenes esquemáticas y pérdidas de ejemplo. El análisis automático imita la idea de la IEC 61300-3-35: nada en la zona A, solo marcas pequeñas en la B; las de afuera se limpian, pero no deciden. Un conector limpio en buen estado pierde unos 0,4 dB, el valor de diseño del capítulo 4.
>
> Se usa en la página: https://aaramirez.github.io/gpon/11-medir-la-potencia.html#11-lab-2

### Práctica (en el navegador): Mira conectores sucios y limpios de verdad

La Fiber Optic Association (FOA), una asociación técnica sin fines de lucro que forma instaladores de fibra, publica gratis su guía de referencia. Abre su página sobre [limpieza de conectores](https://www.thefoa.org/tech/ref/termination/cleaning.html) y la nota de un fabricante de instrumentos sobre los [cambios de la norma IEC 61300-3-35](https://www.flukenetworks.com/blog/cabling-chronicles/easier-fiber-end-face-inspection) (las dos en inglés; el traductor del navegador sirve).

1. En la página de la FOA, busca las tres fotos de conectores (suciedad, contaminación y limpio) y describe con tus palabras qué diferencia ves en el centro.
2. Anota qué dice la guía sobre las tapas guardapolvo, el aire comprimido y el alcohol isopropílico.
3. En la nota sobre la norma, busca qué zonas dejaron de decidir si un conector pasa o falla en la edición de 2022 y por qué.

**Qué observar:** las fotos de la FOA muestran lo que este capítulo describe: en un conector limpio el núcleo es un punto oscuro y nítido; en uno sucio aparecen manchas y partículas encima o alrededor. La guía insiste en limpiar antes de cada conexión y de cada medición, y la norma se concentra en el núcleo y el revestimiento porque es ahí donde pasa la luz. Si una página cambió de lugar, busca «FOA cleaning connectors» o «IEC 61300-3-35 2022».

## Certificar una instalación: la medición que queda registrada

La otra mitad del trabajo es medir **cuando todo está bien**, al terminar cada obra y cada instalación, y guardar el número. A eso se le llama **certificar** (*certify*), y esa medición es la referencia de los próximos veinte años.

### Al construir la planta

Cuando la cuadrilla termina de tender y empalmar la troncal y la distribución del barrio, y antes de que haya un solo cliente, se mide cada fibra con dos instrumentos:

- **Una fuente de luz y un medidor** (*light source and power meter*, o en un solo equipo *optical loss test set*, OLTS): la fuente pone una luz conocida en una punta y el medidor la lee en la otra. La diferencia es la **pérdida de inserción** (*insertion loss*) del tramo, que se compara con la calculada, en 1310 y 1550 nm. La norma de referencia es la IEC 61280-4-2.
- **Un OTDR**, que dibuja la fibra entera con cada empalme y conector, como explica el capítulo 12. Esa primera traza, la **traza de referencia** (*baseline trace*), se guarda.

### Al instalar cada casa

Cuando el técnico conecta una casa nueva, su última tarea antes de irse es medir en la roseta con el medidor PON, con la ONT funcionando, y registrar:

- la **potencia de bajada** en 1490 nm (y en 1550 si hay video) y la de **subida** de la ONT en 1310;
- la **caja y el puerto** donde conectó la acometida, para que el mapa de la planta y el sistema de la OLT digan lo mismo (el capítulo [La planta en el mapa](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html) de «Cómo funciona un telco» cuenta por qué importa);
- la **imagen del microscopio** del conector de la roseta, si su sonda la guarda;
- y la hora, el técnico y la orden de trabajo.

Para aceptar la instalación, Fibra Ejemplo pide dos condiciones, que son un criterio de ejemplo y no una norma: que la bajada llegue a **−24 dBm o más**, para dejar al menos 3 dB de margen sobre el borde de −27 de una ONT clase B+, y que quede **a no más de 2 dB del valor que calculó el diseño** para esa casa. Una casa de la manzana 32 que mida −23,9 dBm pasa la primera regla, pero falla la segunda: el diseño decía −21,6, y faltan 2,3 dB que alguien dejó en un conector sucio o en una acometida mal tendida. Mejor encontrarlos hoy.

*Diagrama: **Del medidor al registro.** Cuatro participantes: el técnico en la roseta, el medidor PON, la aplicación de órdenes de trabajo en su teléfono y los sistemas del operador (el mapa de la planta y el gestor de la OLT). El tiempo corre hacia abajo. ① El técnico intercala el medidor y ② lee las potencias de bajada y de subida. ③ Las carga en la orden con la caja, el puerto y la foto del conector. ④ La aplicación las compara con el valor de diseño de esa casa y con el criterio de aceptación. ⑤ Si pasan, la orden se cierra y el puerto queda confirmado en el mapa; ⑥ si no, la aplicación pide revisar antes de cerrar. Al final, la OLT empieza a vigilar esa ONT con el mismo número como punto de partida.* ([ver el diagrama](https://aaramirez.github.io/gpon/11-medir-la-potencia.html#11-diagrama-5))

> **Un caso real.** Un operador FTTH de la región tenía muchas visitas repetidas en instalaciones nuevas: clientes que a las pocas semanas reclamaban cortes intermitentes. Al revisar, encontró que la medición de cierre se hacía con la ONT, leyendo el dato que mostraba el equipo, y se anotaba a mano solo si el técnico se acordaba. Cambió dos cosas: entregó microscopios a todas las cuadrillas de instalación y obligó a cargar la lectura del medidor y la foto del conector en la orden antes de poder cerrarla, con un aviso automático si la potencia quedaba lejos del diseño. Los primeros meses hubo quejas por el tiempo extra de cada instalación; después, las visitas repetidas por problemas de luz bajaron de forma clara. Y ganó algo más: una medición de referencia para cada casa, que el NOC usa para saber si una potencia «baja» es nueva o siempre fue así.

Volviendo a Marta: antes de medir, abrió la orden de instalación de esa casa. La medición de cierre decía −21,0 dBm, así que los 4,8 dB que faltaban eran nuevos: buscaba algo que había cambiado, y el conector engrasado de la roseta era justo eso.

La idea con la que cierra este capítulo es la costumbre que más fallas evita en toda la planta: **inspeccionar, limpiar y después conectar; la mitad de las fallas de luz se evitan antes de que existan.** Y cuando la medición se hace bien y se guarda, cada número futuro tiene con qué compararse.

### Pruébate

- **¿Qué ventaja tiene un medidor PON frente a un medidor de potencia común?**
  Respuesta: Se intercala entre la fibra y la ONT sin cortar el servicio, separa los colores con filtros (1490, 1550 y 1310 nm) y mide la ráfaga de subida de la ONT, que un medidor común no puede ver.
- **¿Por qué un medidor común conectado a la fibra de la roseta no puede medir la subida?**
  Respuesta: Porque la ONT está desconectada de la red y no transmite: espera la señal de la OLT para encender su láser. Además, el medidor común no ve ráfagas sino un promedio.
- **La roseta de una casa mide −25 dBm, la salida de su caja mide lo esperado (−20,9 dBm) y las demás casas de la caja están bien. ¿Dónde está el problema?**
  Respuesta: Entre la caja y la roseta: en la acometida, en el conector de la caja o en el de la roseta.
- **¿Por qué una mota de polvo de 8 micras puede arruinar un conector?**
  Respuesta: Porque el núcleo de la fibra monomodo mide unas 9 micras: la mota puede tapar buena parte del camino de la luz y, apretada entre dos caras, rayarlas.
- **¿Cuál es el orden correcto para conectar una fibra?**
  Respuesta: Inspeccionar las dos caras, limpiar si hace falta, volver a inspeccionar y solo entonces conectar; si queda un daño en el núcleo, cambiar el conector.
- **¿Para qué sirve guardar la medición de cierre de cada instalación?**
  Respuesta: Para tener una referencia: cuando años después la potencia de esa casa baje, se sabe si el cambio es nuevo y cuánto vale.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las clases de láser (1, 2, 3R, 3B, 4) y en cuál suelen estar un localizador visual y un amplificador de video de 1550 nm?
   Pista: busca «IEC 60825-1 clases de láser».
2. ¿Por qué un fotodetector de germanio o de InGaAs responde distinto a cada longitud de onda?
   Pista: busca «responsividad fotodiodo InGaAs curva».
3. ¿Qué es la pérdida de retorno (*return loss*) de un conector y por qué los conectores APC la mejoran tanto frente a los UPC?
   Pista: busca «return loss APC UPC dB».
4. ¿Cómo funciona por dentro un limpiador de un clic y cuántas limpiezas dura uno?
   Pista: busca «one-click fiber cleaner how it works».
5. ¿Qué es el método de «un latiguillo de referencia» para medir la pérdida de un tramo y por qué cambia el resultado según cuántos latiguillos se usen?
   Pista: busca «one jumper reference method fiber loss».

### Para saber más

- [La fibra y la red de distribución óptica, capítulo 17 de Cómo funciona un telco](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html) · lectura
- [Medir la potencia óptica, guía de referencia de la FOA (inglés)](https://www.thefoa.org/tech/ref/testing/test/power.html) · referencia
- [Limpieza de conectores, guía de referencia de la FOA (inglés)](https://www.thefoa.org/tech/ref/termination/cleaning.html) · referencia
- [Los cambios de la norma IEC 61300-3-35 de inspección de conectores (Fluke Networks, inglés)](https://www.flukenetworks.com/blog/cabling-chronicles/easier-fiber-end-face-inspection) · lectura
- [Vigilar la OLT: alarmas, potencias y estadísticas del puerto, en el curso OLT](https://aaramirez.github.io/olt/11-vigilar-la-olt.html) · lectura
