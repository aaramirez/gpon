---
titulo: "Fallas de planta: leer el patrón y mandar al técnico correcto"
curso: "GPON: la red óptica pasiva"
posicion: "Capítulo 13 de 13"
url: https://aaramirez.github.io/gpon/13-fallas-de-planta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Fallas de planta: leer el patrón y mandar al técnico correcto

*Una casa sin luz, una caja entera caída o medio barrio a oscuras: cada patrón apunta a un tramo distinto de la planta. Este capítulo enseña a leerlo antes de despachar, para que salga el técnico correcto, con la herramienta correcta, al lugar correcto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/13-fallas-de-planta.html.

Es martes por la mañana en el NOC de Fibra Ejemplo. En la pantalla de Las Acacias hay tres cosas a la vez: una ONT de la manzana 6 sin luz desde anoche; las cinco ONT de la manzana 11, las de todos sus clientes, sin luz desde las 8:12, todas en el mismo minuto; y, en la manzana 27, ninguna caída, pero sus ocho clientes con la potencia más baja que hace un mes.

Hay dos cuadrillas disponibles. Una lleva un medidor PON, un microscopio y acometidas de repuesto; la otra, un OTDR, una empalmadora y un rollo de cable. Mandar la equivocada a cada lugar cuesta la mañana entera: el técnico de instalaciones no puede empalmar un cable de distribución, y la cuadrilla de planta externa no tiene nada que hacer en la roseta de una casa.

La supervisora no adivina. **Lee el patrón**: cuántas casas cayeron, cuáles, cuándo y con qué potencia estaban antes. Cada patrón apunta a un tramo distinto de la planta, y cada tramo tiene su técnico. Este capítulo enseña esa lectura, con lo que ya sabemos de medir (capítulo 11) y del OTDR (capítulo 12).

## Las fallas típicas: corte, conector sucio, curva, splitter dañado, agua en la caja y acometida arrancada

La planta de una PON falla de pocas maneras, y conviene conocerlas por su nombre, porque cada una deja una huella distinta:

| Falla | Qué pasó | Cuántas casas | Cómo se ve la potencia | Cómo se ve en el OTDR |
|---|---|---|---|---|
| **Corte** (*fiber cut*) | Una máquina, un camión alto, una rama, un roedor | Las de todo lo que cuelga del punto | Desaparece de golpe | La traza cae al ruido antes de tiempo |
| **Conector sucio** | Polvo o grasa entre dos caras (capítulo 11) | Una, o las de una caja si es un puerto de entrada | Baja de a poco, o de golpe tras una visita | Pico con escalón más grande y más reflectivo |
| **Curva** (*macrobend*) | Una fibra doblada en una caja, una grapa apretada, un cable aplastado | Una o varias | Baja, más a 1550 que a 1490 nm; a veces cambia con el calor | Escalón que crece a 1550 nm |
| **Splitter dañado** | Golpe, agua o una salida defectuosa | Las de una salida o las de todo el splitter | Baja en una o en todas las salidas | Escalón mayor que la pérdida nominal |
| **Agua en la caja** | Una caja de empalme mal cerrada que se llena con la lluvia | Las de los empalmes de esa caja | Baja de a poco durante semanas, peor después de llover | Escalones que crecen en los empalmes de la caja |
| **Acometida arrancada** | Un camión, una mudanza, una obra en la fachada | Una | Desaparece de golpe | Corte en los primeros cientos de metros desde la caja |

Dos fallas de la lista no son de la planta, pero se confunden con ella y hay que descartarlas primero: el **módulo óptico del puerto de la OLT** que se degrada o muere (lo ve el curso [OLT](https://aaramirez.github.io/olt/temario.html)), y la **ONT** de la casa que se apaga o falla (lo ve el curso [ONT](https://aaramirez.github.io/ont/temario.html)). Un corte de luz en la casa, que la ONT avisa con su «último aliento» antes de apagarse, tampoco es un problema de fibra.

*Diagrama: **Dónde vive cada falla.** El árbol de un puerto de Las Acacias, de izquierda a derecha: la OLT, la troncal, el armario con el splitter 1:8 del puerto, sus ocho fibras de distribución, dos para cada una de las cuatro cajas, cada caja con sus dos splitters 1:8 (uno por mitad de manzana) y las acometidas a las casas. Sobre el árbol, cada falla típica marcada con un número en el tramo donde suele ocurrir; arriba a la izquierda, la lista con las casas que puede dejar sin servicio cada una: el corte de la troncal (64 casas), el agua en una caja de empalme de la distribución (16), el splitter dañado de una caja (8, una mitad de manzana), la curva en una caja (1 a 16), el conector sucio y la acometida arrancada (1). Los dos recuadros grises de los extremos, el módulo de la OLT y la ONT, son fallas de otros cursos que se descartan primero.* ([ver el diagrama](https://aaramirez.github.io/gpon/13-fallas-de-planta.html#13-diagrama-1))

## El patrón dice el tramo: una ONT, todas las de una caja o todas las del puerto

La planta de una PON tiene forma de **árbol**: la troncal es el tronco, el splitter 1:8 del armario la primera bifurcación, cada una de sus ocho fibras una rama que llega a un splitter 1:8 de una caja, y cada acometida una hoja. Como el capítulo 4 eligió la cascada 1:8 × 1:8, cada caja de manzana tiene dos splitters: uno para cada mitad de sus 16 casas, cada uno con su propia fibra desde el armario. Cuando una falla corta el árbol en un punto, se quedan sin luz **todas las hojas que cuelgan de ese punto, y ninguna más**. Por eso la pregunta que ordena todo es: **¿cuál es el punto más bajo del árbol que tienen en común todas las casas caídas?**

«Cómo funciona un telco» cuenta esta lectura desde los sistemas de monitoreo en su capítulo [Cuando se corta la fibra](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html), y el curso OLT, desde las alarmas del equipo en [Vigilar la OLT](https://aaramirez.github.io/olt/11-vigilar-la-olt.html). Aquí se mira desde la planta, con el árbol de Las Acacias:

- **Una sola ONT** caída, y sus vecinas de caja bien: el problema está en lo único que es solo suyo, la **acometida**, la roseta, el puerto de la caja donde se conecta, o la propia ONT.
- **Todas las ONT de un splitter de la caja** (hasta 8 casas), media manzana, y la otra mitad bien: el problema está en ese **splitter** o en **su fibra** desde el armario.
- **Todas las ONT de una caja** (hasta 16 casas), las dos mitades juntas, y las otras cajas del puerto bien: el problema está en lo que comparten los dos splitters, la **caja** misma o su **derivación**, el tramo de cable que lleva sus dos fibras.
- **Todas las ONT de un puerto** (hasta 64 casas; en el primer año, con el 40 % de penetración del capítulo 4, unas 26): el problema está en la **troncal** de ese puerto, el splitter del armario o el **módulo del puerto** de la OLT. Antes de mandar a nadie a la calle, la central revisa el módulo.
- **Todas las ONT del barrio**, los ocho puertos a la vez: el **cable troncal** que lleva las ocho fibras, o la tarjeta de la OLT. Fue el caso del jueves del capítulo 12.

### Cuando el patrón no coincide con el árbol: el cable físico

Hay un patrón que confunde a quien solo mira el árbol lógico, y vale la pena conocerlo. En Las Acacias, cada puerto alimenta cuatro manzanas, y el árbol lógico dice: puerto, armario, caja. Pero **los cables de la calle no siguen el árbol lógico**. Por una misma calle corre un solo cable de distribución que lleva, dentro de su cubierta, las fibras de **varias cajas de puertos distintos**: es más barato tender un cable de muchas fibras por calle que un cable por puerto. Cada caja se une a ese cable con un tramo corto, la **derivación** (*branch cable*), que sale de un empalme del cable de la calle.

Entonces, si una máquina corta el cable de la calle C, caen a la vez las cajas de las manzanas que ese cable alimenta **más allá del corte**, que pueden ser de cuatro puertos diferentes. Mirado con el árbol lógico, el patrón no tiene sentido: «¿cuatro puertos con una caja caída cada uno?». Mirado con el mapa de la planta, es obvio: todas esas cajas están en la misma calle, del mismo lado del corte.

Por eso el inventario lógico (qué casa cuelga de qué puerto) no alcanza: hace falta el **inventario físico**, qué fibra va por qué cable y qué cable por qué calle, que es justamente lo que guarda un GIS de planta. El capítulo [La planta en el mapa](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html) de «Cómo funciona un telco» cuenta cómo se arma.

*Diagrama: **El árbol lógico y el cable físico.** A la izquierda, el árbol lógico de Las Acacias: cuatro de los ocho puertos, cada uno con sus cuatro cajas en columna. A la derecha, el mismo barrio en el mapa: las manzanas en filas, y un cable de distribución por cada calle que lleva las fibras de cajas de puertos distintos. Un corte en el cable de la calle 2, marcado en naranja, apaga las cajas de cuatro puertos distintos: en el árbol parecen cuatro fallas sueltas; en el mapa, una sola.* ([ver el diagrama](https://aaramirez.github.io/gpon/13-fallas-de-planta.html#13-diagrama-2))

Ahora haz tú de supervisora. Los casos del laboratorio mezclan todos los patrones, incluido el del cable físico.

> **Laboratorio interactivo: ¿Dónde está la falla?**
>
> Elige un caso y mira en el mapa del barrio qué ONT cayeron y con qué potencia estaban antes; toca una casa para ver su historia. Marca el tramo dañado antes de mandar el camión: la acometida, la caja, el cable de una calle, el splitter del armario, la troncal de un puerto o el cable troncal completo. El laboratorio te dice si acertaste y a quién habrías despachado.
>
> Cada columna de manzanas es un puerto de la OLT (p1 a p8), con su splitter 1:8 en el armario. Cada caja tiene dos splitters 1:8: uno para las dos filas de casas de arriba y otro para las dos de abajo (la línea punteada), cada uno con su fibra desde el armario. Cada calle tiene un cable de distribución que lleva las fibras de las ocho manzanas de su fila. Toca una casa para ver su potencia antes de la falla; el resumen de arriba cuenta todas. Datos de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/gpon/13-fallas-de-planta.html#13-lab-1

## Potencia baja frente a potencia ausente: degradación o corte

El patrón de **cuántas** casas dice el tramo. La **forma en el tiempo** de la potencia dice la falla. Hay dos familias, y la diferencia importa porque cambia la urgencia:

**Potencia ausente: un corte.** La luz desaparece de golpe, en el mismo segundo para todas las ONT afectadas. La OLT levanta la alarma de **pérdida de señal** (*LOS*, *Loss of Signal*) de cada una. No hay aviso previo y no hay servicio: es una reparación de urgencia. Las causas son mecánicas: algo cortó, arrancó o aplastó la fibra.

**Potencia baja: una degradación.** La luz sigue llegando, pero menos. La ONT funciona mientras la potencia esté dentro de su ventana, de −8 a −27 dBm para una clase B+, y la degradación se nota primero en el tablero y mucho después en el cliente. Sus formas típicas:

- **Una bajada lenta y sostenida**, de décimas de dB por semana: un conector que junta polvo, una caja de empalme donde entra humedad. Si la bajada es de todas las ONT de una caja a la vez, la causa está en la caja o antes; si es de una sola, en su acometida.
- **Un escalón de un día para el otro**: alguien tocó algo. Una visita técnica a la caja que dejó un conector sucio o una fibra mal acomodada, una acometida que quedó tirante después de una poda.
- **Un serrucho que sube y baja**: una curva sensible a la temperatura o al viento. Un cable aéreo que se estira con el calor de la tarde, una acometida que el viento mueve contra una esquina. La potencia es peor a cierta hora del día.
- **El borde con parpadeo**: una ONT que vive cerca de −27 dBm entra y sale de servicio varias veces al día. Para el cliente, «Internet se corta»; para la OLT, una seguidilla de alarmas que aparecen y se despejan solas.

Una degradación tiene una ventaja enorme sobre un corte: **avisa**. Si el operador mira las tendencias, puede ir a arreglarla en horario normal, antes de que el cliente note nada, con una visita programada en lugar de una de urgencia. Cómo la OLT y los sistemas de gestión convierten esas tendencias en alertas, con umbrales, persistencia e histéresis, es del capítulo [Vigilar la OLT](https://aaramirez.github.io/olt/11-vigilar-la-olt.html) del curso OLT y del curso [NMS](https://aaramirez.github.io/nms/temario.html).

*Diagrama: **Cuatro formas de perder la luz.** Cuatro gráficas pequeñas de la potencia que recibe una ONT durante 30 días, con la parte baja de la ventana de la ONT en verde y su borde de −27 dBm en naranja. Arriba a la izquierda, el corte: una línea plana en −21 que se interrumpe de golpe el día 18. Arriba a la derecha, la degradación lenta: una rampa que baja de −21 a −26 en tres semanas, típica de agua en una caja o de un conector que junta polvo. Abajo a la izquierda, el escalón: −21 hasta el día 12 y −24,5 desde entonces, después de una visita a la caja. Abajo a la derecha, el serrucho: una línea que oscila cada día alrededor de −26 y toca el borde por las tardes, una curva sensible al calor. Debajo de cada una, la falla probable y la urgencia.* ([ver el diagrama](https://aaramirez.github.io/gpon/13-fallas-de-planta.html#13-diagrama-3))

### Práctica (en el navegador): Haz un recorrido preventivo virtual

Los técnicos de planta recorren sus rutas mirando hacia arriba. Puedes hacer lo mismo desde tu casa con Street View, la vista a pie de calle de [Google Maps](https://www.google.com/maps), que funciona sin iniciar sesión.

1. Busca una calle de tu ciudad con cables en los postes, idealmente un barrio residencial con fibra aérea.
2. Arrastra el muñeco amarillo a la calle y recórrela unas tres cuadras.
3. Anota lo que veas con ojos de técnico de planta: cajas en los postes o en las fachadas (¿cerradas? ¿con cables colgando?); rollos de cable de reserva; cables que cruzan la calle muy bajos; ramas que tocan los cables; postes inclinados; acometidas que entran a las casas tirantes o dobladas en una esquina.
4. Para cada cosa anotada, piensa qué falla de la tabla de este capítulo podría causar y cuántas casas dejaría sin servicio.

**Qué observar:** en pocas cuadras suelen aparecer varios riesgos: una rama que en la próxima tormenta tira de un cable, una caja con la tapa abierta que deja entrar el agua, una acometida tensa sobre un borde filoso. Eso es lo que encuentra un recorrido preventivo, y cada hallazgo arreglado hoy es un corte que no ocurre mañana. Las imágenes de Street View pueden tener años: lo que ves puede ya no estar así.

## Del síntoma al despacho: qué técnico y con qué herramienta

Con el tramo y el tipo de falla, la supervisora arma el **despacho** (*dispatch*): quién va, con qué y adónde. Un despacho bien hecho tiene tres partes, y las tres salen del patrón:

1. **El lugar**: no «Las Acacias», sino «la caja de la manzana 11» o «la avenida, entre la cámara 2 y el armario». El mapa de la planta traduce el tramo en una dirección.
2. **El técnico**: cada tramo tiene su especialidad.
3. **La herramienta y el material**: lo que necesitará para medir y para reparar.

| Patrón | Tramo probable | A quién se despacha | Lleva |
|---|---|---|---|
| Una ONT sin luz, vecinas bien | Acometida, roseta o puerto de la caja | Técnico de instalaciones | Medidor PON, localizador de luz roja, microscopio y limpieza, acometida y conectores de repuesto |
| Una ONT con potencia baja, vecinas bien | Conector o curva en la acometida | Técnico de instalaciones, visita programada | Medidor PON, microscopio y limpieza |
| Media caja (8 casas) sin luz | Un splitter de la caja o su fibra desde el armario | Técnico de planta | Medidor, localizador de luz roja, OTDR de mano, splitter de repuesto |
| Una caja entera sin luz | La caja o su derivación | Técnico de planta | Medidor, OTDR de mano, empalmadora |
| Una caja entera con potencia baja | Caja de empalme con agua o splitter | Técnico de planta, visita programada | Medidor, OTDR, material de sellado, empalmadora |
| Cajas de varios puertos en la misma calle | Cable de distribución de esa calle | Cuadrilla de planta externa | OTDR, empalmadora, cable, escalera o camión |
| Un puerto entero | Módulo de la OLT, troncal del puerto o splitter del armario | Primero la central; después, planta | Módulo de repuesto; luego OTDR desde el ODF |
| Todo el barrio | Cable troncal (o tarjeta de la OLT) | Primero la central; después, cuadrilla de planta externa | OTDR, empalmadora, cable, cuadrilla completa |

Fíjate en dos reglas que salen de la tabla. La primera: **cuando el patrón incluye un puerto entero, la primera revisión es en la central**, porque un módulo óptico se cambia en minutos y no hace falta mover un camión. La segunda: **las degradaciones se programan; los cortes se atienden de inmediato.** Mandar una cuadrilla de urgencia a una caja que pierde 0,3 dB por semana es gastar la guardia de la noche en algo que podía esperar al lunes.

*Diagrama: **Del síntoma al despacho.** Cinco participantes: la OLT, el NOC, el mapa de la planta, la cuadrilla y el cliente; el tiempo corre hacia abajo. ① La OLT avisa que cayeron las 5 ONT de la manzana 11 en el mismo minuto, con LOS. ② El NOC le pregunta al mapa qué tienen en común; ③ el mapa contesta: la caja M11 y la derivación que la une con el cable de la calle 2; ninguna otra caja de esa calle cayó, así que el cable principal está bien. ④ El NOC descarta el módulo de la OLT, porque el resto del puerto está bien. ⑤ Despacha al técnico de planta a la caja M11, con OTDR y empalmadora. ⑥ El técnico mide desde la caja hacia el armario y ⑦ encuentra el corte a 40 m, en la derivación, y lo empalma; ⑧ la OLT ve volver las 5 ONT. ⑨ El NOC cierra el incidente y se avisa a los clientes. A la derecha, las fases: detectar, ubicar, despachar, reparar y cerrar.* ([ver el diagrama](https://aaramirez.github.io/gpon/13-fallas-de-planta.html#13-diagrama-4))

### La primera llamada también es parte del despacho

Muchas veces el patrón no viene de la OLT sino del teléfono: un cliente llama. El agente de atención que ve el estado de la ONT en su pantalla ya puede hacer la primera parte de la lectura: si la ONT está en línea con buena potencia, el problema no es de la planta (es la sesión, el Wi-Fi o el equipo de la casa); si está sin luz y sus vecinas también, ya hay un incidente abierto y no hace falta otra visita; si está sin luz y sus vecinas bien, es una visita de instalaciones. Una buena pantalla de atención evita la mitad de los despachos innecesarios.

> **En la práctica.** Para quien planifica cuadrillas o paga sus horas, el patrón se traduce en costo. Un técnico de instalaciones con su medidor y su microscopio resuelve la mayoría de las fallas de una sola casa en una visita corta. Una cuadrilla de planta externa con camión, escalera y empalmadora cuesta varias veces más por hora, y tiene sentido solo cuando el patrón dice cable o troncal. Cada despacho al tramo equivocado se paga dos veces: la visita que no sirvió y la que sí. Por eso los operadores miden el porcentaje de **visitas repetidas** y el de **despachos sin falla encontrada** como indicadores de qué tan bien se lee el patrón.

## Mantenimiento preventivo: recorridos, cajas cerradas y fibras de reserva

Todo lo anterior es mantenimiento **correctivo** (*corrective maintenance*): algo se rompió y se arregla. El **preventivo** (*preventive maintenance*) trata de que no se rompa, o de enterarse antes que el cliente. En la planta, sus herramientas son pocas y concretas:

- **Recorridos de la ruta** (*route patrols*). Un técnico recorre periódicamente las rutas aéreas y subterráneas mirando lo que la práctica de este capítulo te hizo mirar: ramas, postes inclinados, cables bajos, cajas abiertas, obras nuevas cerca de los ductos. Las obras merecen atención aparte: muchos operadores se inscriben en los sistemas municipales de aviso de excavaciones para enterarse antes de que llegue la máquina.
- **Cajas cerradas y selladas.** Cada vez que alguien abre una caja de empalme o una caja NAP, la cierra con su sello y sus tornillos completos. El agua entra por la caja que quedó «un poco abierta» después de una instalación con apuro.
- **Limpieza programada por tendencia.** Las ONT cuya potencia baja de a poco, que el sistema de la OLT ya marca, se agrupan por caja y se visitan en horario normal para inspeccionar y limpiar (capítulo 11).
- **Trazas de referencia y mediciones periódicas.** Repetir el OTDR en las troncales, o tener monitoreo permanente donde se justifica (capítulo 12), muestra los escalones que crecen antes de que sean un corte.
- **Fibras de reserva** (*spare fibers*). Los cables troncales y de distribución se tienden con más fibras de las que se usan. Si una fibra se daña dentro de un cable sano, se pasa el servicio a una fibra libre en el ODF y en el armario, sin abrir la calle; si el cable entero se corta, las reservas de cable en cada caja permiten empalmar sin tender cable nuevo.
- **Documentación al día.** Cada reparación que agrega empalmes o cambia una ruta actualiza el mapa y la traza de referencia. Un mapa viejo convierte el próximo despacho en adivinanza.

El preventivo cuesta dinero todos los meses, y su beneficio es invisible: el corte que no ocurrió. Por eso es lo primero que se recorta cuando aprieta el presupuesto. El equilibrio no es «todo preventivo»: hay fallas, como el camión que arranca un cable, que ningún recorrido evita, y para esas hace falta capacidad correctiva rápida. La pregunta útil es cuánto de cada uno.

> **Laboratorio interactivo: Preventivo o correctivo**
>
> Tienes un presupuesto anual fijo de mantenimiento para la planta de una zona de 10.000 casas. Mueve qué parte va a preventivo (recorridos, limpieza programada, cajas selladas) y qué parte a cuadrillas correctivas. Mira cuántas fallas hay en el año, cuánto tarda cada reparación y cuántas horas de servicio caído suman los clientes. Busca el punto donde el total es menor.
>
> Modelo inventado para mostrar el equilibrio, no datos de un operador: cinco tipos de falla con una frecuencia base, la parte que el preventivo puede evitar y las casas que afecta cada una. El preventivo rinde cada vez menos; las cuadrillas correctivas forman una cola, y la espera crece mucho cuando están casi llenas.
>
> Se usa en la página: https://aaramirez.github.io/gpon/13-fallas-de-planta.html#13-lab-2

> **Un caso real.** Un operador FTTH de la región tenía muchas visitas de planta por «caja entera con potencia baja» en una zona costera, casi siempre después de las lluvias. Al revisar las fotos de las cajas reparadas, el patrón era claro: cajas de empalme abiertas en instalaciones anteriores y mal cerradas, con los sellos fuera de lugar. Hizo tres cambios: un recorrido de todas las cajas de la zona para cerrarlas y sellarlas bien, una foto obligatoria de la caja cerrada al terminar cada trabajo y una alerta de tendencia por caja, que avisaba cuando todas sus ONT bajaban juntas. Las fallas por agua en esa zona bajaron de forma clara en la temporada de lluvias siguiente, y las que quedaron se atendieron como visitas programadas, antes de que los clientes se quedaran sin servicio.

## Lo que es de otros cursos: alarmas, monitoreo y el proceso completo de un corte

Este capítulo leyó las fallas desde la planta: qué tramo, qué falla, qué técnico. Hay tres piezas vecinas que tienen su propio dueño, y aquí solo se nombran:

- **Las alarmas y el monitoreo de toda la red**: cómo llegan las alarmas de cada OLT al sistema central, cómo se agrupan automáticamente las que tienen una misma causa (la **correlación**, *correlation*), cómo se fijan severidades y guardias y cómo se convierten en un incidente para el NOC. Es del curso [NMS](https://aaramirez.github.io/nms/temario.html).
- **Lo que la OLT sabe de cada ONT**: las alarmas de la norma, las potencias, los umbrales y las estadísticas de cada puerto. Es del curso [OLT](https://aaramirez.github.io/olt/temario.html), en su capítulo [Vigilar la OLT](https://aaramirez.github.io/olt/11-vigilar-la-olt.html).
- **El proceso completo de un corte**: el ticket masivo, la lista de afectados, el aviso al cliente por SMS y el análisis posterior. Está en el capítulo [Cuando se corta la fibra](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html) de «Cómo funciona un telco».

Volviendo al martes del NOC: la supervisora mandó al técnico de instalaciones a la manzana 6, donde encontró una acometida arrancada por un camión de mudanzas; a la cuadrilla de planta a la manzana 11, donde el corte estaba en la derivación que une la caja con el cable de la calle, a 40 m de la caja, por una poda; y agendó para el jueves una visita programada a la caja de la manzana 27, donde la potencia de sus ocho clientes bajaba junta. Tres patrones, tres despachos distintos, ninguno equivocado.

La idea con la que cierra este capítulo y el curso es la que ordena todo el trabajo de planta: **antes de despachar, mirar el patrón; cuántas casas cayeron y cuáles dice qué tramo revisar.** La fibra no avisa, pero el patrón de lo que dejó de funcionar casi siempre lo dice.

### Pruébate

- **Caen con pérdida de señal todas las ONT de la caja de la manzana 11, y las otras tres cajas del mismo puerto siguen bien. ¿Dónde buscas?**
  Respuesta: En la caja o en su derivación, el tramo de cable que lleva las fibras de sus dos splitters: es el punto más bajo del árbol que comparten todas. Si cayeran solo las de una mitad de la manzana, sería uno de los dos splitters o su fibra.
- **Caen todas las ONT de un puerto. ¿Qué se revisa antes de mandar un camión?**
  Respuesta: El módulo óptico de ese puerto en la OLT, en la central: se cambia en minutos. Si está bien, se mide la troncal desde el ODF con el OTDR.
- **Caen a la vez cuatro cajas de cuatro puertos distintos, todas en la misma calle. ¿Qué pasó?**
  Respuesta: Probablemente se cortó el cable de distribución de esa calle, que lleva fibras de cajas de varios puertos: el árbol lógico no lo explica, el mapa físico sí.
- **¿Qué diferencia de urgencia hay entre potencia ausente y potencia baja?**
  Respuesta: La ausente es un corte: no hay servicio y se atiende de inmediato. La baja es una degradación: el servicio sigue y se puede atender con una visita programada, antes de que el cliente lo note.
- **La potencia de una ONT oscila cada día y toca −27 dBm por las tardes. ¿Qué falla sospechas?**
  Respuesta: Una curva sensible a la temperatura o al viento, por ejemplo en un cable aéreo o una acometida tirante.
- **¿Para qué sirven las fibras de reserva de un cable?**
  Respuesta: Para pasar el servicio a una fibra sana si una se daña dentro de un cable que sigue bien, sin abrir la calle.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son el MTBF y la disponibilidad de un servicio, y cómo se calcula la disponibilidad con el MTBF y el MTTR?
   Pista: busca «disponibilidad MTBF MTTR fórmula».
2. ¿Qué sistemas de aviso de excavaciones existen en tu país o en otros, y cómo funcionan?
   Pista: busca «call before you dig» o «sistema de aviso de excavaciones redes subterráneas».
3. ¿Cómo se protege una caja de empalme contra el agua, y qué significan los grados de protección IP como IP68?
   Pista: busca «grado de protección IP IEC 60529».
4. ¿Por qué los roedores muerden los cables de fibra y qué cubiertas se usan para evitarlo?
   Pista: busca «rodent protection fiber cable armor».
5. ¿Qué es una red PON con protección de tipo B o tipo C y cuándo se justifica una troncal duplicada?
   Pista: busca «PON protection type B type C G.984.1».

### Para saber más

- [Cuando se corta la fibra, capítulo 45 de Cómo funciona un telco](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html) · lectura
- [La planta en el mapa, capítulo 37 de Cómo funciona un telco](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html) · lectura
- [Vigilar la OLT: alarmas, potencias y estadísticas del puerto, en el curso OLT](https://aaramirez.github.io/olt/11-vigilar-la-olt.html) · lectura
- [FTTH y PON, guía de referencia de la FOA (inglés)](https://www.thefoa.org/tech/ref/appln/FTTH-PON.html) · referencia
- [Recomendación UIT-T L.310: mantenimiento de la fibra según la topología de la red de acceso (inglés)](https://www.itu.int/rec/T-REC-L.310) · norma
