# Forja de Mundos

Generador de mapas de planetas, lunas, gigantes gaseosos, estrellas y agujeros negros a partir de una semilla: con la misma semilla y los mismos ajustes siempre sale el mismo mundo.
Pensado para roleplay de ciencia ficción y fantasía.

**[Úsalo en el navegador](https://nothngsnull.github.io/forja-de-mundos/)** · **[Descarga la app para Windows](https://nothngsnull.github.io/forja-de-mundos/descargar.html)**

[![Planeta con continentes verdes, océanos, nubes y un ancho anillo a su alrededor](img/portada.webp)](https://nothngsnull.github.io/forja-de-mundos/)

## Qué puedes hacer

| | |
|:---:|:---:|
| ![La misma zona en cuatro mapas: como se vería desde el espacio, por naciones, por biomas y por altura](img/mapas.webp) | ![Mapa político con varios países de distinto color, sus capitales, ciudades y lagos con nombre](img/naciones.webp) |
| Cuatro mapas de cada mundo | Naciones con gobierno, tecnología y fronteras |
| ![Estrella amarilla con manchas, rodeada por un anillo artificial de paneles](img/dyson.webp) | ![Agujero negro con un disco de gas brillante alrededor](img/agujero.webp) |
| Estrellas con megaestructuras de Dyson | Agujeros negros con su disco |

- La semilla trae el terreno y los nombres. El agua, la temperatura (o la distancia a su estrella) y la vida las decides tú: cada bioma ocupa justo el porcentaje que le pides, y la app te avisa si algo no sería realista.
- Colores del agua, de la atmósfera, de los árboles y de la vegetación; nubes, ríos y lagos.
- Cuatro mapas de cada mundo, con su leyenda: normal, naciones (político), biomas y relieve.
- Naciones con gobierno y nivel tecnológico: puedes renombrarlas, crear las tuyas y pintar sus fronteras sobre el mapa.
- Estrellas con megaestructuras de Dyson, y agujeros negros con su disco.
- Gigantes gaseosos con bandas, tormentas y anillos.
- Núcleo e interior del planeta, con avisos de realismo físico.
- Estilos realista, atlas o pergamino, y vista 3D con corte del interior.
- Exporta el mapa en PNG y el modelo 3D (.glb, .obj y .stl para impresión 3D).

![Un mismo mapa dividido en tres partes, cada una dibujada en un estilo distinto: realista, atlas y pergamino](img/estilos.webp)

Todo funciona en el navegador, sin instalar nada: `index.html` es la portada, `crear.html` pregunta qué quieres crear y `editor.html` es el editor.

## App de PC

También hay una app para Windows. Hace lo mismo sin conexión a internet, guarda tus mundos en una carpeta de tu PC y además los junta en sistemas solares: una o dos estrellas (o agujeros negros) al centro, con planetas y lunas que dan vueltas en 3D.
Se descarga desde la página: https://nothngsnull.github.io/forja-de-mundos/descargar.html

| | |
|:---:|:---:|
| ![Estrella con cuatro planetas a su alrededor, uno de ellos con anillos](img/sistema.webp) | ![La página «Mis mundos» de la app, con varios mundos guardados y sus imágenes](img/app.webp) |
| Sistemas solares en movimiento | Tus mundos, guardados en una carpeta |

## Novedades de la versión 1.14.0

- «Deshacer» y «Rehacer» en el editor, con dos botones sobre el mapa o con Ctrl + Z y Ctrl + Y. Sirven para cualquier cambio del mundo, también para la semilla al azar y las fronteras pintadas. Se recuerdan los últimos 40 cambios, hasta que abres otro mundo.
- Junto a cada control que cambiaste aparece una flechita: devuelve solo ese a su valor original, sin tocar los demás.
- «Solo el mapa» esconde los controles, y el mapa llena la ventana. Vuelves con el mismo botón o con Esc.
- El botón «?», junto al título, muestra los atajos del teclado y los gestos.
- En el celular el mapa se queda arriba mientras mueves los controles, así ves de inmediato qué cambia. Con el teléfono acostado, el mapa va a un lado y los controles al otro.
- En la página, un solo botón «Guardar» te pregunta si quieres la imagen del mapa o el modelo 3D.
- En la app de PC, «Mis mundos» busca por nombre, ordena por fecha o por nombre, cambia nombres y duplica. Un mundo que cambia de nombre sigue unido a los sistemas solares que lo usan.
- Corregido en los sistemas con dos soles: ahora se ve que los dos giran alrededor de un punto entre ambos. Antes, si uno pesaba mucho más, parecía quieto y el otro daba vueltas como un planeta.

Lo que trajo cada versión anterior está en https://nothngsnull.github.io/forja-de-mundos/actualizaciones.html
