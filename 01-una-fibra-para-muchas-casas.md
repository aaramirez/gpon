---
titulo: "Una fibra para muchas casas: la idea de la red óptica pasiva"
curso: "GPON: la red óptica pasiva"
posicion: "Capítulo 01 de 13"
url: https://aaramirez.github.io/gpon/01-una-fibra-para-muchas-casas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Una fibra para muchas casas: la idea de la red óptica pasiva

*El operador no tiende una fibra por cliente: tiende una y la reparte con pedazos de vidrio que no llevan electricidad. Este capítulo explica por qué esa idea hace rentable la fibra hasta la casa, qué complica y qué parte de la red es de este curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/01-una-fibra-para-muchas-casas.html.

En la oficina de ingeniería de Fibra Ejemplo hay un plano nuevo sobre la mesa: un barrio de 512 casas que todavía huele a cemento fresco. La gerencia comercial quiere vender fibra ahí en seis meses. La pregunta de finanzas es directa: «¿Cuántas fibras hay que tender desde la central y cuántos equipos hay que comprar?».

Una respuesta ingenua sería «512 fibras y 512 puertos, una por casa». La respuesta real es otra: **8 fibras y 8 puertos**. El resto lo hacen unos pequeños divisores de vidrio, sin enchufe, que reparten la luz por las calles. Este curso explica cómo es posible, qué cuesta y qué hay que cuidar para que funcione durante décadas.

Este capítulo dibuja el mapa: las tres piezas de la red, por qué compartir la fibra es la decisión que hace rentable el negocio, qué significa que la red sea «pasiva», qué parte de todo esto es de este curso y cuál de otros, y el barrio que vamos a construir de punta a punta.

## El mapa en un minuto: OLT, red de distribución y ONT

«Cómo funciona un telco» dedica dos capítulos a esta red: [La fibra y la red de distribución óptica](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html) (capítulo 17) y [La PON por dentro](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) (capítulo 18). Si no los leíste, este es el resumen.

La red que lleva fibra hasta la casa se llama **FTTH** (*Fiber To The Home*, fibra hasta el hogar). Casi toda la FTTH del mundo usa una **PON** (*Passive Optical Network*, red óptica pasiva): una red en la que una sola fibra que sale de la central se reparte entre muchas casas. Tiene tres piezas:

- **La OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que emite la luz hacia las casas y escucha la que vuelve. Cada OLT tiene tarjetas, y cada tarjeta tiene varios **puertos PON** (*PON ports*), las salidas de luz que alimentan, cada una, a un grupo de casas.
- **La ODN** (*Optical Distribution Network*, red de distribución óptica), todo lo que está entre la central y la casa: kilómetros de fibra, cajas en postes y fachadas, empalmes, conectores y **splitters** (divisores ópticos), unas piezas de vidrio que toman la luz de una fibra y la reparten en 2, 4, 8, 16, 32 o 64 fibras.
- **La ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo que el técnico instala en la casa, donde la luz se convierte en datos para el Wi-Fi, el teléfono y el decodificador. La norma también lo llama **ONU** (*Optical Network Unit*, unidad de red óptica), sobre todo cuando atiende a varios clientes; en la práctica, las dos palabras se usan casi como sinónimos.

Por la misma fibra viajan los dos sentidos a la vez, con dos «colores» de luz distintos: en **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits), la variante más instalada, la luz baja hacia las casas con una **longitud de onda** (*wavelength*) de 1490 nanómetros (nm) y sube hacia la central con una de 1310 nm. El capítulo 3 explica qué son esos números.

*Diagrama: **Dónde estamos.** De izquierda a derecha, la red de un operador FTTH. En la franja azul, la central, con la OLT y, más allá, el BNG y el resto de la red hasta Internet; en la franja del medio, la red de distribución óptica en la calle, con la fibra (línea naranja gruesa), un splitter en un armario y otro en cada caja; en la franja verde azulada, la casa, con su ONT. Los enchufes marcan los únicos lugares con electricidad: la central y la casa. El recuadro resaltado es lo que estudia este curso: la fibra, los splitters y el estándar que fija cómo viaja la luz. Lo atenuado tiene su propio curso.* ([ver el diagrama](https://aaramirez.github.io/gpon/01-una-fibra-para-muchas-casas.html#01-diagrama-1))

## Punto a punto frente a punto a multipunto: el costo de una fibra por casa

Hay dos formas de llevar fibra a las 512 casas del barrio.

La primera es la **red punto a punto** (*point-to-point*, P2P): una fibra exclusiva desde la central hasta cada casa, con su propio puerto en un equipo de la central. Cada cliente tiene su camino de luz para él solo. Es la forma más simple de entender y la que da más capacidad por cliente, pero se paga en todas partes:

- **Fibras.** Del nodo tienen que salir 512 fibras. Eso es un cable gordo, de los que se usan en las rutas principales de una ciudad, y ductos para meterlo.
- **Puertos.** Hacen falta 512 puertos en la central, cada uno con su láser y su receptor, su consumo de energía y su lugar en un bastidor.
- **Espacio y empalmes.** Cada una de esas fibras se empalma, se etiqueta y se documenta en cada caja por la que pasa.

La segunda es la **red punto a multipunto** (*point-to-multipoint*, P2MP), que es lo que hace una PON: una fibra sale de un puerto, viaja hasta el barrio y allí se reparte con splitters. Si cada puerto atiende a 64 casas, las 512 casas necesitan **8 puertos y 8 fibras** desde la central. El cable que sale del nodo puede tener 24 o 48 fibras, con reserva para crecer, en lugar de 512.

*Diagrama: **El mismo barrio, dos diseños.** Arriba, punto a punto: de la central salen tantas fibras como casas y cada una ocupa un puerto propio (se dibujan 10 líneas, pero son 512). Abajo, punto a multipunto: sale una fibra por cada 64 casas y se reparte en la calle con splitters. A la derecha, la cuenta para las 512 casas: fibras que salen de la central, puertos y kilómetros de fibra del tramo largo. Lo que cuesta compartir aparece en la última fila: la capacidad de un puerto se reparte entre las casas que cuelgan de él.* ([ver el diagrama](https://aaramirez.github.io/gpon/01-una-fibra-para-muchas-casas.html#01-diagrama-2))

¿Qué se pierde al compartir? **La capacidad de un puerto se reparte.** Un puerto GPON tiene unos 2,5 Gbps (gigabits por segundo) de bajada para todas las casas que cuelgan de él. Si las 64 casas descargaran a tope al mismo tiempo, a cada una le tocarían unos 39 Mbps (megabits por segundo). En la vida real eso casi nunca pasa: la gente no usa su conexión toda al mismo tiempo, y por eso un puerto GPON puede vender planes de 200 y hasta 500 Mbps a decenas de casas. El capítulo 10 hace esa cuenta con cuidado; aquí basta con la idea: **compartir es barato en fibra y en puertos, y se paga en capacidad compartida**.

La red punto a punto no desaparece. Los operadores la usan donde un cliente necesita capacidad garantizada y simétrica sin compartirla con nadie: una empresa grande, un centro de datos, una antena de telefonía móvil. Para el servicio residencial masivo, la PON gana casi siempre.

Mueve los números y mira cómo crece cada diseño.

> **Laboratorio interactivo: Punto a punto o compartida**
>
> Mueve el número de casas, la distancia de la central al barrio y cuántas casas comparten cada puerto. Mira cuántas fibras salen de la central, cuántos puertos hacen falta y cuántos kilómetros de fibra hay que tender en el tramo largo con cada diseño. Debajo, cuánta velocidad le tocaría a cada casa si todas usaran su conexión a la vez.
>
> Cuentas simplificadas: no incluyen fibras de reserva ni el cableado dentro del barrio, que es parecido en los dos diseños. Un puerto punto a punto de ejemplo da 1 Gbps; un puerto GPON, unos 2,5 Gbps de bajada para todas sus casas.
>
> Se usa en la página: https://aaramirez.github.io/gpon/01-una-fibra-para-muchas-casas.html#01-lab-1

## Pasiva quiere decir sin electricidad: lo que se ahorra y lo que se complica

La palabra «pasiva» del nombre tiene un sentido preciso: **entre la OLT y la ONT no hay ningún equipo que use electricidad**. El splitter no tiene circuitos, ni software, ni batería. Es un pequeño chip de vidrio que divide la luz por pura geometría, como una bifurcación en un tubo divide el agua. Lo opuesto sería una red **activa** (*active Ethernet*, Ethernet activo), con un **switch** (conmutador), un equipo con electricidad que reparte el tráfico, en un gabinete de la calle.

### Lo que se ahorra

- **Energía en la calle.** No hay nada que alimentar entre la central y la casa. Si se va la luz en el barrio, la red de la calle sigue igual; solo necesitan energía los dos extremos.
- **Baterías y climatización.** Un gabinete activo necesita baterías para los cortes de luz, ventilación para el calor y un medidor eléctrico. Una caja pasiva solo necesita estar cerrada.
- **Mantenimiento.** Lo que no tiene electrónica no se quema, no se reinicia, no necesita actualizaciones y no atrae ladrones de baterías. Una planta pasiva bien construida dura más de 25 años.
- **El futuro.** La misma fibra y los mismos splitters que hoy llevan GPON pueden llevar mañana **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits) u otras generaciones, porque cada una usa colores de luz distintos. Para crecer se cambian los equipos de las puntas, no la calle. El capítulo 10 lo muestra.

### Lo que se complica

- **Todo se comparte.** La capacidad de un puerto se reparte entre sus casas, como se vio en la sección anterior.
- **Cada división cuesta luz.** Un splitter no amplifica: si reparte la luz en 64, a cada casa le llega una parte pequeña, y esa luz tiene que alcanzar con margen. El cálculo de la luz es el corazón del diseño (capítulos 3 a 6).
- **La bajada llega a todos.** El splitter copia la misma luz a todas sus salidas, así que lo que la OLT manda para una casa llega también a sus vecinos. Hacen falta identificadores y **cifrado** (*encryption*) para que cada casa lea solo lo suyo (capítulo 7).
- **La subida se puede chocar.** Si dos casas encienden su láser a la vez, sus luces se suman en el splitter y la OLT no entiende a ninguna. Hace falta un sistema de turnos muy preciso (capítulos 8 y 9).
- **La calle es muda.** Un splitter roto o una fibra cortada no mandan ninguna alarma, porque no tienen con qué. Quien delata la falla es la OLT, cuando ve que varias ONT dejan de responder juntas, y después alguien tiene que salir a medir (parte 4).

> **En la práctica.** Para un área comercial o de finanzas, la palabra «pasiva» se traduce en dos números. El primero, a favor: el costo de operación de la calle es casi cero, porque no hay energía ni equipos que mantener. El segundo, a vigilar: el diseño inicial de la red decide cuántos clientes caben en cada puerto y a qué distancia, y cambiarlo después cuesta obra. Por eso los diseñadores calculan la luz de la casa más lejana antes de tender un metro.

## La analogía del salón de clases: el profesor habla a todos y los alumnos piden turno

> **Imagínalo así.** Piensa en un salón de clases con un profesor y sesenta y cuatro alumnos. Cuando el profesor dicta, su voz llega a todos a la vez; cada alumno solo anota lo que lleva su nombre («Pedro: tu tarea es la página 12») y deja pasar lo demás. Algunos mensajes van en clave, para que el compañero de al lado no pueda leer lo que no es suyo. Cuando los alumnos quieren hablar no pueden hacerlo todos juntos, porque nadie entendería nada: el profesor reparte turnos y anuncia en la pizarra quién habla y cuándo. Y como los del fondo están más lejos, el profesor sabe cuánto tarda en llegarle la voz de cada uno y les pide que empiecen un poco antes, para que todas las respuestas lleguen en orden.

La analogía resume casi todo el protocolo de una PON:

| En el salón | En la PON | Capítulo |
|---|---|---|
| El profesor | La OLT, en la central |  |
| Los alumnos | Las ONT, una en cada casa |  |
| El aire del salón | La fibra y los splitters, que copian la luz a todos | 3 a 6 |
| El dictado que llega a todos | La **bajada** (*downstream*): la OLT transmite y todas las ONT reciben | 7 |
| El nombre en cada mensaje | El identificador con que cada ONT reconoce lo suyo | 7 |
| Los mensajes en clave | El cifrado de la bajada | 7 |
| Los turnos de la pizarra | La **subida** (*upstream*) por turnos que la OLT anuncia en cada trama | 8 |
| Los del fondo empiezan antes | El **ranging** (medición de distancia) y el retardo de compensación | 9 |

*Diagrama: **Un ciclo de la PON, en pequeño.** Cuatro participantes: la OLT, el splitter de la calle y dos ONT, la de la casa 12 y la de la casa 40; el tiempo corre hacia abajo. En la bajada (① y ②), la OLT manda una trama con datos para las dos casas y el mapa de turnos; el splitter la copia a las dos, y cada ONT se queda con lo suyo. En la subida (③ a ⑤), cada ONT enciende su láser solo en su turno; el splitter junta las dos ráfagas en la fibra hacia la central y llegan una detrás de la otra, sin chocar. ⑥ Con la siguiente trama empieza otro ciclo. En GPON, cada ciclo dura 125 microsegundos: ocho mil por segundo.* ([ver el diagrama](https://aaramirez.github.io/gpon/01-una-fibra-para-muchas-casas.html#01-diagrama-3))

Hay un detalle de la analogía que conviene corregir desde ya: en el salón, el profesor reparte los turnos a ojo. En la PON, la OLT los calcula miles de veces por segundo según cuánto tiene cada ONT para enviar, y el ajuste de distancias tiene una precisión de nanosegundos. La idea es simple; la ejecución, no. La parte 3 del curso la recorre paso a paso.

## Quién es dueño de qué

Una PON es una red de tres piezas, y esta biblioteca tiene un curso para cada una. Para no repetir, cada tema tiene un solo dueño:

- **Este curso, «GPON»**, se queda con **la fibra y el estándar**: qué dicen las normas GPON y XGS-PON, la luz en la fibra, los splitters, la red de distribución de la central a la roseta, el presupuesto óptico, el protocolo vista desde la fibra (bajada, turnos, ranging, convivencia de generaciones) y la medición y reparación de la planta.
- **El curso [OLT](https://aaramirez.github.io/olt/temario.html)** se queda con el equipo de la central: sus tarjetas y puertos, los perfiles de velocidad, las VLAN, los canales de cada cliente y la configuración del reparto de turnos.
- **El curso [ONT](https://aaramirez.github.io/ont/temario.html)** se queda con el equipo de la casa: cómo se activa, cómo lo configura la OLT, su Wi-Fi y su diagnóstico.
- **El curso [BNG](https://aaramirez.github.io/bng/temario.html)** se queda con la sesión del cliente: el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que reconoce a cada cliente, le da su dirección y aplica su plan.
- Alrededor hay otros dueños: **[Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html)** para el servidor que configura el router de la casa a distancia, y **[NMS](https://aaramirez.github.io/nms/temario.html)** para las alarmas y el monitoreo de toda la red.

*Diagrama: **Quién es dueño de qué.** La cadena de la central a la casa, con cada tramo pintado según el curso que lo explica a fondo. En el centro, en naranja, lo de este curso: la fibra, los splitters, las cajas, el presupuesto de la luz y las reglas del estándar. A la izquierda, la OLT y, detrás, el BNG; a la derecha, la ONT. Arriba, los dos cursos que miran toda la red desde los sistemas: el de gestión remota de equipos y el NMS. Debajo de cada caja, dos ejemplos de lo que se aprende en ese curso.* ([ver el diagrama](https://aaramirez.github.io/gpon/01-una-fibra-para-muchas-casas.html#01-diagrama-4))

Fíjate en una frontera fina. El estándar GPON describe a la vez cómo viaja la luz y cómo se habla la OLT con la ONT. Este curso explica las reglas de esa conversación tal como se ven desde la fibra: por qué todos reciben, por qué se turnan, por qué se mide la distancia. Cómo se configuran esas reglas en un equipo concreto es del curso «OLT», y cómo las vive la ONT al encenderse, del curso «ONT». Cuando lleguemos a esos bordes, lo diremos en una línea y dejaremos el enlace.

Una forma de ver la frontera desde tu propia computadora: el camino de tus datos por Internet muestra los equipos que trabajan con direcciones IP, pero no la PON, que trabaja más abajo.

### Práctica (en la terminal): Busca la PON en el camino de tus datos (y no la encuentres)

Vas a listar los primeros saltos que dan tus datos hasta un sitio de Internet. Solo se lee: no cambia nada. Funciona mejor desde una casa con fibra; si estás en la red de una oficina o del celular, verás otro camino.

```
# Windows (PowerShell)
tracert -d -h 5 example.com

# macOS y Linux
traceroute -n -m 5 example.com
```

1. Mira el primer salto: suele ser una dirección como `192.168.1.1` o `192.168.0.1`. Es el router de tu casa, que muchas veces vive dentro de la misma caja que la ONT.
2. Mira el segundo y el tercer salto: ya son equipos del operador, normalmente su BNG o sus routers. Anota cuántos milisegundos tarda cada uno.
3. Cuenta cuántos equipos de la PON aparecen en la lista: el splitter de la calle, la caja del poste, la OLT.

**Qué observar:** entre tu router y el primer equipo del operador hay kilómetros de fibra, uno o dos splitters y una OLT, y ninguno aparece como salto. La PON trabaja por debajo de las direcciones IP: para tus datos es un cable largo e invisible. Por eso este curso no se aprende con comandos de red, sino mirando la luz, y por eso la sesión del cliente, que sí aparece aquí, es de otro curso. Algunos saltos pueden mostrar asteriscos (`*`): ese equipo no responde a la prueba, lo que es normal.

## El barrio de 512 casas que recorre el curso

Para que las ideas tengan dónde aterrizar, todo el curso sigue a un mismo operador, inventado: **Fibra Ejemplo**, un operador FTTH de la región con cien mil clientes. El mismo operador aparece en el curso de Gestión remota de equipos. Sus datos son ficticios, elegidos para que las cuentas sean fáciles.

El proyecto es el barrio **Las Acacias**, una urbanización nueva:

- **512 casas** en **32 manzanas** de 16 casas cada una.
- **La central** de Fibra Ejemplo está a unos **3 km** de la entrada del barrio. Por las vueltas de las calles, la casa más cercana queda a 3,2 km de fibra y la más lejana, al fondo del barrio, a 4,6 km.
- **8 puertos GPON** de una OLT de la central alimentan el barrio, cada uno para 64 casas. Cómo se reparten los splitters entre el armario de la entrada y las cajas de cada manzana es una decisión del capítulo 4.
- **Planes de ejemplo** de 200 y 500 Mbps. Al principio, pocas casas compran; la red se construye para todas.

*Diagrama: **El barrio Las Acacias.** A la izquierda, la central de Fibra Ejemplo, con la OLT y sus 8 puertos para el barrio. La fibra troncal recorre unos 3 km hasta un armario en la entrada; de ahí, cables más delgados recorren las calles hasta una caja en cada una de las 32 manzanas de 16 casas. La casa marcada con un círculo es la más lejana, a 4,6 km de fibra: la que manda en todos los cálculos de luz. Las distancias son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/gpon/01-una-fibra-para-muchas-casas.html#01-diagrama-5))

A lo largo del curso, Fibra Ejemplo recorre la vida completa de esa red:

1. **Parte 1, compartir una fibra:** decide que la red será una PON y elige el estándar (este capítulo y el siguiente).
2. **Parte 2, la planta:** entiende cómo se comporta la luz, elige los splitters, traza la red de la central a cada casa y calcula si la luz llega a la casa más lejana.
3. **Parte 3, el protocolo:** enciende el servicio y mira cómo 64 casas se turnan para hablar por la misma fibra, cómo la OLT compensa que unas estén más lejos que otras y cómo sumar XGS-PON cuando los planes crecen.
4. **Parte 4, medir y mantener:** meses después, un camión corta una fibra; el equipo de planta mide, lee una traza y encuentra la falla.

### Práctica (en el navegador): Cuenta las casas de un barrio real y haz la cuenta de las fibras

Abre [OpenStreetMap](https://www.openstreetmap.org/), el mapa libre y colaborativo, y busca un barrio de casas que conozcas. No necesitas registrarte.

1. Acércate hasta ver las manzanas y, si el mapa las tiene dibujadas, las casas. Elige un grupo de manzanas y cuenta (o estima) cuántas casas hay.
2. Mide la distancia de ese barrio a un punto que imagines como la central: haz clic derecho y elige «Indicaciones desde aquí» y luego, en el barrio, «Indicaciones hasta aquí», con el modo a pie.
3. Haz las dos cuentas: con punto a punto salen tantas fibras como casas; con una PON de 64 casas por puerto, divide las casas entre 64 y redondea hacia arriba. Multiplica cada número por la distancia para ver los kilómetros de fibra del tramo largo.

**Qué observar:** con pocas decenas de casas la diferencia ya es grande; con quinientas, la red punto a punto necesitaría cientos de fibras saliendo de la central, mientras que la PON se arregla con un cable de pocas fibras. Si el mapa no tiene las casas dibujadas, cuenta las manzanas y supón entre 10 y 20 casas por manzana: la proporción entre los dos diseños no cambia.

> **Un caso real.** Un operador FTTH de la región que salía del cable coaxial hizo, antes de construir, la misma comparación que este capítulo. La red punto a punto ganaba en capacidad por cliente, pero obligaba a tender cables de cientos de fibras por avenidas donde los ductos ya estaban llenos, y a llenar la central de puertos que tardarían años en tener cliente. Eligió una PON para los barrios residenciales y reservó la fibra punto a punto para las empresas y las antenas móviles que la pedían. La decisión que más le sirvió años después fue otra: dejar fibras libres en cada cable troncal. Cuando llegó el momento de crecer, no tuvo que abrir la calle.

La idea con la que cierra este capítulo es la que sostiene todo el curso: **compartir la fibra con divisores pasivos es lo que hace que la fibra hasta la casa sea rentable**; todo lo demás (la luz, los turnos, la medición) es el precio de esa decisión, y el curso enseña a pagarlo bien.

### Pruébate

- **¿Cuáles son las tres piezas de una PON y dónde está cada una?**
  Respuesta: La OLT, en la central; la ODN o red de distribución óptica (fibra, splitters, cajas, empalmes y conectores), en la calle; y la ONT, en la casa.
- **Con un puerto para cada 64 casas, ¿cuántos puertos y cuántas fibras desde la central necesita un barrio de 512 casas? ¿Y con punto a punto?**
  Respuesta: Con la PON, 8 puertos y 8 fibras; con punto a punto, 512 de cada uno.
- **¿Qué quiere decir que la red sea «pasiva»?**
  Respuesta: Que entre la OLT y la ONT no hay ningún equipo con electricidad: solo vidrio, cajas y conectores.
- **Nombra dos cosas que se ahorran y dos que se complican por ser pasiva.**
  Respuesta: Se ahorran la energía, las baterías y el mantenimiento de equipos en la calle, y la red sirve para generaciones futuras. Se complica que la capacidad se comparte, que cada división cuesta luz, que la bajada llega a todos, que la subida necesita turnos y que la calle no avisa cuando se rompe.
- **En la analogía del salón, ¿qué representa que los alumnos del fondo empiecen a hablar antes?**
  Respuesta: El ranging: la OLT mide la distancia de cada ONT y le asigna un retardo para que todas las respuestas lleguen en su turno.
- **¿Por qué el comando tracert no muestra la OLT ni los splitters?**
  Respuesta: Porque la PON trabaja por debajo de las direcciones IP: los splitters no tienen dirección, y para tus datos la PON es un tramo de cable; el primer equipo del operador que aparece suele ser el BNG o un router.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un gigabit por segundo y por qué las velocidades de red se miden en bits y no en bytes?
   Pista: busca «diferencia entre Mbps y MB/s».
2. ¿Qué es una red FTTB o FTTC y en qué se diferencia de FTTH?
   Pista: busca «FTTx fibra hasta el edificio fibra hasta el gabinete».
3. ¿Por qué las antenas de telefonía móvil 5G necesitan tanta fibra, y por qué muchas veces se conectan punto a punto?
   Pista: busca «fronthaul backhaul 5G fibra».
4. ¿Cuántas fibras puede llevar un cable de planta externa y cómo se distinguen por colores?
   Pista: busca «código de colores de fibras TIA-598».
5. ¿Qué es el costo por casa pasada y por qué los operadores lo usan para comparar proyectos?
   Pista: busca «cost per home passed FTTH».

### Para saber más

- [La fibra y la red de distribución óptica, capítulo 17 de Cómo funciona un telco](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html) · lectura
- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [Red óptica pasiva (Wikipedia)](https://es.wikipedia.org/wiki/Red_%C3%B3ptica_pasiva) · lectura
- [Panorama de las PON de la UIT-T (Comisión de Estudio 15, inglés)](https://www.itu.int/en/ITU-T/studygroups/2017-2020/15/Documents/flyers/Flyer_ITU-T_PON_Overview.pdf) · referencia
