# Forja de Mundos

Generador de mapas de planetas, lunas, gigantes gaseosos, estrellas y agujeros negros a partir de una semilla: con la misma semilla y los mismos ajustes siempre sale el mismo mundo.
Pensado para roleplay de ciencia ficción y fantasía.

**Úsalo aquí:** https://nothngsnull.github.io/forja-de-mundos/

- La semilla trae el terreno y los nombres. El agua, la temperatura (o la distancia a su estrella) y la vida las decides tú: cada bioma ocupa justo el porcentaje que le pides, y la app te avisa si algo no sería realista.
- Colores del agua y de la atmósfera, nubes, ríos y lagos.
- Cuatro mapas de cada mundo, con su leyenda: normal, naciones (político), biomas y relieve.
- Naciones con gobierno y nivel tecnológico: puedes renombrarlas, crear las tuyas y pintar sus fronteras sobre el mapa.
- Estrellas con megaestructuras de Dyson, y agujeros negros con su disco.
- Gigantes gaseosos con bandas, tormentas y anillos.
- Núcleo e interior del planeta, con avisos de realismo físico.
- Estilos realista, atlas o pergamino, y vista 3D con corte del interior.
- Exporta el mapa en PNG y el modelo 3D (.glb, .obj y .stl para impresión 3D).

Todo funciona en el navegador, sin instalar nada: `index.html` es la portada, `crear.html` pregunta qué quieres crear y `editor.html` es el editor.

## Novedades de la versión 1.5.0

- La semilla es ahora el terreno: cada palabra trae sus propios continentes, montañas y nombres. El agua, el clima y la vida los decides tú, y siguen como los dejaste aunque pruebes otra semilla.
- El panel va en orden: terreno, clima, vida y naciones. Cada paso puede cambiar los que vienen después, nunca los anteriores.
- Cada bioma ocupa justo el porcentaje que le pides, y lo mantiene aunque cambies el clima. Los que están en «Auto» se reparten el resto. Ninguno aparece por su cuenta: si eliges «Sin vida», así se queda.
- La temperatura se lee en grados y también como distancia a su estrella, y ahora el mapa la sigue de verdad: con mucho frío se congelan hasta los mares, con mucho calor queda un desierto, y sin agua no crece nada solo.
- Puedes pedir lo que quieras, aunque no sea realista. Cada paso te avisa qué no podría existir y por qué.
- Los mundos y los códigos que ya tenías se ven igual que antes. Solo toman el terreno y el clima nuevos si les cambias la semilla. Si escribes en un mundo nuevo una semilla que ya usabas, sale con su terreno nuevo.
- Desde la versión 1.4.0 hay cuatro mapas del mismo mundo: normal, naciones, biomas y relieve, cada uno con su leyenda. Las fronteras se pintan sobre el de naciones.
- Desde la versión 1.3.0, «Crear» te pregunta primero qué quieres crear, y la app recuerda por separado el último planeta, la última estrella y el último agujero negro. Si creas otro, un botón bajo la semilla te devuelve al anterior.
- Desde la versión 1.2.2, «Copiar código» incluye siempre tu último cambio. Antes no lo hacía si lo último que habías movido era la forma 3D o el color de los anillos: si compartiste un código así, vuelve a copiarlo.
- Desde la versión 1.2.1, «Alta calidad» no cambia el mapa político. Por eso, si guardaste un mundo en alta calidad con una versión más antigua, sus países y varios nombres cambian al abrirlo. El terreno y las fronteras que pintaste se mantienen.
