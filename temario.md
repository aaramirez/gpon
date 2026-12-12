---
titulo: "Tabla de contenido"
curso: "GPON: la red óptica pasiva"
url: https://aaramirez.github.io/gpon/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
