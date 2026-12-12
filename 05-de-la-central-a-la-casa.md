---
titulo: "De la central a la casa: ODF, troncal, distribución y acometida"
curso: "GPON: la red óptica pasiva"
posicion: "Capítulo 05 de 13"
url: https://aaramirez.github.io/gpon/05-de-la-central-a-la-casa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
