---
title: "Siete routers ASUS y un poco de envidia de UniFi"
seo_title: "ASUS AiMesh por SSH y mi red en 3D en Home Assistant"
description: "Cómo gestiono por SSH mis siete ASUS AiMesh, compruebo que siguen unidos por cable y veo en mi casa 3D a qué nodo se conecta cada dispositivo."
tags: [home-assistant, 3d, wifi, aimesh, zigbee, bluetooth, airtag]
cover: /blog/media/home-assistant-3d-network/cover.jpg
# Original en español de home-assistant-3d-network. No se publica: solo se guarda como referencia.
published: false
---

**TL;DR:** un bug en la web de ASUS me impedía vincular los dispositivos wifi al nodo que yo quería. Y tampoco me podía fiar de la lista de conectados. Así que empecé a entrar por SSH en los siete routers y acabé haciéndome mi propia web para gestionarlos.

- Cada 15 minutos compruebo que los nodos siguen unidos por cable y ninguno se ha pasado al wifi.
- En [mi casa 3D](/blog/home-assistant-3d-house/) veo a qué router se conecta cada aparato y si le convendría otro.
- Si aparece un desconocido, el router al que se conecta me da una pista de dónde buscarlo.

<figure>
<iframe src="https://www.youtube-nocookie.com/embed/x_hK4DORPrY" title="Home Assistant 3D Dashboard: My Wi-Fi Network Across 4 Floors" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
<figcaption>Las cámaras, el wifi en las cuatro plantas, los AirTags y la malla Zigbee de noche. <a href="https://www.youtube.com/watch?v=x_hK4DORPrY">Ver en YouTube</a>.</figcaption>
</figure>

Una de las mejores cosas que he hecho para tener buen wifi en las cuatro plantas de casa ha sido **tirar cable**.

En el despacho, por ejemplo, la señal de mi móvil solo tiene que llegar hasta el ASUS que tengo en una balda justo encima de la mesa. De ahí a la entrada, una planta más arriba, el tráfico va por cable.

Si ese cable fallara, [AiMesh](https://www.asus.com/microsite/AiMesh/en/index.html) podría seguir conectando los dos routers por wifi. En el móvil seguiría viendo todas las rayitas de cobertura. ¿Cómo me enteraría entonces de que han dejado de hablarse por cable?

## Lo que no conseguía hacer desde la web de ASUS

En casa tengo cuatro plantas y siete routers ASUS. El del salón hace de router principal y los otros seis son nodos de la misma malla. Hay otro en la entrada, dos en el sótano, dos en la planta de los dormitorios y uno en la buhardilla.

AiMesh tiene una opción que me viene de perlas para la domótica: *vincular* un aparato a un nodo concreto. Por ejemplo, que el controlador de las luces del despacho se quede con el ASUS que tiene al lado.

La opción estaba ahí, pero **en mi instalación no funcionaba por un bug de la interfaz web de ASUS**. La lista de clientes tampoco se actualizaba como debía, así que ni siquiera tenía claro qué aparatos estaban conectados de verdad a cada nodo.

Ahí es donde me daba un poco de envidia [UniFi](https://ui.com/wifi). Quería poder elegir un equipo, ver a qué punto de acceso estaba conectado, cambiarlo a otro y comprobar el resultado. Y quería hacerlo con los siete ASUS que ya tenía.

Los routers me dejaban entrar por SSH. Es decir, podía abrir un terminal en cada uno y preguntarle directamente qué estaba viendo, sin pasar por la página de ASUS. Y por esa misma vía podía gestionar las vinculaciones.

Lo que no me apetecía era abrir siete terminales cada vez que quisiera comprobar si un cambio había surtido efecto. De eso se encarga ahora `jcho-red`.

## El wifi, planta por planta

En el [primer artículo de la casa](/blog/home-assistant-3d-house/#whats-next) dejé pendientes las cámaras de seguridad y una vista de la red. Quería esa vista en 3D por un motivo muy concreto: en una lista puedo leer el nombre del controlador y el del router, pero **en la casa veo qué hay entre los dos**.

Activa el wifi en la imagen y fíjate en el sótano, a la derecha del coche. Ahí está mi despacho.

<figure class="cs-vista cs-cambio">
<input type="checkbox" id="cs-routers">
<label for="cs-routers">Mostrar el wifi</label>
<div>
<img src="/blog/media/home-assistant-3d-network/casa.webp" alt="Las cuatro plantas de la casa, desde el garaje y el despacho hasta la buhardilla, con los routers sobre sus muebles." width="1080" height="1080">
<img src="/blog/media/home-assistant-3d-network/wifi.webp" alt="Los siete ASUS unidos en verde. De cada uno salen líneas de puntos hacia los aparatos que se conectan a él por wifi." width="1080" height="1080">
</div>
<figcaption>En verde, los enlaces por cable entre los ASUS. De cada router salen líneas de puntos de su color hacia sus dispositivos. Las siete etiquetas suman 82 clientes wifi en esta captura de la demo.</figcaption>
</figure>

El router morado tiene 22 clientes. Si el controlador de una de las tiras de luces de esas estanterías se conectase al router de la planta de arriba, de la estantería saldría una raya de otro color que atravesaría el techo. Esa es la que me interesa mirar. Y no he tenido que buscar el controlador en una lista de 82 aparatos para encontrarla.

Ahora bien, que una raya sea larga me da un motivo para investigar, no para cambiar nada todavía. Entre un router y un aparato que están a dos metros puede haber un muro. El que está a seis, en cambio, puede tener todo el pasillo libre.

### Lo que le pregunto a cada router

`jcho-red` corre en un contenedor Docker en uno de mis servidores de casa. Cada cuarto de hora le pregunta al ASUS del salón qué nodos hay en la malla y recoge por SSH tres cosas de cada router:

- **El wifi.** Qué equipos tiene en 2,4 y en 5 GHz, con qué intensidad recibe a cada uno y si han tenido actividad reciente.
- **Los cables.** Qué equipos ve por cada toma y, sobre todo, por dónde llega al router principal.
- **El propio ASUS.** Si he podido leerlo, cuánto tiempo lleva encendido, a qué temperatura está y cómo anda de memoria.

Cada lectura se guarda con su hora. También puedo pulsar «Actualizar ahora» en mi web. Cuando acabo de cambiar una vinculación quiero saber si estoy mirando la lista de antes o la de después del cambio.

<details markdown="1">
<summary>Cómo paso de una lista de clientes a los objetos de Home Assistant</summary>

Antes llevaba el inventario en un fichero de texto. Ahora cada aparato tiene su ficha. Si tiene una dirección MAC para el cable y otra para el wifi, las dos van a la misma ficha. Además de lo que ven los ASUS, compruebo qué equipos contestan en la red y por cuál de sus conexiones. Que uno no conteste en una lectura no basta para darlo por desconectado.

Relaciono esa ficha con el dispositivo de Home Assistant. Un controlador de luces puede tener entidades para el encendido, el brillo, el efecto y la actualización del firmware. En el mapa le corresponde una sola conexión.

Publico el resultado por [MQTT](https://www.home-assistant.io/integrations/mqtt/). En Home Assistant aparece un dispositivo para la red y otro por cada router, con sus sensores y sus listas de clientes. La casa 3D lee esa información igual que lee el estado de una luz. No necesita entrar por SSH en ningún sitio.

</details>

## Cómo elijo el nodo y vinculo el dispositivo

De los 85 equipos que analizó `jcho-red` cuando hice esta captura, me propuso revisar tres. Fíjate en el primero, el altavoz Alexa de la cocina.

<figure class="cs-vista cs-zoom cs-cambio">
<input type="checkbox" id="cs-ampliar-mejor-router">
<label for="cs-ampliar-mejor-router">Ampliar y ver la tabla completa</label>
<div tabindex="0" role="region" aria-label="Comparativa de señal por router, desplazable al ampliar">
<img src="/blog/media/home-assistant-3d-network/mejor-router-detalle.webp" width="1256" height="408" alt="Tres equipos con mejor señal en otro nodo: el altavoz de la cocina ganaría 18 dB, la cámara del patio 14 dB y el dispositivo del baño 5 dB." loading="lazy">
<img src="/blog/media/home-assistant-3d-network/mejor-router.webp" width="1865" height="456" alt="Vista completa de Mejor router en jcho-red, con el histórico de señal, el número de lecturas y el botón para vincular cada equipo al nodo recomendado." loading="lazy">
</div>
<figcaption>De izquierda a derecha, el equipo, el nodo que está usando, el que mejor lo ha recibido y la diferencia de señal entre los dos.</figcaption>
</figure>

Está conectado al ASUS del salón. ¿Cómo sé que el de la entrada lo oye mejor si ahora mismo no está conectado a él?

Porque antes sí lo estuvo. Tengo 2.479 lecturas del altavoz en la entrada y 374 en el salón, todas en 5 GHz. La mediana de la señal que recibía el ASUS de la entrada era de −46 dBm y la del salón, de −64 dBm. Cuanto más cerca de cero, mejor. **Son 18 dB a favor de la entrada.**

Para que un pico de señal no me haga cambiar de nodo media casa, solo comparo routers con al menos 20 lecturas en la banda principal de ese equipo. Y solo lo marco si otro router lo ha recibido al menos 5 dB mejor que el actual. Dejo fuera los móviles y los portátiles: si ayer mi móvil tenía una señal estupenda en la cocina, a lo mejor es que ayer estaba yo en la cocina.

### ¿Se ha guardado o se ha aplicado?

Si quiero vincular el altavoz al ASUS de la entrada, en la última columna de la tabla tengo el botón *Bind to Entrada*. Cuando confirmo, `jcho-red` hace tres cosas por SSH:

1. Comprueba que los siete ASUS están de acuerdo en las vinculaciones que hay antes de tocar nada.
2. Cambia la vinculación en el router principal y deja que AiMesh la reparta entre los nodos.
3. Vuelve a leer los siete y comprueba que cada uno está aplicando la regla en sus bandas. Si alguno no lo ha hecho, me dice cuál.

Desde la misma web puedo quitar una vinculación, pedirle a un nodo que vuelva a aplicar las que ya tiene o deshacer el último cambio si nadie ha modificado la lista desde entonces. Esas decisiones las tomo yo, no el programa.

Y todavía queda una comprobación: volver a mirar en qué nodo aparece conectado el equipo y con qué señal. Una cosa es la regla que les he puesto a los routers y otra lo que ha acabado haciendo el dispositivo.

Fíjate en la ficha del Apollo 03, en el dormitorio principal. Al lado del mismo router aparecen tres etiquetas: *Bound* es el nodo al que lo he vinculado, *Now* es el que está usando y *Best* es el que mejor lo ha recibido.

<figure class="cs-vista cs-zoom">
<input type="checkbox" id="cs-ampliar-apollo">
<label for="cs-ampliar-apollo">Ampliar la ficha</label>
<div tabindex="0" role="region" aria-label="Ficha del Apollo 03, desplazable al ampliar">
<img src="/blog/media/home-assistant-3d-network/ficha-apollo-03.webp" width="840" height="876" alt="Ficha del Apollo 03 en jcho-red. Conectado al ASUS del dormitorio principal en 2,4 GHz, con una señal mediana de −48 dBm. El histórico muestra siete días sin cambios de nodo." loading="lazy">
</div>
<figcaption>La franja naranja indica a qué router estuvo conectado durante los últimos siete días. La línea morada muestra cómo le llegaba la señal al router.</figcaption>
</figure>

Aquí la franja no cambia de color en toda la semana. Y hay un matiz en ese *Best*: justo encima de la tabla pone *Only one router*. Solo tengo lecturas de ese ASUS. Sé que la señal es buena y que se ha quedado donde quería, pero no cómo lo habrían oído los otros seis.

## ¿A qué router se ha conectado el intruso?

Hace tiempo que tengo un aviso para cuando aparece un aparato que no está en mi inventario. Con siete routers, lo siguiente que quiero saber es **cuál de los siete lo está viendo**.

Fíjate en el router morado del despacho. Son dos capturas de la demo separadas por menos de un segundo:

<figure class="cs-aviso">
<div><img src="/blog/media/home-assistant-3d-network/wifi-detalle.webp" alt="Antes: 22 clientes en el router del despacho." loading="lazy"><img src="/blog/media/home-assistant-3d-network/wifi-aviso-detalle.webp" alt="Después: 23 clientes y un aviso rojo de un desconocido." loading="lazy"></div>
<figcaption>Un aparato más. El número que me interesa es el 1 en rojo.</figcaption>
</figure>

La vista baja al sótano y se abre la ficha del router. Hay un equipo desconocido en la banda de 2,4 GHz, con una señal regular. En la demo lo he simulado. En casa lo vería cuando lo detectase una lectura.

En vez de buscar por las cuatro plantas, empezaría por el sótano. Miraría a qué hora apareció, cuándo se vio por última vez y, si están disponibles, el nombre y el posible fabricante. Si entra por cable, la pista cambia: puedo ver por qué toma del router llega y si hay un switch detrás.

«Intruso» puede ser el móvil de una visita, uno de los míos que ha cambiado de dirección privada o un invitado al que se le ha caducado el permiso. Por eso no le corto la conexión automáticamente. Tampoco lo dibujo sentado en la silla del despacho. Sé **a qué router se ha conectado**, no en qué habitación está.

## Que los seis nodos sigan conectados por cable

Vuelvo al móvil del principio. En una instalación como la mía hay que distinguir dos tramos. El primero va del móvil al nodo del despacho. El segundo une ese nodo con el resto de la red. A este último se le suele llamar *backhaul*.

He repartido los ASUS por las cuatro plantas para que los aparatos tengan un punto de acceso cerca. Si luego el propio nodo tiene que enlazar por wifi con otro que está en una planta distinta, vuelvo a depender de la distancia, las paredes y los forjados. Y esta vez comparten ese enlace **todos los clientes de ese nodo**.

Prefiero que el despacho siga funcionando por wifi a quedarme sin conexión. Lo que no quiero es que se quede así sin enterarme.

Por eso, en cada lectura, `jcho-red` comprueba por dónde ve cada uno de los seis nodos al principal. En mi resumen hay tres respuestas posibles:

| Estado del enlace | Qué significa en mi instalación |
|---|---|
| **Por cable** | Es lo que espero en los seis nodos. |
| **Por wifi** | Lo destaca en amarillo aunque el nodo funcione. Reviso el recorrido del cable, incluidos los switches intermedios. |
| **Desconocido** | Faltan datos o se contradicen. Antes de ir a buscar un cable, compruebo si he podido leer el nodo. |

El estado de cada enlace también llega a Home Assistant. Es una comprobación periódica: no obliga al router a usar el cable y, si pierde el enlace y lo recupera entre dos lecturas, puede que no llegue a verlo.

## La red en árbol y en mapa

### El árbol: de qué depende cada nodo

En la pestaña *Tree* he ocultado los dispositivos para que se vean solo los routers y los switches. Busca el despacho, abajo, justo encima del garaje.

<figure class="cs-vista cs-zoom">
<input type="checkbox" id="cs-ampliar">
<label for="cs-ampliar">Ampliar el árbol</label>
<div tabindex="0" role="region" aria-label="Árbol de la red, desplazable al ampliar">
<img src="/blog/media/home-assistant-3d-network/arbol.webp" width="1170" height="1451" alt="El ASUS del salón enlaza desde LAN1 con un switch para la buhardilla y los dos dormitorios. De LAN3 sale la rama de la entrada, con otro switch para el despacho y el garaje." loading="lazy">
</div>
<figcaption>En el despacho pone «24 Wi-Fi · 0 wired». Y en la línea que llega al despacho pone «Wired». Las dos cosas son ciertas.</figcaption>
</figure>

Los 24 son los aparatos que usan el wifi del despacho. El cero dice que no hay clientes conectados a él por cable. Y el *Wired* de la izquierda dice que **el propio ASUS sí está conectado por cable**. Eso es precisamente lo que quería comprobar.

Para seguir su recorrido, sube por el árbol: el despacho y el garaje llegan a un mismo switch, conectado a la toma LAN1 del ASUS de la entrada. El de la entrada, a su vez, llega a la LAN3 del salón. La buhardilla y los dos dormitorios cuelgan de otro switch, en la LAN1 del salón.

Si fallan a la vez el despacho y el garaje, sé por dónde empezar. Y si el de la entrada sigue funcionando por cable, ya he acotado bastante el tramo que tengo que revisar.

<details markdown="1">
<summary>Cómo reconstruyo el árbol sin tener que dibujarlo a mano</summary>

Si le pregunto a un ASUS qué aparatos ve por el puerto que lo une al resto de la casa, la respuesta es, a grandes rasgos, el resto de la casa. Primero averiguo por qué puerto ve al principal. No doy por hecho que sea el que pone WAN.

Después comparo lo que ven los demás. Si por una misma boca llegan dos equipos físicos distintos y no hay otro ASUS en medio, en algún sitio se ha repartido ese cable. Ahí dibujo un *switch*. Repito el cálculo en cada lectura. Si muevo un nodo, el árbol cambia sin que tenga que editar un plano.

Es una deducción. No leo los puertos del switch. Si hay dos en cadena, pueden parecerme uno solo. Y si detrás solo hay un equipo activo, puede que ni me entere de que hay un switch.

</details>

### El mapa: qué tiene conectado cada uno

Con todos los dispositivos desplegados, el árbol se hace larguísimo. Para verlos de un vistazo prefiero este mapa. En el centro, los siete routers y sus enlaces. Alrededor, los equipos, agrupados por el router al que se conectan.

<figure class="cs-vista cs-mapa">
<input type="checkbox" id="cs-cables">
<label for="cs-cables">Seguir los dos cables</label>
<div>
<img src="/blog/media/home-assistant-3d-network/mapa.webp" width="1080" height="1080" alt="Mapa de jcho-red. Los routers del garaje y del despacho van al mismo switch de la entrada. De ahí, al ASUS de la entrada y al del salón." loading="lazy">
<svg viewBox="0 0 1080 1080" aria-hidden="true">
<g fill="none" stroke="#47efc0" stroke-width="8">
<path d="M814 415 618 319 810 673 M618 319 412 268 540 540"/>
<g fill="#0d1428">
<circle cx="814" cy="415" r="24"/><circle cx="810" cy="673" r="24"/>
<circle cx="412" cy="268" r="24"/><circle cx="540" cy="540" r="30"/>
<rect x="596" y="297" width="44" height="44" rx="8" fill="#ffbf4a" stroke="#ffbf4a"/>
</g>
</g>
<g fill="white" stroke="#0d1428" stroke-width="14" paint-order="stroke" text-anchor="middle" font-size="42" font-weight="700">
<text x="412" y="207">Entrada</text><text x="618" y="264" fill="#ffcf72">Switch</text>
<text x="540" y="634">Salón</text><text x="855" y="366">Despacho</text><text x="810" y="760">Garaje</text>
</g>
</svg>
</div>
<figcaption>El mapa de jcho-red, sin los nombres de los equipos. En el anillo exterior, los cuadrados van por cable y los círculos de colores, por wifi. El árbol, el mapa y la demo se capturaron en momentos distintos.</figcaption>
</figure>

Aquí el verde, el amarillo y el rojo de los clientes wifi indican la calidad de la señal. El gris lo reservo para los desconectados y el morado para los intrusos. Así puedo ver si tengo un aparato con mala señal o si tengo media rama en rojo. En el segundo caso, antes de ir aparato por aparato, miraría qué le pasa al nodo.

## Cómo sé si funciona el wifi de cada nodo

Mi malla AiMesh cambia automáticamente de canal varias veces al día. Lo normal es que ni me entere. Pero una noche, al pasar los siete ASUS del canal 9 al 7, **la banda de 2,4 GHz del router de la entrada se quedó colgada**. Todos los aparatos conectados a esa banda en ese nodo se quedaron sin conexión.

El ASUS seguía conectado por cable, respondía por SSH y las cámaras de 5 GHz funcionaban perfectamente. Para `jcho-red`, el router estaba en verde. Y cuando le pregunté al propio ASUS, me dijo que tenía cuatro clientes conectados en cada banda. Fíjate en la última columna:

| Banda | Conectados según el ASUS | Con actividad reciente |
|---|---:|---:|
| 2,4 GHz | 4 | **0** |
| 5 GHz | 4 | **4** |

De los once aparatos que echaba en falta, cuatro seguían figurando como conectados, alguno hasta con buena señal. Pero por ahí no pasaba tráfico. Reinicié el nodo y volvieron los once, en el mismo canal 7.

No quiero que Home Assistant me avise cada vez que la malla cambia de canal. Quiero que me avise **si después del cambio los aparatos se quedan sin conexión**.

Para detectar si vuelve a pasar, ahora `jcho-red` comprueba cada nodo y cada banda por separado. Compara qué aparatos suelen estar ahí, cuáles dice el ASUS que tiene conectados y de cuáles sigo teniendo noticias. No tuve que hacerles ni una consulta más a los routers. Ya guardaba esos datos.

Si de pronto varios de los habituales dejan de dar señales de vida, Home Assistant me avisa en el móvil. Mientras dura el fallo, `jcho-red` deja de actualizar la lista de habituales. Si no, una avería suficientemente larga acabaría convirtiéndose en lo normal.

## Las cámaras de seguridad, en directo

En los dos primeros vídeos de la casa, si había un coche en el garaje era porque una cámara lo estaba viendo y [Frigate](https://github.com/blakeblackshear/frigate) lo había reconocido. Para ver lo que veía la cámara tenía que irme a otro sitio.

Ahora puedo abrir cualquiera de las 13 cámaras de casa pinchando donde está montada. El vídeo me llega en directo al navegador por WebRTC. Puedo abrir varias a la vez y girar la casa, separar las plantas o quitar las paredes sin perder de vista los vídeos.

<figure><img src="/blog/media/home-assistant-3d-network/multicamara.webp" alt="Cuatro ventanas de vídeo simulado abiertas a la vez. Tres sobre la casa sin paredes y otra más pequeña en la esquina superior derecha." loading="lazy"><figcaption>El patio, la buhardilla y el salón. ¿Ves la cuarta, aparcada arriba a la derecha? La cámara se ha quedado fuera de plano. Su vídeo, no.</figcaption></figure>

Si amplío una ventana, tengo a mano los mandos que admita esa cámara: mirar a un lado y a otro, subir y bajar, acercar la imagen… Lo que los fabricantes llaman *PTZ*, por *pan, tilt, zoom*. También puedo volver a una posición que tenga guardada.

<figure class="cs-ptz"><img src="/blog/media/home-assistant-3d-network/mandos.webp" alt="Detalle de las flechas de movimiento y del zoom de la cámara del salón en el simulador." loading="lazy"><figcaption>Los mandos de la cámara del salón.</figcaption></figure>

Las cartas de ajuste son del [editor de demos](/blog/home-assistant-3d-house/#a-demo-editor). En modo simulado puedo enseñar las ventanas y los mandos sin retransmitir lo que pasa en casa ni mover las cámaras de verdad.

## La misma casa, tres redes

### Bluetooth: quién me oye

Mi móvil puede seguir conectado al ASUS de la entrada cuando ya estoy en el despacho. Por eso, aunque el router me dé una pista para buscar un desconocido, no lo uso para decidir en qué habitación estoy.

Para eso combino lo que oyen del móvil los 21 receptores Bluetooth de casa. En la demo, de cada persona salen cuatro líneas hacia los receptores que más han ayudado a situarla. Cuanto más gruesa es la línea, más ha contado ese receptor para el cálculo.

Prueba a quitarnos a nosotros dos y a poner las cosas.

<figure class="cs-vista cs-cambio">
<input type="checkbox" id="cs-objetos">
<label for="cs-objetos">Cambiar personas por AirTags</label>
<div>
<img src="/blog/media/home-assistant-3d-network/personas.webp" alt="Dos personas en el modelo: una en el dormitorio y otra en el despacho, con las líneas a los receptores Bluetooth." loading="lazy">
<img src="/blog/media/home-assistant-3d-network/airtags.webp" alt="Las personas dan paso a las chinchetas de los AirTags. En el sótano aparecen varias junto al coche y a la escalera." loading="lazy">
</div>
<figcaption>Dos capturas de la demo separadas por menos de un segundo. Mira lo que pasa junto al coche.</figcaption>
</figure>

Hay muchas más líneas. Somos dos, pero entre las llaves, la mochila, la maleta y demás cosas hay **once AirTags**.

Ya conté [cómo funciona mi motor de trilateración Bluetooth](/blog/bluetooth-trilateration/) y [lo que me costó convencerlo de que la llave del coche no vivía en el garaje](/blog/airtags-home-assistant/).

### Zigbee: la calidad de la ruta completa

Se hace de noche y enciendo la última red de la demo, la de Zigbee. Aquí las líneas vuelven a cambiar de significado.

Un sensor de movimiento a pilas manda un mensaje cuando pasa alguien. Para que me llegue a Home Assistant no hace falta que el sensor se entienda directamente con el coordinador, que es el punto de entrada de mi red Zigbee. Puede mandárselo a un vecino que haga de repetidor, este a otro y así hasta llegar al coordinador.

<figure><img src="/blog/media/home-assistant-3d-network/zigbee.webp" alt="La casa de noche, con las líneas de la malla Zigbee que cruzan las cuatro plantas y convergen en el sótano." loading="lazy"><figcaption>Las 23:30 en el reloj de la demo. Un coordinador, 47 repetidores y 60 dispositivos finales.</figcaption></figure>

De los 108 aparatos de la foto me he quedado con un sensor de movimiento Aqara. Estos son los tres tramos de su recorrido:

<figure class="cs-zigbee">
<div>
<span>Sensor</span><b>255</b><span>Repetidor</span><b>122</b><span>Repetidor</span><b>38</b><span>Coordinador</span>
</div>
<figcaption>Del sensor al coordinador. Los tres valores de calidad de enlace salen de los datos de la demo. En la casa se ve el resultado en color.</figcaption>
</figure>

El primer tramo tiene un 255 sobre 255. Mejor, imposible. El siguiente, 122. Y el último, **38**. Si miro solo cómo se lleva el sensor con su vecino, me quedo tan contento.

Para darle color al recorrido uso el peor tramo del que tengo datos. Por eso sale naranja. Si quisiera mejorarlo, antes de despegar el sensor de la pared me iría a mirar qué hay entre el último repetidor y el coordinador.

<details markdown="1">
<summary>Cómo leo el mapa Zigbee</summary>

Esos números son el *LQI* (*Link Quality Indicator*), un indicador de calidad de cada enlace. No son dBm ni porcentajes. La línea discontinua une un dispositivo final con su padre; las continuas, a los repetidores en el camino hacia el coordinador. El gris significa que me faltan datos. Es una foto de las rutas que conoce la red, no una traza de cada mensaje.

</details>

### Cambia de red sin mover la casa

He vuelto a poner la casa de día y he dejado quieta la cámara. Fíjate en el sótano, a la derecha del coche, y cambia de red.

<figure class="cs-capas">
<fieldset>
<legend class="sr-only">Red que se muestra en la casa</legend>
<input class="sr-only" type="radio" name="cs-red" id="cs-wifi" checked><label for="cs-wifi">Wi-Fi</label>
<input class="sr-only" type="radio" name="cs-red" id="cs-ble"><label for="cs-ble">Bluetooth</label>
<input class="sr-only" type="radio" name="cs-red" id="cs-zb"><label for="cs-zb">Zigbee</label>
<div><img src="/blog/media/home-assistant-3d-network/wifi.webp" alt="Los dispositivos se agrupan alrededor de los siete ASUS." width="1080" height="1080" loading="lazy"><p>¿A qué router se conecta cada aparato?</p></div>
<div><img src="/blog/media/home-assistant-3d-network/capa-bluetooth.webp" alt="De cada persona y cada AirTag salen líneas hacia los receptores que más han contribuido a situarlos." width="1080" height="1080" loading="lazy"><p>¿Quién me ha oído y ha ayudado a situarme?</p></div>
<div><img src="/blog/media/home-assistant-3d-network/capa-zigbee.webp" alt="Las rutas convergen en el coordinador del sótano, algunas a través de varios repetidores." width="1080" height="1080" loading="lazy"><p>¿Por dónde llega el mensaje de un sensor al coordinador?</p></div>
</fieldset>
</figure>

## ¿Y la envidia de UniFi?

Me sigue apeteciendo tener todo esto de serie. Sobre todo cuando actualizo el firmware de los ASUS y me toca comprobar que sigo pudiendo leer lo que necesito de los siete.

Pero para lo que quería hacer ya no tengo que abrir la web de ASUS. Si una conexión me llama la atención en la casa 3D, miro el histórico, elijo el nodo en `jcho-red` y compruebo el resultado.

<style>
.body details { border: 1px solid var(--border); border-radius: 16px; background: var(--tile2); padding: 0 20px; }
.body details[open] { padding-bottom: 18px; }
.body details > * + * { margin-top: 1em; }
.body summary { cursor: pointer; padding: 15px 0; font-weight: 700; color: var(--fg); }
.body .cs-ptz img { max-width: 454px; }
.cs-aviso > div { display: flex; justify-content: center; flex-wrap: wrap; gap: 10px; }
.body .cs-aviso img { max-width: 288px; margin: 0; }
.cs-vista, .cs-capas { text-align: center; }
.cs-vista input { width: 18px; height: 18px; vertical-align: middle; cursor: pointer; accent-color: var(--a1); }
.cs-vista label, .cs-capas label { display: inline-block; cursor: pointer; padding: 10px 6px; font-weight: 700; color: var(--fg); font-size: 15px; }
.cs-vista > div, .cs-capas fieldset > div { margin-top: 8px; }
.cs-mapa > div { position: relative; background: #0d1428; border-radius: 18px; }
.cs-mapa svg { position: absolute; inset: 0; width: 100%; opacity: 0; }
.cs-mapa img, .cs-mapa svg { transition: opacity .25s; }
.cs-mapa input:checked ~ div img { opacity: .19; }
.cs-mapa input:checked ~ div svg { opacity: 1; }
.cs-cambio input:checked ~ div img:first-child, .cs-cambio input:not(:checked) ~ div img + img { display: none; }
.cs-capas fieldset { border: 0; min-width: 0; }
.cs-capas label { padding: 10px clamp(6px, 2vw, 20px); border-radius: 12px; background: var(--tile2); }
.cs-capas input:checked + label { background: #5345cf; color: white; }
.cs-capas input:focus-visible + label { outline: 2px solid var(--a1); outline-offset: 2px; }
.cs-capas fieldset > div { display: none; }
#cs-wifi:checked ~ div:nth-of-type(1), #cs-ble:checked ~ div:nth-of-type(2), #cs-zb:checked ~ div:nth-of-type(3) { display: block; }
.cs-capas p { margin-top: 10px; color: var(--fg); font-weight: 650; }
.cs-zoom > div { overflow: auto; border-radius: 18px; }
.cs-zoom input:checked ~ div { max-height: 75vh; }
.cs-zoom input:checked ~ div img { width: auto; max-width: none; }
.cs-zigbee > div { display: grid; align-items: center; padding: 24px 12px; background: var(--tile2); border: 1px solid var(--border); border-radius: 18px; text-align: center; font-size: 14px; font-weight: 650; }
.cs-zigbee > div { grid-template-columns: auto 1fr auto 1fr auto 1fr auto; gap: 6px; }
.cs-zigbee b { padding: 3px; border-radius: 8px; color: #101629; font: 700 16px var(--mono); background: #56e0b2; }
.cs-zigbee b:nth-of-type(2) { background: #f8d96c; }
.cs-zigbee b:last-of-type { background: #ffa85e; }
@media (max-width: 640px) {
  .cs-vista label, .cs-capas label { font-size: 14px; }
  .cs-zigbee > div { grid-template-columns: 1fr; justify-items: center; }
  .cs-zigbee b { width: 56px; }
}
</style>
