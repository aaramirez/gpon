---
titulo: "GPON, XGS-PON y la familia PON: quién escribe las reglas"
curso: "GPON: la red óptica pasiva"
posicion: "Capítulo 02 de 13"
url: https://aaramirez.github.io/gpon/02-los-estandares.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
