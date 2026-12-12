# GPON: la red óptica pasiva

> Cómo una sola fibra llega a decenas de casas sin un solo equipo eléctrico en la calle: los estándares GPON y XGS-PON, la red de distribución óptica, los splitters, el presupuesto óptico, cómo se comparte la fibra por turnos y cómo se mide y se repara la planta.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/gpon/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/temario.html.

## Parte 1 · Compartir una fibra

Por qué una red pasiva y punto a multipunto, y qué estándares la definen.

### 01. Una fibra para muchas casas: la idea de la red óptica pasiva

Por qué el operador no tiende una fibra por cliente, qué significa que la red sea pasiva y qué parte de la PON es de este curso.

- El mapa en un minuto: OLT, red de distribución y ONT (resumen de «Cómo funciona un telco», capítulos 17 y 18)
- Punto a punto frente a punto a multipunto: el costo de una fibra por casa
- Pasiva quiere decir sin electricidad: lo que se ahorra y lo que se complica
- La analogía del salón de clases: el profesor habla a todos y los alumnos piden turno
- Quién es dueño de qué: la fibra y el estándar aquí, la OLT en «OLT», el equipo de la casa en «ONT» y la sesión del cliente en «BNG»
- El barrio de 512 casas que recorre el curso

**Laboratorios**

- Punto a punto o compartida: mueve el número de casas y la distancia, y mira cuántas fibras y cuántos puertos hacen falta con cada diseño

**Lo que te llevas:** Compartir la fibra con divisores pasivos es lo que hace que la fibra hasta la casa sea rentable.

### 02. GPON, XGS-PON y la familia PON: quién escribe las reglas

G.984, G.9807 y sus parientes: velocidades, colores de luz, división máxima y por qué una ONT de una variante no sirve en otra.

- La UIT-T y las recomendaciones G: por qué importa que la red siga un estándar
- GPON (G.984): 2,5 Gbps de bajada y 1,25 de subida compartidos
- XG-PON (G.987) y XGS-PON (G.9807): 10 Gbps, y simétrico
- NG-PON2, 25G-PON y 50G-PON (G.9804): lo que viene
- EPON y 10G-EPON, la familia del IEEE, en una línea
- Cada variante con su par de longitudes de onda
- Leer una hoja de datos sin perderse: velocidad, clase óptica y división

**Laboratorios**

- Comparador de variantes: elige dos estándares y mira lado a lado velocidad, longitudes de onda, división máxima, alcance y año
- ¿Funciona esta ONT aquí?: combina ONT y puertos de distintas variantes y mira cuáles se entienden

**Lo que te llevas:** El estándar fija la velocidad, los colores de luz y las reglas del turno; el fabricante solo puede elegir dentro de ellas.

## Parte 2 · La planta: la red de distribución óptica

La parte física de la red, de la central a la roseta, y el cálculo que dice si la luz llega.

### 03. La luz en la fibra: longitudes de onda, atenuación y curvas

Qué le pasa a la luz por cada kilómetro, por cada curva y por cada color, y por qué se usan unos colores y no otros.

- Monomodo G.652 y la fibra resistente a curvas G.657 (lo básico está en «Cómo funciona un telco», capítulo 17)
- La ventana de colores: 1310, 1490, 1550, 1270 y 1577 nm, y para qué es cada uno
- Atenuación por kilómetro: cuánto se pierde a 1310 y a 1550 nm
- Macrocurvas y microcurvas: la fibra doblada que roba luz
- El decibel sin miedo: por qué las pérdidas se suman y la potencia se mide en dBm
- Reflexiones y conectores en ángulo (APC)

**Laboratorios**

- El decibel en la mano: suma pérdidas en dB y mira en paralelo cuánta luz queda en milivatios
- Dobla la fibra: cambia el radio de una curva y mira cuánta luz se pierde en cada color

**Lo que te llevas:** En fibra todo se cuenta en decibeles: cada tramo, cada curva y cada conector restan, y las pérdidas se suman.

### 04. Splitters: repartir la luz sin electricidad

Cómo un pedazo de vidrio divide la luz en 2, 8 o 64 partes, cuánto cuesta cada división y cómo se ordenan en la calle.

- Qué hace un splitter: la analogía del prisma
- PLC y FBT: dos formas de fabricarlo
- La pérdida de cada división: 1:2 3,4 · 1:4 7,3 · 1:8 10,5 · 1:16 13,5 · 1:32 16,7 · 1:64 20,4 dB
- Centralizado o en cascada: 1:64 en un punto frente a 1:8 × 1:8
- Splitters desbalanceados: más luz para el tramo largo
- Cuántos clientes por puerto: la división y la ocupación esperada
- Dónde se instalan: armario, caja en el poste o sótano del edificio

**Laboratorios**

- Diseñador de splitters: arma la cascada para el barrio de 512 casas y mira la pérdida total y cuántos puertos de OLT usa
- Desbalanceado o parejo: reparte la luz entre una casa cercana y una lejana y mira cuál queda fuera de rango

**Lo que te llevas:** Cada vez que la luz se divide a la mitad se pierden unos 3 dB; la división se elige pensando en la casa más lejana.

### 05. De la central a la casa: ODF, troncal, distribución y acometida

El recorrido físico de la fibra, tramo por tramo, con los nombres que usan los técnicos y las cajas que se ven en la calle.

- El ODF: el repartidor de la central donde nace cada puerto
- Troncal, distribución y acometida: los tres tramos de la planta
- Armarios, cajas de empalme y cajas NAP en el poste o en la fachada
- La acometida y la roseta: el último metro dentro de la casa
- Conectores SC/APC, empalmes por fusión y mecánicos
- Etiquetar y documentar: la planta en el GIS (OZMap y similares, en «Cómo funciona un telco», capítulo 37)
- Aéreo o subterráneo: postes, ductos y su costo

**Laboratorios**

- Sigue la luz: haz clic en cada tramo, de la OLT a la roseta, y mira qué elemento hay, qué pérdida suma y quién lo instala
- Arma la caja NAP: conecta las acometidas a los puertos de una caja y mira qué pasa si una queda mal etiquetada

**Lo que te llevas:** Cada tramo de la planta tiene un nombre, una pérdida y un responsable; documentarlos es lo que permite encontrar una falla.

### 06. El presupuesto óptico: ¿llega la luz a la casa más lejana?

La cuenta que todo diseño tiene que pasar: la potencia que sale, las pérdidas del camino y el margen que queda.

- La analogía del tanque de agua: presión de salida, fugas en el camino y presión mínima en la llave
- Clases ópticas: B+ y C+, y el rango de una ONT GPON clase B+ de −8 a −27 dBm (UIT-T G.984.2)
- Sumar pérdidas: fibra, splitters, conectores y empalmes
- El margen de seguridad: envejecimiento, reparaciones futuras y temperatura
- Demasiada luz también es un problema: cuándo hace falta un atenuador
- Alcance: por qué 20 km es la cifra que se repite
- Calcular en el diseño y verificar en la instalación

**Laboratorios**

- Calculadora de presupuesto óptico: elige la clase de la OLT, los kilómetros, los splitters, los conectores y los empalmes, y mira la potencia que llega con su semáforo
- La casa más lejana: agrega empalmes de reparaciones futuras y mira en qué momento el cliente queda fuera de rango

**Lo que te llevas:** Potencia de salida menos pérdidas del camino tiene que quedar dentro del rango del receptor, con margen para el futuro.

## Parte 3 · El protocolo: cómo se turnan las casas

La bajada llega a todos y cada uno se queda con lo suyo; la subida se ordena por turnos medidos al microsegundo.

### 07. La bajada: todos reciben, cada uno lee lo suyo

La OLT envía la misma luz a todas las casas en tramas de 125 microsegundos, cifradas, y cada ONT se queda solo con lo que lleva su identificador.

- Difusión: la analogía del altavoz en el salón
- La trama de 125 microsegundos y lo que lleva dentro, sin entrar en los bits
- Identificadores: cómo sabe una ONT qué es suyo
- Cifrado AES: por qué el vecino no puede leer tu tráfico aunque le llegue la misma luz
- Cuánta capacidad hay para repartir: 2,5 Gbps entre todas las casas del puerto
- Los canales del cliente (GEM y T-CONT) se configuran en la OLT: están en «OLT»

**Laboratorios**

- Cada uno lo suyo: manda tráfico a tres ONT por la misma fibra y mira qué ve cada una con y sin cifrado

**Lo que te llevas:** En la bajada la fibra es un altavoz: todos oyen, y el identificador y el cifrado deciden quién entiende.

### 08. La subida por turnos (TDMA): hablar sin pisarse

Muchas casas comparten una sola fibra de subida; la OLT les da turnos tan cortos que nadie nota que espera.

- El problema: si dos ONT hablan a la vez, la luz se mezcla y se pierde todo
- Acceso múltiple por división de tiempo: turnos de microsegundos
- Ráfagas: la ONT enciende su láser solo en su turno
- El mapa de turnos que la OLT envía en cada trama
- Tiempos de guarda: el espacio entre un turno y el siguiente
- Quién decide cuánto turno le toca a cada uno (DBA) es configuración de la OLT: está en «OLT»

**Laboratorios**

- Turnos en la fibra: pon a hablar a cinco ONT con y sin turnos y mira las colisiones y el tráfico que llega
- La ONT que no se calla: deja un láser encendido fuera de su turno y mira cómo cae todo el puerto

**Lo que te llevas:** Una fibra compartida en la subida funciona porque nadie habla fuera de su turno; una sola ONT que lo hace tumba a todas.

### 09. Ranging: medir la distancia para que los turnos encajen

Una casa a 1 km y otra a 18 km no pueden hablar al mismo tiempo de la misma forma: la OLT mide a cada una y la hace esperar lo justo.

- Por qué importa la distancia: la luz tarda unos 5 microsegundos por kilómetro
- La analogía del coro: los que están lejos empiezan antes para que todos se oigan juntos
- Medir el ida y vuelta y calcular el retardo de ecualización
- Distancia máxima y distancia diferencial: la casa más cerca y la más lejos del mismo puerto
- Cuándo se repite la medición y qué pasa si cambia
- El ranging dentro de la activación de la ONT (estados, número de serie, LOID) está en «ONT»

**Laboratorios**

- Simulador de ranging: mueve tres ONT entre 1 y 20 km y mira cómo la OLT ajusta el retardo de cada una para que sus ráfagas lleguen alineadas
- Fuera de alcance: lleva una ONT más allá de la distancia diferencial y mira por qué no logra entrar

**Lo que te llevas:** La OLT compensa la distancia de cada casa para que todas lleguen a tiempo, como si estuvieran a la misma distancia.

### 10. GPON y XGS-PON en la misma fibra: capacidad y migración

Cuánto le toca a cada cliente, cuándo se queda corto un puerto GPON y cómo se suma XGS-PON sin tocar la fibra ni los splitters.

- Capacidad compartida y sobresuscripción: por qué no todos usan su plan a la vez
- El salto de planes de 200 a 500 Mbps y lo que le hace a un puerto GPON
- Colores distintos en la misma fibra: el combinador de coexistencia
- Agregar XGS-PON sin tocar la planta: qué cambia en la central y en la casa
- Qué clientes migrar primero
- Las tarjetas y puertos combo de la OLT están en «OLT»

**Laboratorios**

- Capacidad del puerto: mueve el número de clientes, la mezcla de planes de 200 y 500 Mbps y la hora del día, y mira cuándo un puerto GPON se satura y cuándo hace falta XGS-PON
- Coexistencia: agrega XGS-PON a un puerto existente y mira qué longitudes de onda viajan por la fibra y qué ONT recibe cada una

**Lo que te llevas:** La fibra y los splitters duran décadas; lo que se cambia para crecer son los colores de luz y los equipos de las puntas.

## Parte 4 · Medir y mantener la planta

La planta se degrada, se rompe y se ensucia: medir bien y leer el patrón de las fallas ahorra horas de camión.

### 11. Medir la potencia: medidor, inspección y limpieza

Las herramientas del técnico de planta y el hábito que más fallas evita: inspeccionar y limpiar cada conector.

- El medidor de potencia y el medidor PON que mide sin cortar el servicio
- Dónde medir: salida de la OLT, caja NAP y roseta
- El localizador visual (luz roja) para fibras cortas
- El conector sucio: la falla más común y la más barata de evitar
- Inspeccionar con microscopio y limpiar antes de conectar
- Certificar una instalación: la medición que queda registrada

**Laboratorios**

- Mide en tres puntos: lleva el medidor a la OLT, a la caja y a la roseta, y encuentra el tramo donde se pierde la luz
- ¿Limpio o sucio?: mira imágenes de conectores al microscopio, decide si se pueden usar y mira la pérdida que agrega cada uno

**Lo que te llevas:** Inspeccionar, limpiar y después conectar: la mitad de las fallas de luz se evitan antes de que existan.

### 12. El OTDR: el radar de la fibra

Un equipo que manda pulsos de luz y escucha el eco para dibujar la fibra entera y decir a cuántos metros está el problema.

- La analogía del eco en una cueva: gritar y medir cuánto tarda en volver
- Leer una traza: la pendiente de la fibra, los escalones de los empalmes y los picos de los conectores
- El final de la fibra y el corte: cómo se ven
- Medir a través de un splitter: lo que el OTDR ve y lo que no
- De metros en la traza a un punto en el mapa
- Monitoreo permanente de la fibra desde la central

**Laboratorios**

- Lee la traza: identifica en una traza de ejemplo cada empalme, conector y el corte, y ubícalo en el mapa del barrio
- Provoca la falla: agrega una curva, un empalme malo o un corte y mira cómo cambia la traza

**Lo que te llevas:** El OTDR convierte una fibra invisible en un dibujo con distancias: dice dónde cavar.

### 13. Fallas de planta: leer el patrón y mandar al técnico correcto

Una casa sin luz, una caja entera caída o medio barrio: cada patrón apunta a un tramo distinto de la planta.

- Las fallas típicas: corte, conector sucio, curva, splitter dañado, agua en la caja y acometida arrancada
- El patrón dice el tramo: una ONT, todas las de una caja o todas las del puerto
- Potencia baja frente a potencia ausente: degradación o corte
- Del síntoma al despacho: qué técnico y con qué herramienta
- Mantenimiento preventivo: recorridos, cajas cerradas y fibras de reserva
- Las alarmas y el monitoreo de toda la red están en «NMS»; el proceso completo de un corte de fibra, en «Cómo funciona un telco», capítulo 45

**Laboratorios**

- ¿Dónde está la falla?: mira en el mapa qué ONT del barrio cayeron y con qué potencia estaban, y marca el tramo dañado antes de mandar el camión
- Preventivo o correctivo: mueve el presupuesto de mantenimiento y mira cuántas fallas y cuántas horas de servicio caído hay en un año

**Lo que te llevas:** Antes de despachar, mirar el patrón: cuántas casas cayeron y cuáles dice qué tramo revisar.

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

---

# GPON, XGS-PON y la familia PON: quién escribe las reglas

*«Somos GPON», «ya tenemos XGS-PON»: detrás de cada sigla hay una norma pública que fija la velocidad, los colores de luz y cuántas casas caben en un puerto. Este capítulo enseña a leerlas, y a no comprar una ONT que no sirve.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/02-los-estandares.html.

En Fibra Ejemplo hay una reunión para el barrio Las Acacias. Compras trae dos cotizaciones de **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo que el técnico instala en cada casa: una dice «GPON clase B+», la otra «XGS-PON N1», y la segunda es bastante más cara. Ventas quiere saber si con la barata se pueden vender planes de 500 Mbps. Finanzas pregunta si en cinco años habrá que tirar todo. Y alguien de atención cuenta que el mes pasado un cliente compró por su cuenta una ONT «de fibra» en una tienda en línea y no hubo forma de hacerla funcionar.

Las cuatro preguntas tienen la misma respuesta de fondo: **la PON** (*Passive Optical Network*, red óptica pasiva), la red que reparte una fibra entre muchas casas, **no es un invento de cada fabricante, sino una familia de normas públicas**. Cada sigla nombra una norma que fija la velocidad, los colores de luz, la distancia y la cantidad de casas por puerto. Quien sabe leerlas sabe qué está comprando, qué puede vender y qué va a poder sumar después sin abrir la calle.

## La UIT-T y las recomendaciones G: por qué importa que la red siga un estándar

La mayoría de las normas PON las escribe la **UIT** (Unión Internacional de Telecomunicaciones, *International Telecommunication Union*, ITU), el organismo de las Naciones Unidas para las telecomunicaciones. Dentro de ella, el sector que escribe normas técnicas es la **UIT-T** (*ITU Telecommunication Standardization Sector*, sector de normalización de las telecomunicaciones). Sus normas se llaman **recomendaciones** (*Recommendations*): nadie está obligado por ley a cumplirlas, pero un equipo que no las sigue no se entiende con los demás, así que en la práctica son obligatorias.

Las recomendaciones se ordenan por series con una letra. La **serie G** trata de los sistemas y medios de transmisión, y ahí viven casi todas las normas de fibra: la fibra misma (G.652, G.657, capítulo 3), los componentes (G.671, que incluye los **splitters**, los divisores ópticos que reparten la luz) y todas las PON (G.984, G.987, G.9807, G.989, G.9804). Las escribe la **Comisión de Estudio 15** (*Study Group 15*), que se ocupa de las redes de transporte y de acceso, y dentro de ella un grupo dedicado a los sistemas ópticos de acceso.

Una norma PON no es un solo documento sino una familia de partes numeradas. GPON, por ejemplo, es la serie G.984:

- **G.984.1**, las características generales: para qué sirve, velocidades, distancias y división.
- **G.984.2**, la **capa física** (*physical layer*), que la norma llama PMD (*Physical Media Dependent*, dependiente del medio físico): colores de luz, potencias, sensibilidad de los receptores y clases ópticas.
- **G.984.3**, la **capa de convergencia de transmisión** (*transmission convergence layer*, TC): cómo se arman las tramas, los turnos, la medición de distancia y el cifrado.
- La gestión de la ONT desde la **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo de la central), que nació como G.984.4 y hoy vive en la **G.988**, una norma común para todas las PON de la UIT-T (es del curso [ONT](https://aaramirez.github.io/ont/temario.html)).

### Cómo nace una recomendación

Las recomendaciones no las escribe un funcionario: las escriben, por consenso, los miembros de la UIT-T, que son gobiernos, operadores, fabricantes y universidades. Un operador con un problema (más velocidad, más alcance) lo lleva a la comisión, los fabricantes presentan propuestas técnicas, se discute en reuniones durante uno o varios años y, cuando hay acuerdo, el texto se aprueba y se publica. Después siguen las **enmiendas** (*amendments*) y correcciones: una norma instalada en millones de casas sigue viva y se va ajustando.

*Diagrama: **Cómo nace una recomendación PON.** Cinco participantes: los operadores, los fabricantes, el grupo de expertos de la Comisión de Estudio 15, la comisión en pleno y la secretaría de la UIT-T; el tiempo corre hacia abajo, a lo largo de años. En la propuesta (① y ②), los operadores piden una capacidad nueva y los fabricantes presentan soluciones técnicas. En la redacción (③ y ④), el grupo arma un borrador, lo discute reunión tras reunión y lo devuelve corregido. En la aprobación (⑤ y ⑥), la comisión da su acuerdo y la secretaría abre un período de comentarios. En la publicación (⑦), la recomendación queda disponible para descargar gratis; años después llegan las enmiendas (⑧). A la derecha, cuánto suele durar cada fase.* ([ver el diagrama](https://aaramirez.github.io/gpon/02-los-estandares.html#02-diagrama-2))

¿Por qué le importa todo esto a un operador?

- **Para comprar a más de un fabricante.** Si la OLT y la ONT siguen la misma norma, el operador puede comprar ONT de varias marcas y negociar precios. Sin norma, quedaría atado a un solo proveedor.
- **Para que la calle sirva décadas.** Las normas nuevas se escriben respetando la fibra y los splitters de las anteriores. Por eso XGS-PON y 50G-PON caben en la misma red que GPON (capítulo 10).
- **Para que todos hablen el mismo idioma.** Cuando un técnico dice «clase B+» o «1490 nm», cualquier fabricante del mundo entiende lo mismo.

### Práctica (en el navegador): Recorre la familia PON en el sitio de la UIT

La UIT publica sus recomendaciones en línea y deja descargar gratis las que están en vigor. Abre la página de la [G.984.2](https://www.itu.int/rec/T-REC-G.984.2), la capa física de GPON, y después la de la [G.9804.3](https://www.itu.int/rec/T-REC-G.9804.3), la capa física de 50G-PON.

1. En cada página, mira la lista de versiones: cuáles están «en vigor» (*In force*) y cuáles quedaron «reemplazadas» (*Superseded*). La fecha va entre paréntesis como mes y año: (08/19) es agosto de 2019.
2. Cuenta cuántas enmiendas (*Amendment*) tiene cada una y anota la fecha de la primera versión.
3. Abre el resumen (*Summary*) de la versión en vigor de la G.9804.3 y busca las velocidades de bajada y de subida y los colores de luz.

**Qué observar:** la capa física de GPON nació en 2003 y siguió recibiendo enmiendas más de quince años después, porque los operadores le fueron pidiendo clases ópticas nuevas. En la G.9804.3 vas a encontrar números como los de este capítulo: unos 50 Gbps (gigabits por segundo) de bajada y una banda de bajada alrededor de 1342 nanómetros (nm), la unidad con que se nombran los colores de luz. Si la página de la UIT cambió de diseño, busca el número de la recomendación en su buscador: los números no cambian.

## GPON (G.984): 2,5 Gbps de bajada y 1,25 de subida compartidos

**GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits) es la norma G.984 de la UIT-T. Su primera parte se aprobó en 2003, y en la década siguiente se volvió la PON más instalada de América Latina y Europa. Es la que Fibra Ejemplo tiene en casi toda su red. Sus números clave:

- **Velocidad**: 2,48832 Gbps de bajada y 1,24416 Gbps de subida. Se redondean a 2,5 y 1,25. Esa capacidad es **por puerto**, compartida por todas las casas que cuelgan de él, y de ella hay que restar lo que ocupan los encabezados y los turnos: lo útil queda cerca de 2,3 Gbps de bajada.
- **Colores**: bajada con luz de **1490 nm** (de 1480 a 1500) y subida con luz de **1310 nm** (dentro de una banda que va de 1260 a 1360). El capítulo 3 explica por qué esos.
- **División**: hasta **1:64** con los equipos comunes; el protocolo admite hasta 1:128 casas por puerto, pero la luz casi nunca alcanza para tanto.
- **Alcance**: **20 km** de fibra entre la OLT y la ONT más lejana, con clases ópticas comunes, y como mucho 20 km de diferencia entre la casa más cercana y la más lejana del mismo puerto (capítulo 9).
- **Clases ópticas**: la norma define «clases» que dicen cuánta pérdida de luz tolera el enlace. Las dos más usadas son la **B+**, de 13 a 28 dB, y la **C+**, de 17 a 32 dB. El capítulo 6 las usa para el cálculo; aquí basta con saber que C+ alcanza más lejos o más división, a cambio de ópticas más caras.

Que la bajada sea el doble de la subida no es un descuido: cuando se escribió, los hogares descargaban mucho más de lo que subían. Para los planes de 200 y 500 Mbps de Fibra Ejemplo, GPON alcanza con holgura. Para los planes de 1 Gbps y más, y para quien sube mucho (teletrabajo con video, cámaras, juegos), se queda corto. Ahí entra la generación siguiente.

## XG-PON (G.987) y XGS-PON (G.9807): 10 Gbps, y simétrico

La UIT-T escribió el sucesor de GPON en dos pasos.

**XG-PON** (*10-Gigabit-capable PON*, PON con capacidad de 10 gigabits), norma G.987, aprobada en 2010. Cuadruplicó la bajada a 9,95328 Gbps (unos **10 Gbps**) y duplicó la subida a 2,48832 Gbps (unos **2,5 Gbps**). Seguía siendo asimétrica y se instaló poco: los láseres de 10 Gbps eran caros y los clientes todavía no pedían tanto.

**XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica con capacidad de 10 gigabits), norma G.9807.1, aprobada en 2016. La «S» es de **simétrica**: **10 Gbps de bajada y 10 de subida**. Llegó cuando los componentes ya se habían abaratado y los clientes empezaban a subir video, y se convirtió en la segunda generación de verdad. Es la que se oye en las campañas de «10 gigas» y la que Fibra Ejemplo evalúa para Las Acacias.

Las dos comparten colores: bajada en **1577 nm** (de 1575 a 1581) y subida en **1270 nm** (de 1260 a 1280). Como esos colores son distintos de los de GPON, las dos generaciones pueden viajar por la misma fibra y los mismos splitters al mismo tiempo; el capítulo 10 cuenta cómo. Y como XG-PON y XGS-PON usan los mismos colores, muchos puertos XGS-PON atienden también ONT XG-PON, turnándolas en la subida a su velocidad.

Sus clases ópticas tienen otros nombres, **N1, N2, E1 y E2**, con márgenes de luz parecidos a los de GPON. La división sigue siendo de 1:64 en la práctica (el protocolo admite hasta 1:256) y el alcance típico, 20 km.

> **En la práctica.** «Somos XGS-PON» quiere decir que el puerto de esa zona tiene 10 Gbps simétricos para compartir, cuatro veces más que GPON en bajada y ocho veces más en subida. No quiere decir que cada cliente navegue a 10 Gbps: un puerto XGS-PON también se comparte entre decenas de casas. La ventaja real es que un puerto aguanta muchos más planes altos antes de llenarse, y que el cliente puede subir tan rápido como baja.

## NG-PON2, 25G-PON y 50G-PON (G.9804): lo que viene

Cada generación PON multiplica la velocidad por cuatro o cinco, más o menos cada diez años. Las siguientes ya están escritas:

- **NG-PON2** (*Next-Generation PON 2*, PON de nueva generación 2), norma G.989, completa en 2015. Cambió la idea: en vez de un color para bajar y otro para subir, usa **de 4 a 8 pares de colores** en la misma fibra, cada par con hasta 10 Gbps. A esa mezcla de turnos y colores se le llama **TWDM** (*Time and Wavelength Division Multiplexing*, multiplexación por división de tiempo y de longitud de onda). La ONT tiene un **láser sintonizable** (*tunable laser*), capaz de cambiar de color para mudarse de un par a otro. Esos láseres la hicieron cara, y se usó sobre todo para empresas y antenas móviles.
- **25G-PON**: 25 Gbps de bajada y 10 o 25 de subida. No nació en la UIT-T sino en un **acuerdo de fabricantes y operadores** (*Multi-Source Agreement*, MSA), el 25GS-PON MSA, formado en 2020 para tener algo listo antes de que existiera la norma siguiente. Baja en 1358 nm y sube en 1270 o 1300 nm.
- **50G-PON**, norma **G.9804** de la UIT-T; su capa física (G.9804.3) se aprobó en 2021. Unos **50 Gbps de bajada** (49,7664) y 12,5, 25 o 50 de subida. Baja en una banda angosta alrededor de **1342 nm** (de 1340 a 1344) y sube en una de dos opciones: alrededor de **1270 nm**, para convivir con GPON, o alrededor de **1300 nm**, para convivir con XGS-PON.

La regla que se repite en las tres es la que más le importa a un operador: **cada generación nueva respeta la planta de las anteriores** (la fibra G.652, los splitters de hasta 1:64, los 20 km de alcance) y busca colores que no choquen con los que ya están en uso. La calle de Las Acacias, construida hoy para GPON, podrá llevar 50G-PON en quince años sin abrir una zanja.

*Diagrama: **La familia PON en el tiempo.** Dos carriles horizontales, con los años de 1998 a 2022 abajo. En el de arriba, la familia de la UIT-T: BPON (1998), GPON (2003), XG-PON (2010), NG-PON2 (2015), XGS-PON (2016) y 50G-PON (2021). En el de abajo, la familia del IEEE: EPON (2004), 10G-EPON (2009) y 25G/50G-EPON (2020). Entre los dos, el acuerdo de la industria 25GS-PON (2020). El tamaño de cada caja crece con su velocidad de bajada. Las fechas son las de aprobación de la primera versión de cada norma; en la red, cada una llega años después.* ([ver el diagrama](https://aaramirez.github.io/gpon/02-los-estandares.html#02-diagrama-1))

## EPON y 10G-EPON, la familia del IEEE, en una línea

La otra familia la escribe el **IEEE** (*Institute of Electrical and Electronics Engineers*, Instituto de Ingenieros Eléctricos y Electrónicos), el mismo que escribe **Ethernet**: **EPON** (*Ethernet PON*, PON Ethernet; IEEE 802.3ah, 2004, 1 Gbps simétrico, muy popular en Asia), **10G-EPON** (IEEE 802.3av, 2009) y **25G/50G-EPON** (IEEE 802.3ca, 2020) llevan tramas Ethernet de punta a punta y **no son compatibles con la familia de la UIT-T**: una ONT EPON no funciona en un puerto GPON, aunque los dos usen 1490 y 1310 nm, porque arman las tramas y reparten los turnos de otra manera. Este curso sigue la familia de la UIT-T, que es la que domina en la región.

## Cada variante con su par de longitudes de onda

Si hay que retener una sola tabla de este capítulo, es esta. Cada variante tiene su par de colores: uno para bajar y otro para subir. Los números son los centros de cada banda, en nanómetros:

| Variante | Norma | Año | Bajada (Gbps) | Subida (Gbps) | Color de bajada | Color de subida |
|---|---|---|---|---|---|---|
| EPON | IEEE 802.3ah | 2004 | 1 | 1 | 1490 | 1310 |
| GPON | UIT-T G.984 | 2003 | 2,5 | 1,25 | 1490 | 1310 |
| 10G-EPON | IEEE 802.3av | 2009 | 10 | 10 o 1 | 1577 | 1270 (o 1310) |
| XG-PON | UIT-T G.987 | 2010 | 10 | 2,5 | 1577 | 1270 |
| XGS-PON | UIT-T G.9807.1 | 2016 | 10 | 10 | 1577 | 1270 |
| NG-PON2 | UIT-T G.989 | 2015 | 4 a 8 × 10 | 4 a 8 × 10 | 1596 a 1603 | 1524 a 1544 |
| 25GS-PON | acuerdo MSA | 2020 | 25 | 10 o 25 | 1358 | 1270 o 1300 |
| 50G-PON | UIT-T G.9804 | 2021 | 50 | 12,5, 25 o 50 | 1342 | 1270 o 1300 |

Dos lecturas rápidas. La primera: **las variantes que comparten colores no pueden viajar juntas por la misma fibra**, salvo que la norma las haya pensado para turnarse (XG-PON y XGS-PON). GPON y EPON usan los mismos colores, así que no conviven. La segunda: **las variantes con colores distintos sí pueden convivir**, separadas por filtros. Por eso GPON (1490/1310) y XGS-PON (1577/1270) son la pareja más común en los operadores que están migrando.

Para que la convivencia sea posible desde el primer día, la UIT-T reservó en la norma **G.984.5** unas bandas «de mejora» (*enhancement bands*) para generaciones futuras, y pide que las ONT GPON lleven un filtro que bloquee los colores que no son suyos. También angostó la subida de GPON: además de la banda original de 1260 a 1360 nm, definió una **banda reducida** de 1290 a 1330 nm, que deja libre el tramo de 1260 a 1280 para la subida de XGS-PON. La mayoría de las ONT GPON actuales ya suben en esa banda reducida. Una de esas bandas, alrededor de 1550 nm, la usan algunos operadores para llevar televisión en la misma fibra.

*Diagrama: **Los colores de la familia PON.** Una regla de longitudes de onda de 1260 a 1620 nm, de izquierda a derecha. Cada variante ocupa sus bandas: en naranja, las de bajada; en verde, las de subida. Arriba, GPON (1490 y 1310, con su subida en la banda reducida y, punteada, la banda original) y XGS-PON (1577 y 1270), la pareja más común. En el medio, 50G-PON (1342, con subida en 1270 o 1300) y NG-PON2 (1596 a 1603 y 1524 a 1544). Abajo, la banda de 1550 nm que algunos usan para televisión. Donde dos bandas se superponen, esas variantes no pueden compartir la fibra.* ([ver el diagrama](https://aaramirez.github.io/gpon/02-los-estandares.html#02-diagrama-4))

Ahora compáralas tú. Fíjate en qué pares de colores se pisan.

> **Laboratorio interactivo: Comparador de variantes**
>
> Elige dos variantes y míralas lado a lado: velocidad de bajada y de subida, colores de luz, división máxima, alcance y año. En la regla de colores verás si sus bandas se pisan o si pueden viajar juntas por la misma fibra.
>
> Colores en nanómetros (nm), como bandas. La división y el alcance son los habituales en la red; entre paréntesis, lo que admite el protocolo. Los valores salen de las normas públicas de la UIT-T, del IEEE y del acuerdo 25GS-PON.
>
> Se usa en la página: https://aaramirez.github.io/gpon/02-los-estandares.html#02-lab-1

*Diagrama: **Cuánta capacidad tiene un puerto de cada variante.** Barras horizontales, una pareja por variante: la de arriba es la bajada y la de abajo, la subida, en Gbps. De GPON a 50G-PON la bajada crece veinte veces; la subida, todavía más, porque las generaciones nuevas son simétricas. Debajo, la misma capacidad repartida entre las 64 casas de un puerto si todas descargaran a la vez: unos 39 Mbps en GPON, unos 156 en XGS-PON y unos 780 en 50G-PON.* ([ver el diagrama](https://aaramirez.github.io/gpon/02-los-estandares.html#02-diagrama-3))

## Leer una hoja de datos sin perderse: velocidad, clase óptica y división

Compras recibe hojas de datos (*datasheets*) de OLT, de ONT y de los pequeños **módulos ópticos** (*optical transceivers*) que se enchufan en cada puerto de la OLT, del tamaño de un encendedor y con el láser y el receptor adentro, en un formato llamado **SFP** (*Small Form-factor Pluggable*, enchufable de formato pequeño). Están en inglés y llenas de números, pero para decidir casi siempre bastan seis renglones:

1. **La norma** (*compliant with*): «ITU-T G.984.2» dice que es GPON; «G.9807.1», XGS-PON. Es lo primero que se mira, porque decide con qué se entiende.
2. **Las velocidades** (*bit rate*): en un módulo de OLT GPON, 2,488 Gbps de transmisión y 1,244 de recepción. En el de una ONT, al revés.
3. **Los colores** (*wavelength*): el transmisor de la OLT GPON en 1490 nm y su receptor en 1310 nm; el de la ONT, al revés.
4. **La potencia de salida** (*launched power*, potencia emitida): cuánta luz pone el láser en la fibra, en **dBm**, una unidad de potencia que el capítulo 3 explica. Por ejemplo, de +1,5 a +5 dBm.
5. **La sensibilidad y la sobrecarga** (*sensitivity*, *overload*): la luz mínima y la máxima con que el receptor funciona bien. Para una ONT GPON clase B+, de −27 a −8 dBm.
6. **La clase óptica** (*class*): B+, C+ o una superior. Resume los dos renglones anteriores en una sola etiqueta: cuánta pérdida tolera el enlace completo.

La **división** casi nunca aparece en la hoja de un módulo: sale de la clase. Con más tolerancia a la pérdida (C+ en lugar de B+), el mismo puerto puede alimentar un splitter más grande o una casa más lejana. El capítulo 6 hace esa cuenta para Las Acacias.

*Diagrama: **Una hoja de datos, renglón por renglón.** A la izquierda, la hoja de datos de un módulo GPON de OLT de ejemplo, inventado, con sus renglones en inglés. A la derecha, seis notas que señalan lo que hay que mirar: la norma, las velocidades, los colores, la potencia de salida, la sensibilidad y la sobrecarga del receptor, y la clase óptica. En gris, renglones que para comprar se pueden saltar, como el consumo o la temperatura.* ([ver el diagrama](https://aaramirez.github.io/gpon/02-los-estandares.html#02-diagrama-5))

### Práctica (en el navegador): Lee una hoja de datos real

Abre la [hoja de datos pública de un módulo GPON de OLT](https://img-en.fs.com//file/datasheet/gsfp-43-20b-datasheet.pdf) de un fabricante del mercado (FS, uno entre muchos; se usa solo como ejemplo público). Es un PDF en inglés que se abre en el navegador.

1. En la primera página, busca la línea *Compliant with*: ¿qué norma cumple y para qué clases?
2. En la tabla *Optical Characteristics*, anota la longitud de onda del transmisor (*TX Central Wavelength*) y la del receptor (*Receive Wavelength*).
3. Anota la potencia emitida (*Mean Launched Power*) para la clase B+ y para la C+, y la sensibilidad del receptor (*Sensitivity*) para las mismas clases.
4. Resta: potencia mínima emitida menos sensibilidad. Ese número es cuánta pérdida aguanta el enlace hacia ese receptor.

**Qué observar:** el transmisor está en 1490 nm y el receptor en 1310 nm, como dice la norma GPON para la OLT. La clase C+ emite más luz que la B+ (de +3 a +7 dBm contra +1,5 a +5) y su receptor oye luz más débil; por eso tolera más pérdida. La hoja de una ONT GPON tendría los colores al revés. Fíjate también en que el mismo módulo se ofrece para varias clases: la clase no es una tecnología distinta, sino una garantía de cuánta luz pone y cuánta necesita.

### ¿Funciona esta ONT aquí?

Volvamos al cliente que compró su propia ONT «de fibra» en una tienda en línea. La OLT de su zona tiene puertos GPON; la ONT que compró era EPON. Por fuera se ven iguales: la misma caja, el mismo conector verde, incluso los mismos colores de luz. Por dentro hablan idiomas distintos, y la OLT nunca la va a reconocer.

La compatibilidad tiene dos niveles:

1. **La luz y las tramas.** La ONT tiene que transmitir y recibir en los colores del puerto y armar las tramas con la misma norma. Una ONT GPON no funciona en un puerto XGS-PON, ni al revés: otro color, otra velocidad, otra norma. Una ONT EPON no funciona en un puerto GPON aunque use los mismos colores.
2. **La configuración.** Aunque la luz y las tramas coincidan, la OLT tiene que poder configurar la ONT. Con equipos de marcas distintas, eso a veces queda a medias. Es un tema del curso [ONT](https://aaramirez.github.io/ont/temario.html), donde se explica la interfaz de gestión que usan.

Hay una excepción útil: los **puertos combo** (*combo PON*), que traen en el mismo módulo un láser GPON y uno XGS-PON con su combinador. A un puerto combo se le pueden conectar ONT de las dos generaciones a la vez. Cómo se configuran es del curso [OLT](https://aaramirez.github.io/olt/temario.html); por qué funcionan, del capítulo 10.

> **Laboratorio interactivo: ¿Funciona esta ONT aquí?**
>
> Elige una ONT y un puerto de OLT de distintas variantes y mira si se entienden: si coinciden los colores, si coincide la norma y qué pasaría en la instalación. Marca «ONT de otra marca que la OLT» para ver el segundo nivel de compatibilidad. La tabla de abajo resume todas las combinaciones.
>
> La tabla resume todas las combinaciones con ONT y OLT de la misma marca: ✓ funciona, ✗ no. Un puerto combo lleva en el mismo módulo un láser GPON y uno XGS-PON con su combinador. Los puertos 10G-EPON suelen ser de doble velocidad y atienden también ONT EPON.
>
> Se usa en la página: https://aaramirez.github.io/gpon/02-los-estandares.html#02-lab-2

> **Un caso real.** Un operador FTTH de la región compraba sus ONT por precio, y en una licitación ganó un modelo que la hoja de datos describía como «compatible con GPON». Llegaron los primeros miles, y en la central de pruebas funcionaban; en la calle, una parte no pasaba de «no autorizada». La hoja decía GPON, pero la ONT venía con una configuración que solo entendía bien la OLT de su misma marca. La solución fue doble: pedir al fabricante una versión de firmware certificada contra las OLT del operador y agregar a cada licitación una prueba de compatibilidad con los equipos reales antes de comprar. La lección: la norma garantiza que la luz y las tramas se entiendan; la configuración hay que probarla.

La idea con la que cierra este capítulo es la regla que ordena todo lo que sigue: **el estándar fija la velocidad, los colores de luz y las reglas del turno; el fabricante solo puede elegir dentro de ellas**. Por eso una ONT de una variante no sirve en otra, y por eso la calle de hoy sirve para las generaciones de mañana.

### Pruébate

- **¿Qué organismo escribe las normas GPON y XGS-PON, y en qué serie de recomendaciones están?**
  Respuesta: La UIT-T, el sector de normalización de la Unión Internacional de Telecomunicaciones, en la serie G (G.984 para GPON, G.9807.1 para XGS-PON), a cargo de la Comisión de Estudio 15.
- **¿Qué velocidades tiene un puerto GPON y uno XGS-PON?**
  Respuesta: GPON, unos 2,5 Gbps de bajada y 1,25 de subida; XGS-PON, unos 10 Gbps en cada sentido. En los dos casos es capacidad compartida entre las casas del puerto.
- **¿Por qué GPON y XGS-PON pueden viajar por la misma fibra y GPON y EPON no?**
  Respuesta: Porque GPON (1490/1310 nm) y XGS-PON (1577/1270 nm) usan colores distintos que se separan con filtros, mientras que GPON y EPON usan los mismos colores.
- **Una ONT XGS-PON llega a una casa conectada a un puerto GPON. ¿Funciona?**
  Respuesta: No: transmite y recibe en otros colores y a otra velocidad. Hace falta un puerto XGS-PON o un puerto combo.
- **En una hoja de datos de un módulo de OLT GPON, ¿en qué longitud de onda transmite y en cuál recibe?**
  Respuesta: Transmite en 1490 nm (bajada) y recibe en 1310 nm (subida).
- **¿Qué dice la clase óptica de un equipo?**
  Respuesta: Cuánta pérdida de luz tolera el enlace completo, según la luz que pone el transmisor y la mínima que necesita el receptor. En GPON, B+ tolera hasta 28 dB y C+, hasta 32.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué la velocidad de GPON es 2,48832 Gbps y no un número redondo?
   Pista: busca «STM-16 SDH 2488,32 Mbit/s».
2. ¿Qué es un MSA en la industria de los componentes ópticos, y qué otros MSA conoces además del de 25GS-PON?
   Pista: busca «multi-source agreement SFP».
3. ¿Cómo vota un país en la UIT y quién representa al tuyo?
   Pista: busca «miembros de la UIT-T» y el nombre del regulador de telecomunicaciones de tu país.
4. ¿Cómo se sintoniza un láser para que cambie de color, como en las ONT de NG-PON2?
   Pista: busca «tunable laser DBR thermal tuning».
5. ¿Qué es el programa de certificación de interoperabilidad del Broadband Forum para ONT GPON y XGS-PON?
   Pista: busca «Broadband Forum BBF.247».

### Para saber más

- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [Panorama de las PON de la UIT-T (Comisión de Estudio 15, inglés)](https://www.itu.int/en/ITU-T/studygroups/2017-2020/15/Documents/flyers/Flyer_ITU-T_PON_Overview.pdf) · referencia
- [Recomendación UIT-T G.984.1: GPON, características generales](https://www.itu.int/rec/T-REC-G.984.1) · norma
- [Recomendación UIT-T G.9807.1: XGS-PON](https://www.itu.int/rec/T-REC-G.9807.1) · norma
- [G.9804, las PON de mayor velocidad: hoja de resumen de la UIT-T (inglés)](https://www.itu.int/en/ITU-T/studygroups/2017-2020/15/Documents/flyers/Flyer_ITU-T_G.9804.pdf) · referencia
- [IEEE 802.3ca, el grupo de 25G y 50G-EPON (inglés)](https://www.ieee802.org/3/ca/) · referencia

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

---

# De la central a la casa: ODF, troncal, distribución y acometida

*Entre el puerto de la OLT y la ONT de una casa de Las Acacias hay 4,6 kilómetros de vidrio, cuatro conectores, ocho empalmes y dos splitters. Este capítulo recorre ese camino tramo por tramo, con los nombres que usan los técnicos, las cajas que se ven en la calle y quién responde por cada una.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/05-de-la-central-a-la-casa.html.

El diseño de Las Acacias ya tiene números. El capítulo 4 decidió cómo repartir la luz: un **splitter** (divisor óptico) de 1:8 en un armario a la entrada del barrio y otro de 1:8 en la caja de la calle, una cascada de 1:8 × 1:8 que da 64 casas por puerto. Cada manzana tiene una caja con lugar para dos de esos splitters, uno para cada mitad de la manzana. Ahora hay que construirlo. El jefe de obra de Fibra Ejemplo despliega el plano sobre el capó de la camioneta y reparte el trabajo: una cuadrilla tiende el cable grueso desde la central, otra cuelga las cajas en los postes, y los instaladores llegarán después, casa por casa, a medida que ventas consiga clientes.

Para que esas cuadrillas, el diseñador y el centro de operaciones hablen el mismo idioma, cada pedazo del camino tiene un nombre. Este capítulo los recorre en el orden en que viaja la luz: el repartidor de la central, los tres tramos de cable, las cajas de la calle, el último metro dentro de la casa y las uniones entre una fibra y otra. Al final, cómo se documenta todo y cuánto cuesta colgarlo o enterrarlo.

*Diagrama: **El camino de la luz en Las Acacias.** De izquierda a derecha, sobre las franjas de la central (azul), la calle y la casa (verde azulada): el puerto de la OLT y su cordón hasta el ODF; el cable troncal de 3 km hasta el armario de la entrada, con su splitter 1:8; el cable de distribución por las calles hasta la caja NAP de una manzana, con sus dos splitters 1:8; la acometida hasta la roseta de la casa, y el cordón corto hasta la ONT. Debajo de cada tramo, su largo para la casa más lejana del barrio y cuándo se construye: una vez para toda la zona, calle por calle o el día de la instalación.* ([ver el diagrama](https://aaramirez.github.io/gpon/05-de-la-central-a-la-casa.html#05-diagrama-1))

## El ODF: el repartidor de la central donde nace cada puerto

El viaje empieza en la central, en la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo que emite la luz hacia las casas. Cada **puerto PON** (*PON port*; PON es *Passive Optical Network*, red óptica pasiva) de la OLT es una salida de luz que alimentará a 64 casas. Pero el puerto no se conecta directo al cable de la calle. En medio hay un mueble que parece aburrido y es de los más importantes de la central: el **ODF** (*Optical Distribution Frame*, repartidor óptico de distribución).

> **Imagínalo así.** Piensa en el tablero de una vieja central telefónica de las películas, donde una operadora unía dos líneas enchufando un cable entre dos agujeros. El ODF es eso para la fibra. De un lado llegan, una por agujero, las fibras de los cables de la calle; del otro, los puertos de los equipos. Un **cordón** (*patch cord*), un tramo corto de fibra con un conector en cada punta, une un puerto con una fibra de la calle. Si mañana hay que alimentar el barrio desde otro puerto, no se toca la calle: se cambia el cordón de agujero.

Por dentro, el ODF tiene dos lados:

- **El lado de la planta.** Los cables que entran desde la calle se abren dentro del ODF y cada una de sus fibras se **empalma** (se suelda, más abajo) a un **pigtail** (rabillo), un trozo corto de fibra que termina en un conector. Ese conector queda fijo en un **adaptador** (*adapter*) del panel frontal, en una posición numerada: bandeja 3, posición 12.
- **El lado de los equipos.** Desde ese adaptador, un cordón sube por la escalerilla hasta el puerto de la OLT.

Esa doble cara es la que da flexibilidad. El cable de la calle se empalma una sola vez y no se vuelve a tocar en años; lo que cambia, los cordones, se cambia con las manos. Por eso ningún operador conecta la OLT directo a la planta: cada cambio obligaría a abrir un cable y volver a empalmar.

*Diagrama: **El ODF por dentro.** A la izquierda, la OLT con sus puertos PON; a la derecha, el cable troncal que llega de la calle. En el medio, el ODF: el cable se abre en una bandeja de empalmes, cada fibra se suelda a un pigtail y su conector queda en un adaptador numerado del panel. Un cordón une cada puerto de la OLT con su posición del ODF. Las fibras del cable que no tienen puerto quedan libres en el panel, como reserva: para conectar una nueva basta con un cordón. Abajo, la etiqueta de una posición, que dice a qué puerto, a qué cable y a qué fibra corresponde.* ([ver el diagrama](https://aaramirez.github.io/gpon/05-de-la-central-a-la-casa.html#05-diagrama-2))

En Las Acacias, el cable troncal trae 24 fibras. Ocho se usan desde el primer día, una por puerto; las otras dieciséis quedan en el ODF como **fibras de reserva** (*spare fibers*), empalmadas y listas. Si un día se rompe una fibra dentro del cable, o si el barrio crece, alguien en la central mueve un cordón y el servicio vuelve sin salir a la calle. Es la lección del caso real del capítulo 1: la fibra libre en el troncal es la más barata que se compra.

## Troncal, distribución y acometida: los tres tramos de la planta

Del ODF para afuera empieza la **planta externa** (*outside plant*, OSP), todo lo que está en la calle. Toda la red de distribución óptica, la **ODN** (*Optical Distribution Network*, red de distribución óptica), se divide en tres tramos, cada uno con su cable y su lógica de negocio.

| Tramo | Nombre en inglés | De dónde a dónde | El cable | En Las Acacias |
|---|---|---|---|---|
| Troncal o alimentación | *feeder* | Del ODF al primer splitter | Grueso: de 24 a cientos de fibras | 3 km, 24 fibras, de la central al armario |
| Distribución | *distribution* | Del primer splitter a las cajas de la calle | Mediano: de 12 a 48 fibras | Hasta 1,45 km por las calles del barrio |
| Acometida | *drop* | De la caja a la casa | Delgado: 1 o 2 fibras | De 20 a 150 m |

**El troncal** se construye una vez y para muchos años. Lleva pocas fibras por casa, porque cada fibra que sale de la central se va a dividir. Es el tramo más largo y el más caro por metro, y también el más delicado: un corte en el troncal deja sin servicio a todas las casas de todos los puertos que pasan por él. Por eso los operadores grandes lo diseñan en **anillo** (*ring*) o con dos rutas, y por eso siempre lleva fibras de reserva.

**La distribución** se construye calle por calle, cuando se abre una zona a la venta. Sale del armario con una fibra por cada caja que alimenta (en Las Acacias, ocho fibras por cada fibra del troncal: dos por manzana, cuatro manzanas por puerto) y pasa frente a las casas. A menudo es un solo cable que recorre una calle entera y del que se **sangran** (*mid-span access*) las fibras para cada caja, sin cortar las demás.

**La acometida** se construye el día de la instalación, solo cuando alguien compra. Es un cable fino, a veces plano, con una o dos fibras, que va de un puerto de la caja de la manzana hasta la pared de la casa. Como tiene que doblar esquinas, entrar por un tubo y rodear marcos de puertas, se fabrica con fibra **G.657**, la fibra resistente a curvas que presentó el capítulo 3.

Que los tramos se construyan en momentos distintos no es un detalle técnico: es el modelo de negocio. El troncal y la distribución se pagan antes de tener clientes; son lo que se llama el costo por **casa pasada** (*home passed*), la casa frente a la cual ya pasa la fibra. La acometida y la ONT se pagan solo con un contrato firmado, y son el costo por **casa conectada** (*home connected*).

## Armarios, cajas de empalme y cajas NAP en el poste o en la fachada

En la calle, la fibra se esconde en cajas. Desde la vereda se ven parecidas, pero cada una hace un trabajo distinto.

### La caja de empalme

Un carrete de cable de fibra trae unos pocos kilómetros. Si el troncal es más largo, o si hay que sacar una rama hacia otro lado, dos cables se unen fibra por fibra dentro de una **caja de empalme** (*splice closure*), que en la región también se llama **mufa** o **manga**. Es un cilindro o una caja hermética, colgada del cable aéreo o metida en una cámara bajo la vereda, con bandejas donde descansan los empalmes. No tiene puertos ni splitters, y nadie la abre salvo para una reparación. Tiene que aguantar años de sol, lluvia y, en las cámaras, agua estancada.

### El armario

El **armario** (*cabinet*), que algunos llaman gabinete o **FDH** (*Fiber Distribution Hub*, concentrador de distribución de fibra), es un mueble de metal o de plástico, del tamaño de un refrigerador chico, sobre la vereda o en un poste. Adentro, las fibras del troncal entran a los **splitters de primera etapa** y sus salidas se conectan con cordones a las fibras de distribución. En Las Acacias, el armario de la entrada tiene ocho splitters de 1:8, uno por puerto, y 64 fibras de distribución que salen hacia las 32 manzanas, dos por manzana.

Igual que el ODF, el armario se arma con conectores en los puntos que pueden cambiar: la entrada de cada splitter se empalma a su fibra del troncal, pero cada salida llega a un adaptador, y un cordón la une con la fibra de distribución. Si una manzana necesita pasar de un puerto a otro, el técnico cambia un cordón dentro del armario.

### La caja NAP

La caja que se ve en el poste de cada manzana es la **caja NAP** (*Network Access Point*, punto de acceso a la red), que según el país también se llama **CTO** (caja terminal óptica) o caja de distribución. Es la pieza más cercana al cliente. Adentro tiene el **splitter de segunda etapa** y afuera, una fila de puertos con adaptadores, cada uno con su tapa, listos para que el instalador enchufe una acometida **sin abrir la caja**.

En Las Acacias cada caja NAP tiene lugar para dos splitters de 1:8, cada uno alimentado por su propia fibra de distribución, y 16 puertos, uno por casa de la manzana: los puertos 1 a 8 cuelgan del primer splitter y los 9 a 16, del segundo. El segundo splitter se instala recién cuando la manzana pasa de ocho clientes. La entrada de cada splitter se empalma a la fibra de distribución en la fábrica o en la obra, y la caja se cierra. Desde ese día, el instalador solo usa los puertos de afuera.

Hay cajas NAP de 8, 16 y hasta 32 puertos; para poste, para fachada, para el sótano de un edificio y para enterrar en una cámara. Algunas traen el splitter adentro y otras solo puertos, cuando el diseño usa un único splitter de 1:64 en el armario y lleva una fibra por casa hasta la caja: es la red **centralizada** que comparó el capítulo 4.

*Diagrama: **Tres cajas de la calle, por dentro.** A la izquierda, la caja de empalme: entra un cable y sale otro, y en medio solo hay bandejas con empalmes; no tiene puertos. En el centro, el armario de la entrada del barrio: entra el troncal, sus fibras pasan por los splitters 1:8 y salen con cordones a los cables de distribución. A la derecha, la caja NAP de una manzana: entran dos fibras de distribución, cada una se divide en un splitter 1:8 y salen por 16 puertos con tapa, a los que se enchufan las acometidas. Debajo de cada caja, quién la abre y cada cuánto.* ([ver el diagrama](https://aaramirez.github.io/gpon/05-de-la-central-a-la-casa.html#05-diagrama-3))

## La acometida y la roseta: el último metro dentro de la casa

El día de la instalación llega el técnico con un rollo de acometida. Su recorrido es siempre el mismo:

1. **Elige un puerto libre en la caja NAP** de la manzana, el que le asignó el sistema al vender (más abajo), y enchufa una punta de la acometida.
2. **Tiende la acometida** por el poste, colgada de un **herraje** (*drop clamp*) que la sujeta sin apretar la fibra, hasta la fachada; o por un ducto si la casa tiene entrada subterránea.
3. **Entra a la casa** por un orificio o un tubo, rodeando marcos y zócalos.
4. **Termina la acometida en la roseta** (*optical wall outlet*), una cajita de pared donde la fibra de la calle se une a un conector. Muchas acometidas vienen con sus conectores ya puestos de fábrica, para no empalmar en la casa; otras se terminan en el lugar.
5. **Conecta la ONT** a la roseta con un cordón corto. La **ONT** (*Optical Network Terminal*, terminal de red óptica) es la caja donde la luz se vuelve datos; su instalación y su activación son del curso [ONT](https://aaramirez.github.io/ont/temario.html).
6. **Mide la luz** que llega a la roseta y la registra (capítulo 11).

La roseta parece un adorno, pero protege la parte más frágil de la red. La acometida queda fija y protegida dentro de la pared, y lo que el cliente mueve, desconecta o pisa es el cordón entre la roseta y la ONT, que se cambia en un minuto. Una ONT colgando directo de la acometida es una reparación esperando a ocurrir: un tirón y la fibra se corta dentro de la pared.

El último metro es también donde más se pierde luz por descuido. Una acometida aplastada por una grapa, una curva cerrada detrás de un mueble o un conector que el cliente desenchufó y dejó sin tapa son fallas clásicas de casa conectada. El capítulo 13 las ordena por patrón.

## Conectores SC/APC, empalmes por fusión y mecánicos

En el camino de Las Acacias, la luz de la casa más lejana cruza cuatro conectores y ocho empalmes. Son las dos formas de unir dos fibras, y cada una tiene su lugar.

### Los conectores

Un **conector** (*connector*) es una punta de fibra pulida dentro de una pieza de cerámica, la **férula** (*ferrule*), que se enfrenta a otra igual dentro de un adaptador. Se puede enchufar y desenchufar miles de veces. Pierde, según su calidad y su limpieza, entre 0,2 y 0,5 **dB** (decibeles, la unidad con que se cuenta la luz perdida, que explicó el capítulo 3); el diseño de este curso cuenta 0,4 dB por conector, para tener margen.

En las redes PON domina el **SC/APC**. Las letras dicen dos cosas:

- **SC** (*Subscriber Connector*, conector de abonado) es la forma del cuerpo: cuadrado, de unos 9 mm de lado, que encaja a presión con un clic. Otros cuerpos comunes son el **LC** (*Lucent Connector*), más pequeño, que se usa en los módulos de los equipos, y en algunas acometidas los conectores reforzados para exterior.
- **APC** (*Angled Physical Contact*, contacto físico en ángulo) es el pulido de la punta: inclinada 8 grados. Su color es **verde**.

¿Por qué el ángulo? Toda unión refleja un poco de luz hacia atrás. Con una punta plana, ese reflejo vuelve por la misma fibra hacia el láser y lo perturba, y en las redes que llevan televisión por un tercer color de luz (el de 1550 nm del capítulo 2) arruina la imagen. Con la punta inclinada, el reflejo sale en ángulo y se escapa por el revestimiento: la **reflectancia** (*reflectance*), la luz que vuelve, queda por debajo de −60 dB, contra unos −50 dB del pulido plano **UPC** (*Ultra Physical Contact*, contacto físico ultrapulido), de color **azul**.

La regla práctica que se aprende el primer día: **verde con verde y azul con azul**. Un conector APC enchufado en un adaptador UPC deja un espacio de aire entre las dos puntas inclinadas, y se pierden varios decibeles de golpe. En la central es común encontrar los dos colores, porque algunos equipos de transporte usan UPC; en la PON, todo es verde.

### Los empalmes

Un **empalme** (*splice*) une dos fibras de forma permanente. Hay dos maneras de hacerlo:

- **Empalme por fusión** (*fusion splice*). La **empalmadora** (*fusion splicer*), una máquina del tamaño de una caja de zapatos, alinea las dos puntas con cámaras y motores y las suelda con un arco eléctrico. Queda una unión casi perfecta: entre 0,02 y 0,1 dB, y el diseño cuenta 0,1 dB. Es el empalme de la planta: el ODF, las cajas de empalme, el armario y la entrada de las cajas NAP.
- **Empalme mecánico** (*mechanical splice*). Una pieza de plástico con un canal donde las dos puntas, cortadas con cuidado, se enfrentan y se sujetan con un gel que deja pasar la luz. No necesita máquina, pero pierde más, entre 0,1 y 0,5 dB, y envejece peor. Se usa en acometidas y en reparaciones de urgencia.

Antes de empalmar, cada punta se pela, se limpia y se corta con una **cortadora de precisión** (*cleaver*) que deja la cara perfectamente plana. Un corte malo es la causa más común de un empalme que pierde demasiado: la máquina avisa con su estimación de pérdida, y un buen empalmador repite el empalme si no le gusta el número.

*Diagrama: **Cuatro formas de unir dos fibras.** Cuatro columnas. Primero, dos conectores: el SC/APC verde, con la punta inclinada 8 grados y el reflejo que se escapa hacia el costado, y el SC/UPC azul, con la punta plana y el reflejo que vuelve por la fibra. Después, dos empalmes: el de fusión, con las dos fibras soldadas en una, y el mecánico, con las dos puntas enfrentadas en un canal con gel. Debajo de cada uno, cuánta luz pierde, cuánta refleja, si se puede desconectar y dónde se usa. Abajo, una advertencia: un conector verde en un adaptador azul deja un espacio de aire y pierde varios decibeles.* ([ver el diagrama](https://aaramirez.github.io/gpon/05-de-la-central-a-la-casa.html#05-diagrama-4))

Ahora recorre tú el camino completo, tramo por tramo, y mira qué suma cada uno.

> **Laboratorio interactivo: Sigue la luz**
>
> Haz clic en cada tramo del camino, desde el puerto de la OLT hasta la roseta de la casa más lejana de Las Acacias. Para cada uno verás qué elemento hay, cuánta pérdida suma, cuánta lleva acumulada la luz y quién lo instala. Usa los botones de avance para recorrerlo en orden y mira qué tramo es el que más luz se come.
>
> Valores de diseño de este curso: fibra 0,25 dB/km en la bajada (1490 nm), conector 0,4 dB, empalme por fusión 0,1 dB, splitters 1:8 de 10,5 dB en el armario y en la caja. La OLT emite +3 dBm. Es la casa más lejana de Las Acacias, a 4,6 km.
>
> Se usa en la página: https://aaramirez.github.io/gpon/05-de-la-central-a-la-casa.html#05-lab-1

### Práctica (en el navegador): Busca armarios y centrales de telecomunicaciones en un mapa abierto

En OpenStreetMap, el mapa libre y colaborativo, los voluntarios dibujan también armarios de calle, centrales telefónicas y cables. Con **Overpass Turbo**, una página pública que hace consultas sobre ese mapa, vas a buscarlos en tu ciudad. No necesitas registrarte y no tocas ninguna red: solo lees un mapa público.

1. Abre [overpass-turbo.eu](https://overpass-turbo.eu/) y mueve el mapa hasta un barrio de tu ciudad (o del centro de una ciudad grande si en la tuya hay pocos datos).
2. Borra el texto de la izquierda y pega esta consulta:

```
[out:json][timeout:25];
(
  nwr["man_made"="street_cabinet"]["utility"="telecom"]({{bbox}});
  nwr["telecom"]({{bbox}});
);
out center;
```

3. Aprieta «Ejecutar» (*Run*). Haz clic en los puntos que aparezcan y mira sus etiquetas: `telecom=exchange` es una central; `telecom=connection_point` es un punto de conexión, como un armario o una caja; `telecom:medium` dice si es cobre o fibra.
4. Si estás en la calle, busca uno de esos armarios en persona y mira si tiene una placa con un código: es su nombre en el inventario del operador.

**Qué observar:** las centrales suelen estar bien mapeadas, pero los armarios y cajas aparecen solo donde algún voluntario los cargó, y casi nunca las cajas NAP de los postes. El mapa público es una muestra; el inventario completo de la planta, con cada caja, cada puerto y cada fibra, vive en el sistema del operador (última sección). Si tu zona no tiene datos, prueba en el centro de París o de Madrid, donde los voluntarios mapearon muchos armarios.

## Etiquetar y documentar: la planta en el GIS

Una planta sin documentar es un laberinto de vidrio. Cuando llama un cliente sin servicio, nadie puede abrir la calle para ver por dónde va su fibra: hay que saberlo de antemano. Por eso cada pieza tiene un nombre y vive en un sistema.

**En la calle, etiquetas.** Cada cable lleva cada cierto trecho una placa con su código; cada caja tiene su nombre pintado o grabado (por ejemplo, `LA-ARM01` para el armario y `LA-NAP12` para la caja de la manzana 12); cada puerto de una caja NAP lleva su número, y cada acometida, una etiqueta en las dos puntas con la caja, el puerto y la dirección del cliente. Dentro de cada cable, las fibras se distinguen por un **código de colores** estándar, así que «la fibra azul del tubo naranja» identifica una fibra exacta entre cientos.

**En la oficina, el GIS.** La planta se dibuja en un **GIS** (*Geographic Information System*, sistema de información geográfica), un mapa digital donde cada poste, ducto, cable, caja, splitter y puerto es un objeto con sus datos, y donde está registrado qué fibra se empalma con cuál en cada caja. Con eso, el sistema puede **trazar el camino óptico** de cualquier cliente, del puerto de la OLT a la roseta, y responder lo que más le importa al negocio: si hay un puerto libre cerca de una dirección que quiere comprar, y qué clientes caen si se corta un cable. En el mercado hay herramientas dedicadas a esto, como OZMap, y también GIS de uso general adaptados a la fibra; «Cómo funciona un telco» lo cuenta a fondo en [La planta en el mapa](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html) (capítulo 37). Aquí importa la idea: **lo que no está en el GIS, para la empresa no existe**.

El momento delicado es la instalación, porque es cuando la calle y el sistema pueden separarse. El flujo que lo evita es siempre el mismo.

*Diagrama: **De la venta al registro: cómo una acometida entra al GIS.** Cuatro participantes: ventas, el GIS de planta, el técnico de instalación y la caja NAP de la manzana; el tiempo corre hacia abajo. En la venta (① y ②), ventas consulta si hay un puerto libre cerca de la dirección y el GIS responde con una caja y un puerto. En la reserva (③), el GIS marca ese puerto como reservado y lo agrega a la orden de trabajo. En la instalación (④ a ⑥), el técnico enchufa la acometida en el puerto reservado, la etiqueta y mide la luz en la roseta. En el cierre (⑦ y ⑧), el técnico confirma en el sistema el puerto que usó de verdad y la potencia medida, y el GIS pasa el puerto de reservado a ocupado. A la derecha, qué se rompe si se salta cada fase.* ([ver el diagrama](https://aaramirez.github.io/gpon/05-de-la-central-a-la-casa.html#05-diagrama-5))

Si el técnico enchufa en otro puerto «porque el reservado estaba duro» y no lo informa, el sistema dice una cosa y la calle otra. Ese error no se nota el día de la instalación. Se nota meses después, cuando otro técnico va a dar de baja a un cliente, desconecta el puerto que dice el sistema y deja sin servicio a otro. Pruébalo.

> **Laboratorio interactivo: Arma la caja NAP**
>
> Conecta las acometidas de los clientes de la manzana 12 a los puertos de su caja NAP: elige una casa y después un puerto. El registro del GIS se llena solo. Después activa «el técnico se equivoca» para la próxima conexión, sigue conectando y pide la baja de un cliente: mira qué puerto desconecta el técnico que llega meses después y quién se queda sin servicio.
>
> 1) Elige una casa cliente. 2) Haz clic en el puerto de la caja donde el técnico enchufa su acometida.
>
> Se usa en la página: https://aaramirez.github.io/gpon/05-de-la-central-a-la-casa.html#05-lab-2

### Práctica (en el navegador): Mira la infraestructura de telecomunicaciones en el mapa

**OpenInfraMap** dibuja sobre OpenStreetMap la infraestructura que los voluntarios cargaron: líneas eléctricas, ductos y también cables y centrales de telecomunicaciones. Es público y no pide registro.

1. Abre [openinframap.org](https://openinframap.org/) y, en el selector de capas de la esquina, deja encendida la de telecomunicaciones (*Telecoms*) y apaga las demás.
2. Acércate a tu ciudad y a una ciudad grande de otro país. Haz clic en una línea o en un punto para ver sus etiquetas.
3. Compara lo que ves con lo que tendría que estar: en cada barrio con fibra hasta la casa hay al menos un armario y una caja por manzana.

**Qué observar:** aparecen sobre todo los cables largos, entre ciudades o submarinos, y las centrales; la planta de acceso, la de este capítulo, casi no aparece. No es un descuido: es la información más detallada y más cambiante de un operador, y la que más vale. Por eso vive en su GIS, con cada puerto y cada fibra, y no en un mapa público. Los datos dependen de los voluntarios de cada lugar.

## Aéreo o subterráneo: postes, ductos y su costo

Queda una decisión que pesa en el presupuesto más que cualquier otra: por dónde va el cable.

**La red aérea** (*aerial*) cuelga de postes, casi siempre los de la empresa eléctrica o de telefonía, que se alquilan por poste y por año. El cable se sostiene con herrajes o se ata a un **cable mensajero** (*messenger wire*), un alambre de acero que soporta el peso, o se usa un cable **autosoportado** (*ADSS*, *All-Dielectric Self-Supporting*, totalmente dieléctrico y autosoportado), que no lleva metal y no conduce electricidad. Es rápida de construir: una cuadrilla tiende cientos de metros por día. Sus contras: la exponen el viento, los árboles, los camiones altos y los incendios; depende del permiso del dueño del poste; y en muchas ciudades las normas municipales la están limitando por el desorden visual.

**La red subterránea** (*underground*) va en **ductos** (*ducts*), tubos de plástico enterrados, con **cámaras** (*handholes* o *manholes*), registros bajo la vereda donde se tira el cable y se guardan las cajas de empalme. Está protegida del clima y de los accidentes y dura más. Pero la mayor parte de su costo es **obra civil** (*civil works*): romper la vereda, cavar, enterrar, rellenar y reparar el pavimento, con permisos municipales y cortes de tránsito. Por metro, puede costar varias veces más que la aérea, y tarda mucho más.

Entre los dos hay técnicas intermedias. El **microzanjado** (*microtrenching*) abre en el pavimento una ranura de pocos centímetros de ancho, mete un microducto y la sella; es más barato y rápido que una zanja, aunque no sirve en cualquier suelo. Y en muchas ciudades se reusan ductos existentes, de telefonía o de otros operadores, que se alquilan.

*Diagrama: **Aéreo o subterráneo, lado a lado.** A la izquierda, una calle con postes: el cable cuelga entre poste y poste con sus herrajes, y la caja NAP está en un poste. A la derecha, la misma calle con la vereda en corte: el ducto enterrado, una cámara con su caja de empalme y la caja NAP en la fachada. Debajo, una tabla con cinco renglones: costo por metro, velocidad de construcción, exposición a accidentes, permisos y vida útil. El costo se muestra como proporción, no en dinero: depende de cada ciudad.* ([ver el diagrama](https://aaramirez.github.io/gpon/05-de-la-central-a-la-casa.html#05-diagrama-6))

En Las Acacias, Fibra Ejemplo tuvo suerte: el barrio es nuevo, y la constructora dejó ductos bajo las veredas antes de pavimentar. El troncal llega en aéreo por los postes de la avenida, entra al armario y, dentro del barrio, la distribución va por los ductos. Las cajas NAP se instalan en las fachadas y en algunos postes de alumbrado. Es una mezcla común: lo que decide el tramo es lo que ya hay en la calle.

> **Un caso real.** Un operador FTTH de la región construyó un barrio en tiempo récord con tendido aéreo y, para ganar semanas, dejó la documentación «para después». Las cuadrillas usaron las cajas que tenían a mano y conectaron las acometidas en los puertos que encontraron libres. Un año más tarde, el GIS y la calle no coincidían en casi la mitad de las cajas. Cada baja, cada mudanza y cada reparación se volvió una visita de dos horas en lugar de veinte minutos, porque el técnico tenía que seguir la acometida con la vista desde la casa hasta el poste. Al final, el operador pagó un relevamiento completo, caja por caja, que costó más que haber documentado bien desde el principio, y desde entonces no cierra una orden de instalación sin la foto de la caja con el puerto etiquetado.

> **En la práctica.** Para atención y ventas, estos nombres aparecen todos los días. «No hay factibilidad» suele querer decir que la caja NAP de esa cuadra está llena o que todavía no hay caja. «Hay que cambiar la acometida» quiere decir una visita con escalera, no un trabajo en la central. Y cuando el NOC dice «cayó la caja 12», ya se sabe que son, como mucho, las 16 casas de esa manzana; si dice «cayó el puerto», son las 64 del puerto. Cada nombre de este capítulo es también un tamaño de falla.

La idea con la que cierra este capítulo es la que sostiene toda la operación de la planta: **cada tramo de la red tiene un nombre, una pérdida y un responsable, y documentarlos es lo que permite encontrar una falla** sin abrir la calle a ciegas. El capítulo siguiente toma esas pérdidas, una por una, y hace la cuenta que decide si la luz llega.

### Pruébate

- **¿Para qué sirve el ODF si la OLT se podría conectar directo al cable de la calle?**
  Respuesta: Para no tocar la planta al hacer cambios: el cable se empalma una vez a los pigtails del ODF y los cambios se hacen moviendo cordones. Además deja las fibras de reserva listas para usar.
- **¿Cuáles son los tres tramos de la planta y cuándo se construye cada uno?**
  Respuesta: El troncal o alimentación, del ODF al primer splitter, y la distribución, del primer splitter a las cajas, se construyen antes de vender (costo por casa pasada); la acometida, de la caja a la casa, se construye el día de la instalación (costo por casa conectada).
- **¿Qué diferencia hay entre una caja de empalme y una caja NAP?**
  Respuesta: La caja de empalme solo une cables, fibra por fibra, y no tiene puertos ni se abre salvo para reparar; la caja NAP tiene el splitter de la última etapa y puertos de afuera donde el instalador enchufa las acometidas.
- **¿Por qué no se debe conectar un conector verde en un adaptador azul?**
  Respuesta: Porque el verde es APC, con la punta inclinada 8 grados, y el azul es UPC, con la punta plana: no encajan cara a cara, queda un espacio de aire y se pierden varios decibeles.
- **¿Cuánto pierde, para el diseño, un conector y un empalme por fusión?**
  Respuesta: Unos 0,4 dB el conector y unos 0,1 dB el empalme por fusión; el empalme mecánico, entre 0,1 y 0,5 dB.
- **¿Qué pasa si un técnico conecta una acometida en un puerto distinto del que reservó el sistema y no lo informa?**
  Respuesta: El GIS y la calle dejan de coincidir; el error aparece meses después, cuando una baja o una reparación desconecta el puerto que dice el sistema y deja sin servicio a otro cliente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la «fibra oscura» y por qué un operador alquila fibras en el cable de otro?
   Pista: busca «dark fiber alquiler IRU».
2. ¿Qué es un conector reforzado para exterior y por qué algunas acometidas vienen preconectorizadas de fábrica?
   Pista: busca «hardened connector FTTH drop preconectorizado».
3. ¿Qué es la pérdida de retorno (*return loss*) y en qué se diferencia de la reflectancia?
   Pista: busca «return loss reflectance fibra óptica».
4. ¿Qué normas de seguridad eléctrica se aplican a un cable de fibra que comparte poste con líneas de media tensión?
   Pista: busca «distancias mínimas cable de telecomunicaciones poste eléctrico».
5. ¿Qué es un MDU y cómo se lleva la fibra a cada departamento de un edificio?
   Pista: busca «FTTH MDU riser cableado vertical».

### Para saber más

- [La fibra y la red de distribución óptica, capítulo 17 de Cómo funciona un telco](https://aaramirez.github.io/telco/17-la-fibra-y-la-red-de-distribucion-optica.html) · lectura
- [La planta en el mapa, capítulo 37 de Cómo funciona un telco](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html) · lectura
- [FTTH y PON, guía de la Fiber Optic Association (inglés)](https://www.thefoa.org/tech/ref/appln/FTTH-PON.html) · referencia
- [Armarios de calle en OpenStreetMap: cómo se etiquetan (inglés)](https://wiki.openstreetmap.org/wiki/Tag:man_made%3Dstreet_cabinet) · referencia
- [UIT-T G.657: la fibra resistente a curvas para acometidas](https://www.itu.int/rec/T-REC-G.657) · norma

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

---

# La bajada: todos reciben, cada uno lee lo suyo

*La OLT no le habla a una casa: le habla a todas a la vez. La misma luz llega a las 64 ONT de un puerto, ocho mil veces por segundo, y cada una se queda solo con lo que lleva su número. Este capítulo abre esa luz: la trama, los identificadores y el cifrado que impide que el vecino lea lo tuyo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gpon/07-la-bajada.html.

Las Acacias ya tiene luz. La planta está construida, el presupuesto óptico de la casa más lejana dio con margen, y las primeras ONT se encendieron en las casas que compraron. En la casa 12-15, la familia mira una serie; en la 12-07, alguien hace una videollamada con su banco; en la 12-03, un estudiante descarga un trabajo. Los tres reciben su tráfico por el mismo puerto de la OLT y por la misma fibra troncal.

En la reunión semanal de Fibra Ejemplo, alguien de atención trae una pregunta que le hizo un cliente: «Si la luz de mi vecino pasa por la misma fibra que la mía, ¿él puede ver lo que hago?». La pregunta es buena, y la respuesta corta es «no». La respuesta larga es este capítulo: cómo la OLT manda la misma luz a todas las casas, cómo cada **ONT** (*Optical Network Terminal*, terminal de red óptica), la caja de cada casa, sabe qué parte es suya, y por qué, aunque la luz del vecino le llegue entera, no puede leerla.

Este capítulo abre la parte 3 del curso, la del protocolo. La parte 2 se ocupó de que la luz llegue; esta se ocupa de lo que viaja dentro de ella. La bajada es la mitad fácil; la subida, con sus turnos, es la del capítulo 8.

## Difusión: la analogía del altavoz en el salón

> **Imagínalo así.** Vuelve al salón de clases del capítulo 1, pero ahora el profesor usa un altavoz. Todo lo que dice se oye en todo el salón, al mismo tiempo, con el mismo volumen. Cuando dicta «Pedro: tu nota es un 6», lo oyen los sesenta y cuatro alumnos, aunque el mensaje es solo para Pedro. Cada alumno escucha todo, pero anota solo lo que empieza con su nombre. Y si el profesor no quiere que nadie más se entere de la nota de Pedro, se la dicta en un código que solo Pedro conoce: los demás la oyen, pero solo escuchan ruido.

En la **PON** (*Passive Optical Network*, red óptica pasiva), el altavoz es la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central, y el salón es la red de distribución que construyó la parte 2. El splitter no elige: copia la luz que le llega en todas sus salidas, como el aire del salón lleva la voz a todos los rincones. Por eso todo lo que la OLT manda por un puerto **llega a todas las ONT** de ese puerto. A eso se le llama **difusión** (*broadcast*).

La difusión no es un defecto: es la consecuencia directa de que la red sea pasiva. Un equipo que eligiera a dónde mandar cada cosa tendría que tener electricidad, memoria y software en la calle, y eso es justo lo que la PON se ahorra. La inteligencia se queda en las puntas: la OLT marca cada pedazo de tráfico con un número, y cada ONT decide qué guardar.

En la bajada, además, no hay choques. La OLT es el único que transmite hacia las casas, con un solo láser, así que nunca dos luces se pisan. Por eso la bajada puede ser un flujo continuo, sin turnos ni silencios: la OLT habla todo el tiempo, aunque no tenga nada que decir, y cuando no tiene datos manda relleno. La subida, donde 64 láseres comparten la misma fibra, es otra historia (capítulo 8).

*Diagrama: **La bajada por difusión.** A la izquierda, la OLT en la central manda una corriente de tramas con datos para tres casas, cada pedazo con el color y el número de su destino. El splitter copia la corriente entera a sus salidas, y a la derecha las tres ONT, de las casas 12-03, 12-07 y 12-15, reciben exactamente lo mismo. Dentro de cada ONT, un filtro deja pasar solo los pedazos con su número (en color) y descarta los demás (en gris). Abajo, la luz de la bajada, de 1490 nm, es la misma en toda la red.* ([ver el diagrama](https://aaramirez.github.io/gpon/07-la-bajada.html#07-diagrama-1))

## La trama de 125 microsegundos

La OLT no manda una corriente sin forma. La corta en **tramas** (*frames*) de duración fija: **125 microsegundos** cada una, es decir, 125 millonésimas de segundo. Eso da **8.000 tramas por segundo**, una detrás de la otra, sin pausa. El ritmo de 8.000 por segundo no es casual: es el mismo que usaban las redes telefónicas digitales para la voz, y GPON lo heredó para poder llevar servicios de telefonía con precisión.

¿Cuánto cabe en una trama? A la velocidad de bajada de GPON, 2,48832 **Gbps** (*gigabits per second*, gigabits por segundo), en 125 microsegundos viajan 311.040 bits: **38.880 bytes** por trama. Es como un tren que sale de la estación cada 125 microsegundos con 38.880 asientos, lleno o vacío.

Cada trama tiene dos partes. Sin entrar en los bits, esto es lo que lleva:

**La cabecera de control.** La norma la llama **PCBd** (*Physical Control Block downstream*, bloque de control físico de la bajada). Es corta, unas decenas de bytes, y la leen todas las ONT. Lleva:

- **Una marca de sincronización** (*Psync*): un patrón fijo de 4 bytes que le dice a cada ONT «aquí empieza una trama». Así la ONT se engancha al ritmo de la OLT.
- **El número de trama**: un contador que sube de a uno. Sirve para ordenar las cosas en el tiempo, y lo usa también el cifrado (más abajo).
- **Un mensaje de control**: el canal **PLOAM** (*Physical Layer Operations, Administration and Maintenance*, operación, administración y mantenimiento de la capa física), por el que la OLT le da órdenes de bajo nivel a una ONT: «tu número es este», «espera tanto antes de hablar», «cambia de clave». Cada trama lleva uno, de 13 bytes, dirigido a una ONT o a todas.
- **Un control de errores**: un byte que permite medir cuántos bits llegaron mal en la trama anterior. Es la forma en que la ONT sabe si la luz que le llega es buena.
- **El mapa de turnos de la subida** (*upstream bandwidth map*, BWmap): la lista de qué ONT puede hablar, cuándo y cuánto en la subida. Viaja en la bajada porque es la única forma de que todas lo oigan. Es la pizarra del salón, y la explica el capítulo 8.

**La carga.** Todo el resto de la trama, la gran mayoría de los 38.880 bytes, son los datos de los clientes, empaquetados en **tramas GEM** (*GPON Encapsulation Method*, método de encapsulado de GPON): cada paquete de un cliente, por ejemplo un pedazo de la serie de la casa 12-15, va metido en una o varias tramas GEM, cada una con una cabecera corta que dice, entre otras cosas, a qué canal pertenece. Si una trama GEM no cabe al final de una trama de 125 microsegundos, se corta y sigue en la siguiente.

*Diagrama: **Una trama de bajada de GPON por dentro.** Arriba, una fila de tramas de 125 microsegundos, una detrás de otra: 8.000 por segundo. Abajo, una trama ampliada: a la izquierda, la cabecera de control (PCBd), corta, con sus partes: la marca de sincronización, el número de trama, el mensaje PLOAM, el control de errores y el mapa de turnos de la subida. A la derecha, la carga, que ocupa casi toda la trama: tramas GEM de distintos clientes, cada una con su cabecera de 5 bytes y su número de canal. La última trama GEM se parte y termina en la trama siguiente.* ([ver el diagrama](https://aaramirez.github.io/gpon/07-la-bajada.html#07-diagrama-2))

Hay dos detalles que la norma agrega y que conviene saber que existen. Antes de salir, la trama se **aleatoriza** (*scrambling*), se mezcla con un patrón conocido para que la luz no tenga largas filas de unos o de ceros, que le harían perder el ritmo al receptor; la ONT lo deshace al llegar. Y la OLT puede agregar **FEC** (*Forward Error Correction*, corrección de errores hacia adelante), unos bytes extra que permiten a la ONT corregir errores sin pedir que le reenvíen nada, a cambio de un poco de capacidad.

### Práctica (en el navegador): Encuentra la trama en la norma

La estructura de la trama está en la recomendación UIT-T G.984.3, la parte de GPON que define cómo se arman las tramas, los turnos y el cifrado. Es pública y gratuita.

1. Abre la página de la [G.984.3](https://www.itu.int/rec/T-REC-G.984.3) y descarga el PDF de la versión en vigor.
2. Busca el capítulo de la estructura de la trama de bajada (en inglés, *downstream frame structure*). Encuentra el dibujo de la trama y la lista de los campos de la cabecera: *Psync*, *Ident*, *PLOAMd*, *BIP*, *Plend* y *US BW Map*.
3. Busca la tabla de los mensajes PLOAM de bajada (*downstream message definitions*) y cuenta cuántos son. Busca uno que se llame `Request_Key` y otro `Key_Switching_Time`.

**Qué observar:** la trama es exactamente la de este capítulo, con los nombres en inglés: los 4 bytes de sincronización, el contador de trama dentro de *Ident* y los 13 bytes del mensaje PLOAM. Los dos mensajes que buscaste son los que usa el cambio de clave del cifrado (más abajo). Verás también que la norma habla de «ONU» donde aquí decimos ONT: son sinónimos.

## Identificadores: cómo sabe una ONT qué es suyo

Si todo llega a todas, cada pedazo de tráfico tiene que llevar escrito para quién es. GPON usa tres números, cada uno para una cosa distinta. Los tres los asigna la OLT, y los tres son únicos **dentro de un puerto PON**, pero se pueden repetir en otro puerto, porque es otra fibra.

**El ONU-ID: el número de la casa.** Cuando una ONT se enciende y la OLT la reconoce, le da un número del 0 al 253: su **ONU-ID** (*ONU Identifier*, identificador de la ONU). Es el «Pedro» del salón. Se usa en los mensajes de control PLOAM: cada mensaje lleva el ONU-ID de su destino, o el número 255, que quiere decir «para todas». Cómo y cuándo recibe la ONT su número es parte de su activación, del curso [ONT](https://aaramirez.github.io/ont/temario.html).

**El GEM Port-ID: el número de cada canal.** Una casa no recibe un solo tipo de tráfico: tiene Internet, quizás voz, quizás televisión, y el tráfico de gestión del operador. Cada uno viaja por un canal propio, el **puerto GEM** (*GEM port*), y cada puerto GEM tiene un número de 12 bits, del 0 al 4.095: el **GEM Port-ID**. Ese número va en la cabecera de **cada trama GEM**. Es el que de verdad mira la ONT para filtrar los datos: la OLT le dijo «tus canales son el 1.201 y el 1.202», y la ONT deja pasar solo las tramas GEM con esos números.

**El Alloc-ID: el número del turno de subida.** Es el número con el que la OLT nombra cada fila de subida de una ONT en el mapa de turnos. Viaja en la bajada, dentro de la cabecera, pero sirve para la subida: el capítulo 8 lo usa.

| Número | Cuánto mide | A qué identifica | Dónde viaja | Para qué lo mira la ONT |
|---|---|---|---|---|
| ONU-ID | 0 a 253 (255 = todas) | Una ONT | En los mensajes PLOAM | Para saber si un mensaje de control es para ella |
| GEM Port-ID | 0 a 4.095 | Un canal de una ONT | En la cabecera de cada trama GEM | Para quedarse solo con sus datos |
| Alloc-ID | 0 a 4.095 | Una fila de subida | En el mapa de turnos | Para saber cuándo le toca hablar |

*Diagrama: **Tres números para tres preguntas.** A la izquierda, un puerto PON con tres ONT, cada una con su ONU-ID (3, 7 y 15). Dentro de cada ONT, sus canales, cada uno con su GEM Port-ID: la casa 12-03 tiene Internet (1.031) y gestión (1.032); la 12-07, Internet (1.071), voz (1.072) y gestión (1.073); la 12-15, Internet (1.151) y gestión (1.152), más el canal de televisión (4.000), que comparten todas las casas con TV. A la derecha, una trama GEM con su número en la cabecera y la pregunta que contesta cada identificador: ¿para quién es este mensaje de control?, ¿de qué canal es este dato? y ¿cuándo habla esta fila en la subida? Números de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/gpon/07-la-bajada.html#07-diagrama-3))

Hay un número que **no** viaja en la bajada: el número de serie de la ONT, el que viene impreso en su etiqueta. Se usa una sola vez, cuando la ONT se presenta y la OLT la reconoce y le da su ONU-ID. Desde ese momento, en la fibra solo circulan los tres números de la tabla.

Una consecuencia práctica: el filtro por GEM Port-ID lo hace la ONT, con su propio software. Una ONT que funciona bien obedece. Pero ¿y si alguien manipula una ONT para que deje pasar todo, como un alumno que anota lo que es de todos? Ahí entra la última línea de defensa.

## Cifrado AES: por qué el vecino no puede leer tu tráfico

El filtro protege contra los errores, no contra los curiosos. Una ONT es un equipo que está en la casa del cliente, al alcance de cualquiera con un destornillador y paciencia. Si alguien modificara su software para que guardara todas las tramas GEM, y no solo las suyas, tendría en sus manos todo lo que la OLT manda a las 64 casas del puerto. Por eso la bajada de GPON va **cifrada**.

El cifrado usa **AES** (*Advanced Encryption Standard*, norma de cifrado avanzado), el mismo algoritmo que protege las conexiones de los bancos y de los sitios web, publicado por el **NIST** (*National Institute of Standards and Technology*, Instituto Nacional de Normas y Tecnología de Estados Unidos) en 2001. GPON lo usa con claves de **128 bits** y en el **modo contador** (*counter mode*, CTR): en vez de cifrar los datos directamente, genera con la clave y con el número de trama una secuencia de bits que parece al azar, y la mezcla con los datos. Quien tiene la clave genera la misma secuencia y la deshace. Quien no la tiene ve bytes sin sentido.

Tres reglas del cifrado de GPON:

- **Cada ONT tiene su propia clave.** La de la casa 12-07 no sirve para leer lo de la casa 12-15. Una ONT manipulada puede guardar las tramas del vecino, pero solo ve ruido.
- **Se cifra la carga, no la cabecera.** El GEM Port-ID queda a la vista, porque cada ONT tiene que leerlo para saber si la trama es suya. Lo que se esconde son los datos.
- **Se cifra por canal.** La OLT decide qué puertos GEM van cifrados, y se lo avisa a la ONT con un mensaje PLOAM. Normalmente se cifran todos los canales de cada casa. El canal de la televisión, que es de todas, en GPON suele ir sin cifrar.

### El cambio de clave, paso a paso

¿Cómo llegan a compartir una clave la OLT y la ONT, si todo lo que la OLT dice lo oye el puerto entero? GPON lo resuelve con un truco que aprovecha la forma de la red: **la clave la inventa la ONT y la manda por la subida**. La luz de la subida, al llegar al splitter, solo sigue hacia la central: el splitter es un divisor hacia abajo y un combinador hacia arriba, y no devuelve la luz de una casa hacia las otras. Así, lo que una ONT dice en la subida lo oye la OLT, y nadie más del barrio.

El intercambio va por el canal PLOAM y tiene cuatro pasos:

*Diagrama: **Cómo la OLT y una ONT acuerdan la clave.** Dos participantes, la OLT y la ONT de la casa 12-07; el tiempo corre hacia abajo. En la configuración (①), la OLT le avisa a la ONT qué canales van cifrados. En el pedido (②), la OLT le pide una clave nueva con un mensaje `Request_Key`. En la entrega (③ y ④), la ONT inventa una clave al azar y la manda por la subida, partida en dos mensajes `Encryption_Key`, y los repite para que no se pierdan. En el cambio (⑤ y ⑥), la OLT le dice en qué trama empiezan a usarla, con `Key_Switching_Time`, y la ONT confirma. ⑦ Desde esa trama, la bajada de esa casa va cifrada con la clave nueva. A la derecha, por qué la subida es el camino seguro: el splitter no devuelve esa luz a las otras casas.* ([ver el diagrama](https://aaramirez.github.io/gpon/07-la-bajada.html#07-diagrama-4))

1. **La OLT pide una clave.** Manda a esa ONT, por su ONU-ID, un mensaje PLOAM `Request_Key`.
2. **La ONT la inventa y la manda por la subida.** Genera 128 bits al azar y los envía en dos mensajes `Encryption_Key`, porque cada mensaje PLOAM es corto. Los repite tres veces, por si alguno se pierde.
3. **La OLT fija el momento del cambio.** Con un mensaje `Key_Switching_Time` le dice a la ONT a partir de qué número de trama empiezan a usarla. Usan el contador de tramas, que ven los dos.
4. **Los dos cambian a la vez.** En esa trama, la OLT empieza a cifrar con la clave nueva y la ONT a descifrar con ella. La OLT repite el cambio cada cierto tiempo, para que una clave no dure demasiado.

Tiene una debilidad conocida: la clave viaja por la subida sin cifrar, confiando en que nadie más que la OLT la escucha. Alguien con acceso físico a la fibra troncal, entre el splitter y la central, podría captarla. Las generaciones siguientes, **XG-PON** y **XGS-PON** (*10-Gigabit-capable PON* y *10-Gigabit-capable Symmetric PON*, las PON de 10 gigabits del capítulo 2), cerraron esa puerta: la clave viaja protegida por otra clave que la OLT y la ONT derivan después de autenticarse mutuamente, y además pueden cifrar también la subida.

Ahora míralo funcionar. Manda tráfico a tres casas y mira qué ve cada ONT, con y sin cifrado, y qué ve una ONT manipulada.

> **Laboratorio interactivo: Cada uno lo suyo**
>
> Manda tráfico de la OLT a las casas 12-03, 12-07 y 12-15 por la misma fibra, o manda un canal de televisión para todas. Mira la trama que viaja y qué hace cada ONT con cada pedazo: lo guarda si es suyo y lo descarta si no. Después marca la ONT de la casa 12-03 como manipulada, para que guarde todo, y apaga y prende el cifrado: mira qué alcanza a leer del tráfico de sus vecinos en cada caso.
>
> Simulación simplificada: los GEM Port-ID son de ejemplo (1031 para la casa 12-03, 1071 para la 12-07, 1151 para la 12-15 y 4000 para la televisión, que en GPON suele ir sin cifrar). El «ruido» es una imitación de lo que se ve sin la clave, no AES real.
>
> Se usa en la página: https://aaramirez.github.io/gpon/07-la-bajada.html#07-lab-1

### Práctica (en la terminal): Cifra y descifra con AES en modo contador

Vas a hacer con OpenSSL, la caja de herramientas de cifrado más usada del mundo, lo mismo que hacen la OLT y la ONT: cifrar un mensaje con AES de 128 bits en modo contador, descifrarlo con la clave correcta e intentar descifrarlo con otra. En Windows, usa **Git Bash**, la terminal que viene con Git para Windows y que ya trae OpenSSL. Todo pasa en tu computadora, con archivos tuyos.

```
# Windows (Git Bash)
echo "Casa 12-07: videollamada con el banco" > mensaje.txt
openssl enc -aes-128-ctr -K 00112233445566778899aabbccddeeff -iv 00000000000000000000000000000000 -in mensaje.txt -out cifrado.bin
openssl base64 -in cifrado.bin
openssl enc -d -aes-128-ctr -K 00112233445566778899aabbccddeeff -iv 00000000000000000000000000000000 -in cifrado.bin
openssl enc -d -aes-128-ctr -K ffeeddccbbaa99887766554433221100 -iv 00000000000000000000000000000000 -in cifrado.bin | openssl base64
wc -c mensaje.txt cifrado.bin

# macOS y Linux
echo "Casa 12-07: videollamada con el banco" > mensaje.txt
openssl enc -aes-128-ctr -K 00112233445566778899aabbccddeeff -iv 00000000000000000000000000000000 -in mensaje.txt -out cifrado.bin
openssl base64 -in cifrado.bin
openssl enc -d -aes-128-ctr -K 00112233445566778899aabbccddeeff -iv 00000000000000000000000000000000 -in cifrado.bin
openssl enc -d -aes-128-ctr -K ffeeddccbbaa99887766554433221100 -iv 00000000000000000000000000000000 -in cifrado.bin | openssl base64
wc -c mensaje.txt cifrado.bin
```

1. El primer comando escribe el mensaje; el segundo lo cifra con una clave de 128 bits (`-K`, 32 dígitos hexadecimales) y un contador inicial (`-iv`).
2. El tercero muestra el cifrado como texto (en base64, porque son bytes sin sentido). El cuarto lo descifra con la misma clave.
3. El quinto intenta descifrarlo con otra clave, como haría la ONT del vecino. El último compara los tamaños.

**Qué observar:** con la clave correcta vuelve el mensaje exacto; con la clave del vecino sale otra tira de bytes sin sentido, y OpenSSL no avisa de ningún error: simplemente no se entiende nada. Fíjate también en que el cifrado mide lo mismo que el mensaje: el modo contador no agrega relleno, y por eso GPON puede cifrar la carga de cada trama sin cambiar su tamaño. Si tu macOS no reconoce `-aes-128-ctr`, haz lo mismo en el navegador con la herramienta pública CyberChef (operación *AES Encrypt*, modo *CTR*).

## Cuánta capacidad hay para repartir

Toda esta maquinaria reparte un recurso fijo: **2,48832 Gbps por puerto**, para todas las casas que cuelgan de él. De eso hay que descontar lo que no es dato del cliente:

- La cabecera de control de cada trama, que crece un poco con cada ONT que tiene turnos en el mapa.
- La cabecera de 5 bytes de cada trama GEM.
- La FEC, si la OLT la usa: unos 7 % menos.

Lo que queda para los clientes ronda los **2,3 Gbps**, un poco más o un poco menos según el tráfico y si hay FEC. Esa es la torta que la OLT corta entre las casas del puerto.

¿Cuánto le toca a cada una? Depende de cuántas están usando su conexión **en el mismo instante**. Si las 64 casas de un puerto de Las Acacias descargaran a tope al mismo tiempo, a cada una le tocarían unos 36 Mbps. Pero eso no pasa: en un instante cualquiera, la mayoría de las casas no está descargando nada, y las que descargan no lo hacen todo el tiempo. Por eso el mismo puerto puede vender planes de 200 y de 500 Mbps a decenas de casas, y cada una, cuando descarga, recibe su plan completo. El capítulo 10 hace esa cuenta con cuidado y muestra cuándo un puerto se queda corto.

Un detalle que suele sorprender: la ONT de una casa con un plan de 200 Mbps **recibe la luz entera de 2,5 Gbps**, igual que la de una casa con 500. La difusión no sabe de planes. El plan lo hace cumplir la OLT, que decide cuánto tráfico de cada casa pone en las tramas por segundo, y la sesión del cliente en el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), que es del curso [BNG](https://aaramirez.github.io/bng/temario.html).

*Diagrama: **Cómo se reparte la capacidad de un puerto GPON.** Arriba, una barra con los 2,488 Gbps de la línea: una franja chica para las cabeceras de las tramas y de las tramas GEM, otra para la FEC si se usa, y el resto, unos 2,3 Gbps, para los clientes. Abajo, tres escenarios para las 64 casas del puerto: si todas descargan a la vez, unos 36 Mbps cada una; si descarga una de cada cuatro, como en una noche cargada, unos 144 Mbps; y si descargan cuatro, cada una recibe su plan de 500 Mbps entero. La línea punteada marca el plan de 200 Mbps.* ([ver el diagrama](https://aaramirez.github.io/gpon/07-la-bajada.html#07-diagrama-5))

En XGS-PON la estructura es la misma, con números más grandes: la trama sigue durando 125 microsegundos, pero lleva 155.520 bytes, porque la bajada es de 9,95328 Gbps, cuatro veces más. El capítulo 10 cuenta cómo las dos conviven en la misma fibra.

## Los canales del cliente se configuran en la OLT

Este capítulo explicó la bajada tal como se ve desde la fibra: la luz que llega a todos, la trama, los números y el cifrado. Falta una pregunta: ¿quién decide cuántos canales tiene cada casa, qué número lleva cada uno y cuánta velocidad le toca? Esa decisión vive en la OLT y se arma con perfiles: los **puertos GEM** y los **T-CONT** (*Transmission Containers*, contenedores de transmisión), las filas de subida de cada ONT. Se explican a fondo en el curso OLT, en el capítulo [GEM y T-CONT: los canales de cada cliente dentro de la PON](https://aaramirez.github.io/olt/04-gem-y-t-cont.html), y la forma en que la OLT reparte los turnos entre ellos, en [DBA: repartir los turnos según la demanda](https://aaramirez.github.io/olt/05-dba.html). La configuración llega a la ONT por su canal de gestión, el **OMCI** (*ONT Management and Control Interface*, interfaz de gestión y control de la ONT), que es del curso [ONT](https://aaramirez.github.io/ont/temario.html).

La frontera es clara: **este curso explica por qué hacen falta los números y el cifrado; el curso OLT explica cómo se configuran.**

> **En la práctica.** Cuando un cliente pregunta si su vecino puede ver lo que hace porque «comparten la fibra», atención puede responder con seguridad: la luz llega a todos, pero cada casa tiene su propia clave de cifrado, y la ONT del vecino solo ve datos sin sentido. Y cuando un técnico dice que «la ONT ve la luz pero no levanta», ya se sabe que el problema no es de planta: la luz llega, la trama se lee, pero algo falla en los números o en la configuración que la OLT le manda, y eso se mira desde la central.

> **Un caso real.** Un operador FTTH de la región recibió el reclamo de un cliente que había comprado por su cuenta una ONT en una tienda en línea, «más potente que la del operador», y no lograba que funcionara. El equipo de soporte encontró que la ONT llegaba a sincronizarse con la luz: leía las tramas y veía pasar el tráfico de todo el puerto, pero no tenía ningún canal asignado ni podía descifrar nada, porque la OLT nunca la había autorizado. Para el cliente era «una ONT que no anda»; para el operador, una prueba de que el diseño funcionaba. El caso terminó con un cambio de proceso: atención recibió una explicación sencilla de por qué solo funcionan las ONT que el operador registra, y la página de ayuda dejó de decir «compatible con cualquier ONT GPON».

La idea con la que cierra este capítulo es la que define la bajada de una PON: **en la bajada la fibra es un altavoz: todos oyen, y el identificador y el cifrado deciden quién entiende.** El capítulo siguiente da vuelta la dirección: en la subida hablan 64 casas por la misma fibra, y ahí el problema ya no es quién escucha, sino quién habla.

### Pruébate

- **¿Por qué todo lo que la OLT manda por un puerto llega a todas las ONT de ese puerto?**
  Respuesta: Porque el splitter es pasivo y copia la luz que recibe en todas sus salidas; no puede elegir a dónde mandar cada cosa.
- **¿Cuánto dura una trama de bajada de GPON y cuántas hay por segundo?**
  Respuesta: 125 microsegundos; 8.000 por segundo, cada una de 38.880 bytes.
- **¿Qué número mira una ONT para quedarse solo con sus datos?**
  Respuesta: El GEM Port-ID que va en la cabecera de cada trama GEM; la OLT le dice qué números son suyos.
- **¿Qué se cifra en la bajada de GPON: la cabecera de la trama GEM o los datos?**
  Respuesta: Solo los datos (la carga); la cabecera con el GEM Port-ID queda a la vista para que cada ONT sepa si la trama es suya.
- **¿Por qué la ONT puede mandar su clave por la subida sin que el vecino la lea?**
  Respuesta: Porque en la subida el splitter combina la luz hacia la central y no la devuelve hacia las otras casas: lo que dice una ONT solo lo oye la OLT.
- **Una casa con plan de 200 Mbps, ¿recibe menos luz o una bajada más lenta que una con 500 Mbps?**
  Respuesta: No: las dos reciben la misma luz de 2,5 Gbps. El plan lo hace cumplir la OLT (y el BNG), decidiendo cuánto tráfico de cada casa pone en las tramas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un código Reed-Solomon y cómo corrige errores sin pedir que se reenvíen los datos?
   Pista: busca «Reed-Solomon RS(255,239) corrección de errores».
2. ¿Por qué el ritmo de 8.000 tramas por segundo viene de la telefonía digital, y qué tiene que ver con la voz muestreada a 8 kHz?
   Pista: busca «PCM 8 kHz 125 microsegundos E1».
3. ¿Qué es la directividad o aislamiento de un splitter, y cuánta luz de una salida vuelve a otra?
   Pista: busca «splitter directivity isolation dB».
4. ¿Qué diferencia hay entre los modos de AES ECB, CBC, CTR y GCM, y por qué ECB se considera inseguro?
   Pista: busca «modos de operación de cifrado por bloques pingüino ECB».
5. ¿Qué es la autenticación mutua con una clave maestra (MSK) y cómo la usan XG-PON y XGS-PON para proteger el cambio de clave?
   Pista: busca «G.987.3 key exchange KEK MSK OMCI».

### Para saber más

- [UIT-T G.984.3: tramas, turnos y cifrado de GPON](https://www.itu.int/rec/T-REC-G.984.3) · norma
- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [GEM y T-CONT, capítulo 4 del curso OLT](https://aaramirez.github.io/olt/04-gem-y-t-cont.html) · lectura
- [NIST SP 800-38A: los modos de operación de AES, incluido el modo contador (inglés)](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) · norma
- [Advanced Encryption Standard (Wikipedia)](https://es.wikipedia.org/wiki/Advanced_Encryption_Standard) · lectura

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
