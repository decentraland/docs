---
description: Todas las verificaciones que el Builder ejecuta sobre wearables y emotes, y cómo corregir lo que encuentra.
---

# Revisión automática

El Builder revisa cada wearable y cada emote según las reglas de esta página. Mide los archivos, así que recibes el resultado en minutos.

## Cuándo se ejecutan las verificaciones

1. **Cuando subes un ítem y antes de que pagues.** El Builder revisa el modelo 3D, la animación y la miniatura en tu navegador. Ves el resultado en cada ítem, y otra vez cuando haces clic en **Publish Collection**.
2. **Después de que publicas.** Una revisión automática ejecuta todas las verificaciones de esta página, incluidas las que renderizan el ítem sobre el avatar. Tarda unos 5 minutos.
3. **Aprobación.** Una colección que pasa la revisión automática, sin errores, se aprueba automáticamente, aunque tenga advertencias. Algunas colecciones igual van a un curador del [Comité de Curación](curation-committee.md), que las aprueba o pide correcciones: consulta [Publishing Collections](publishing-collections.md#4-curator-review).

Consulta [Publishing Collections](publishing-collections.md) para ver todo el proceso.

## Errores y advertencias

Cada hallazgo te dice qué está mal, en qué archivo, el valor que se midió, el límite y cómo corregirlo.

| Resultado       | Qué significa                                                                                      |
| --------------- | -------------------------------------------------------------------------------------------------- |
| **Error**       | El ítem rompe una regla. Corrígelo para que la colección pueda avanzar.                            |
| **Advertencia** | El ítem puede tener un problema. No detiene la colección, y la mayoría de las advertencias no detienen su aprobación automática, pero conviene revisarlo. Consulta [qué colecciones van a un curador](publishing-collections.md#4-curator-review). |

{% hint style="warning" %}
Las verificaciones que renderizan el ítem, leen sus archivos completos o revisan su código se ejecutan **después** de que pagas la tarifa de publicación, y pueden encontrar errores. La tarifa no se reembolsa. Corrige los ítems y pide la revisión otra vez: no pagas una segunda vez.
{% endhint %}

Si crees que la revisión automática marcó un ítem por error, haz clic en **Request curator review** y un curador lo revisa en su lugar.

## Límites de la revisión automática

* Puedes ejecutar hasta **5 revisiones automáticas por día**, contando todas tus colecciones. La cuenta se reinicia a las 00:00 UTC. Después de eso, puedes esperar o pedir la revisión de un curador.
* La revisión automática revisa hasta **50 ítems** a la vez. Una colección con más ítems va a un curador.
* Los [Linked Wearables](../wearables/linked-wearables.md) no pasan por la revisión automática. Los revisa un curador.

## Qué sigue revisando un curador

La revisión automática no juzga si el contenido es tuyo para publicarlo ni si es apropiado. Cuando una colección llega a un curador, el curador revisa que respete la [Content Policy](https://decentraland.org/content/): sin copias del trabajo de otros creadores, sin uso de propiedad intelectual sin permiso y sin contenido ofensivo. El curador también evalúa sus advertencias.

## Archivos e información del ítem

El Builder revisa la miniatura cuando subes el ítem y antes de que pagues. Las demás verificaciones de este grupo se ejecutan en la revisión automática, después de que publicas la colección.

### Formato de archivo {#file-format}

Los wearables se deben exportar como un solo archivo .glb (un .gltf también funciona cuando todo está embebido en él). Los ítems de eyebrows, eyes y mouth son imágenes PNG con fondo transparente en lugar de un modelo 3D.

* **Resultado:** Error. Advertencia cuando el tamaño de una imagen de eyebrows, eyes o mouth no es una potencia de dos.
* **Cómo corregirlo:** En Blender: File → Export → glTF 2.0, formato 'glTF Binary (.glb)'. Para eyebrows/eyes/mouth, exporta un PNG cuadrado con fondo transparente.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Validez del glTF {#gltf-valid}

El archivo 3D debe ser válido y legible. El motor no puede cargar exportaciones corruptas o incompletas.

* **Resultado:** Error.
* **Cómo corregirlo:** Vuelve a exportar el modelo desde Blender: el archivo está corrupto o se cortó a mitad de la exportación. Si sigue fallando, vuelve a importar el .glb en una escena nueva de Blender para encontrar qué se rompe.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Metadata {#metadata}

La información del ítem (nombre, categoría, rarity) debe estar completa y ser válida.

* **Resultado:** Error. Una diferencia entre la información que ingresaste y la que está dentro del archivo es una advertencia.
* **Cómo corregirlo:** Completa el nombre, la categoría y la rarity del ítem en el Builder. Si subiste un .zip con un archivo wearable.json o emote.json, corrige el campo que nombra el hallazgo.
* **Más información:** [Uploading Wearables](../manage-collections/uploading-wearables.md#properties)

### Representations {#representations}

El ítem debe incluir un modelo para los body shapes que soporta, y cada archivo listado debe estar presente en lo que subiste.

* **Resultado:** Error.
* **Cómo corregirlo:** Asegúrate de que cada body shape que el ítem soporta tenga su archivo de modelo. En el Builder, abre el ítem y agrega la representation que falta, o sube el ítem otra vez.
* **Más información:** [Uploading Wearables](../manage-collections/uploading-wearables.md#adding-another-representation)

### Tamaño de archivo {#file-size}

El ítem completo, con el modelo, la miniatura y la imagen de rarity incluidos, debe quedar por debajo de 3 MB (9 MB para skins) para que cargue rápido en el mundo.

* **Resultado:** Error.
* **Cómo corregirlo:** Primero reduce las texturas (es lo que más ayuda): llévalas a la mitad (1024×1024 → 512×512) y vuelve a hornearlas. Luego elimina la geometría que no se usa y fusiona las mallas duplicadas. La miniatura y la imagen de rarity también cuentan para el límite.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Miniatura {#thumbnail}

La miniatura es la imagen de vista previa que se muestra en el marketplace y en el backpack: un PNG cuadrado con fondo transparente, de hasta 1024×1024 y 1 MB, los mismos límites que aplica el catalyst.

* **Resultado:** Error cuando la miniatura falta, no es un PNG, o supera 1024x1024px o 1 MB. Advertencia cuando no es cuadrada o su fondo no es transparente.
* **Cómo corregirlo:** Exporta un PNG cuadrado de 1024×1024 como máximo con fondo transparente (en Blender: renderiza con Film → Transparent; en Photoshop/GIMP: elimina la capa de fondo antes de guardar).
* **Más información:** [Uploading Wearables](../manage-collections/uploading-wearables.md#custom-thumbnails)

### Nombre y descripción {#name-description}

Los nombres tienen un límite de 32 caracteres y las descripciones de 64, y ninguno puede contener el carácter ':'. Un ítem puede tener hasta 20 tags.

* **Resultado:** Error.
* **Cómo corregirlo:** Acorta el nombre (máximo 32 caracteres) o la descripción (máximo 64), elimina cualquier carácter ':' y deja como máximo 20 tags.
* **Más información:** [Uploading Wearables](../manage-collections/uploading-wearables.md#description)

### Categoría {#category}

El ítem debe declarar una categoría válida (hat, upper body, feet…). Los body shapes base no se pueden publicar como wearables.

* **Resultado:** Error.
* **Cómo corregirlo:** Elige en el Builder un slot de wearable válido (hat, upper body, feet…) o una categoría de emote válida (dance, fun, greetings…). Los body shapes base no se pueden publicar.
* **Más información:** [Uploading Wearables](../manage-collections/uploading-wearables.md#category)

### Integridad del contenido {#content-integrity}

El hash de cada archivo subido debe coincidir con su contenido. Eso prueba que nada se alteró ni se corrompió después de exportar.

* **Resultado:** Error.
* **Cómo corregirlo:** Sube el ítem otra vez. Un archivo cambió después de que se armó el ítem.
* **Más información:** [Uploading Wearables](../manage-collections/uploading-wearables.md#uploading-your-file)

### Limpieza del glTF {#gltf-hygiene}

El modelo no debe incluir cámaras, luces ni extensiones no soportadas: el motor las ignora y solo suman peso.

* **Resultado:** Error para cámaras, luces y extensiones requeridas que no están soportadas. Advertencia para otras extensiones desconocidas.
* **Cómo corregirlo:** Elimina las cámaras y las luces de la escena antes de exportar (o desmarca 'Cameras' y 'Punctual Lights' en el panel de exportación glTF de Blender). Desactiva las extensiones de material no soportadas.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Smart wearable {#smart-wearable}

Los smart wearables deben incluir un paquete de escena completo, pedir solo permisos permitidos y mantener el video de vista previa por debajo de 250 MB.

* **Resultado:** Error para una escena incompleta, un archivo vacío o un video que supera el límite. Advertencia para un permiso fuera del conjunto permitido.
* **Cómo corregirlo:** Incluye el paquete de escena completo (scene.json + código), pide solo permisos permitidos y mantén el video de vista previa por debajo de 250 MB.
* **Más información:** [Smart Wearables](../../sdk7/projects/smart-wearables.md)

## Modelo 3D

Estas verificaciones se ejecutan sobre los wearables: cuando subes el ítem, antes de que pagues, y otra vez en la revisión automática. Los ítems de eyebrows, eyes y mouth son imágenes, así que las verificaciones de malla no se les aplican.

### Cantidad de texturas {#texture-count}

Los modelos pueden usar 2 texturas como máximo (5 para skins).

* **Resultado:** Error.
* **Cómo corregirlo:** Hornea tus texturas en un solo atlas (Blender: UV → Pack Islands, luego hornea todos los materiales en una imagen) para que el modelo referencie 2 imágenes como máximo.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#base-materials-and-textures)

### Tamaño de texturas {#texture-size}

Las texturas deben ser cuadradas y de 1024×1024 pixels como máximo.

* **Resultado:** Error cuando una textura supera el límite o no es cuadrada. Advertencia cuando su tamaño no es una potencia de dos.
* **Cómo corregirlo:** Cambia el tamaño de la textura a 1024×1024 o menos y hazla cuadrada: vuelve a hornearla o escálala en cualquier editor de imágenes.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#base-materials-and-textures)

### Formato de texturas {#texture-format}

Las texturas deben ser imágenes PNG o JPEG estándar de 8 bits.

* **Resultado:** Error.
* **Cómo corregirlo:** Convierte la textura a PNG o JPEG de 8 bits. En la configuración de imagen de Blender elige 'RGBA 8-bit'. Los formatos de 16 bits y los formatos exóticos no están soportados.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#base-materials-and-textures)

### Maps de textura {#texture-maps}

Solo se soportan las texturas de color base, emisión y alpha. El renderer de avatares ignora los maps de normal, roughness, metallic y occlusion: no se ven en el mundo y solo suman tamaño de archivo. Son una advertencia, no un rechazo.

* **Resultado:** Advertencia.
* **Cómo corregirlo:** Elimina los maps de normal, roughness, metallic y occlusion: el renderer de avatares los ignora. Hornea en la textura de color base cualquier detalle que quieras conservar.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#base-materials-and-textures)

### Cantidad de materiales {#material-count}

Los modelos pueden usar 2 materiales como máximo, o 3 cuando uno de ellos es emisivo o transparente (5 para skins), sin contar el material de piel (AvatarSkin_MAT).

* **Resultado:** Error.
* **Cómo corregirlo:** Fusiona materiales: une las mallas y asigna un material compartido con una textura de atlas. Como máximo 2 materiales, o 3 cuando uno es emisivo o transparente (5 para skins), sin contar el material de piel (cualquier material con "skin" en su nombre, como AvatarSkin_MAT).
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#base-materials-and-textures)

### Nombres de materiales y mallas {#material-names}

El material que muestra piel debería llamarse AvatarSkin_MAT para que el motor pueda teñirlo con el color de piel del jugador. El motor tiñe cualquier material con "skin" en su nombre, así que una copia como AvatarSkin_MAT.001 también funciona.

* **Resultado:** Error para una malla que usa un nombre reservado. Advertencia para un skin sin material de piel.
* **Cómo corregirlo:** Renombra el material que muestra piel a 'AvatarSkin_MAT' para que el motor pueda teñirlo. Evita los patrones reservados de nombres de malla (_mouth, _eyebrows, _eyes) en ítems que no son faciales.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#base-materials-and-textures)

### Cantidad de triángulos {#triangle-count}

Cada categoría tiene un presupuesto de triángulos (por ejemplo 1,500 para upper body, 500 para eyewear). Ocultar otras categorías suma su presupuesto al tuyo: ocultar las manos base suma 500, y un ítem que oculta toda la cabeza puede llegar a 4,000. Un skin mantiene su propio presupuesto (5,000) sin importar lo que oculte. Hasta un 10% por encima del presupuesto es una advertencia. Más que eso se rechaza.

* **Resultado:** Advertencia hasta un 10% por encima del presupuesto. Error por encima de eso.
* **Cómo corregirlo:** Reduce la geometría en Blender: agrega un modificador Decimate, elimina las caras que nunca se ven (dentro del cuerpo) y pasa los detalles pequeños a las texturas. Ocultar otros slots suma su presupuesto al tuyo, excepto en los skins.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Bounding box {#bounding-box}

El modelo debe caber dentro de los límites del avatar: 2.42 m de alto, 2.42 m de ancho, 1.4 m de profundidad.

* **Resultado:** Error.
* **Cómo corregirlo:** Reduce la escala del modelo para que quepa en los límites del avatar (2.42 × 2.42 × 1.4 m) y aplica la escala (Ctrl+A en Blender). Revisa que las unidades de exportación sean metros.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Esqueleto {#skeleton}

El modelo debe tener rig sobre el esqueleto estándar del avatar (62 huesos con nombre). Los huesos renombrados, faltantes o auxiliares sobrantes rompen el ítem en el mundo.

* **Resultado:** Error.
* **Cómo corregirlo:** Haz el rig sobre el esqueleto oficial: importa Avatar_File.blend del Blender toolkit y haz el skinning a esos huesos sin renombrarlos. Elimina los huesos auxiliares '_end' sobrantes antes de exportar.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#skin-weighting)

### Pesos de huesos {#bone-weights}

Cada vértice puede ser influenciado por 4 huesos como máximo, y sus pesos deben sumar 1. Cualquier otra cosa se deforma mal durante la animación.

* **Resultado:** Error para más de 4 huesos por vértice o pesos que no suman 1. Advertencia para vértices sin pesos.
* **Cómo corregirlo:** En Weight Paint de Blender: Weights → Limit Total (4), luego Weights → Normalize All. Vuelve a revisar cualquier vértice que nombre el hallazgo.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#skin-weighting)

### Geometría de manos {#hands-geometry}

Los accesorios de mano deben tener skinning a los huesos de la mano: ítems que se llevan puestos, como guantes, no ítems que se sostienen, como espadas.

* **Resultado:** Advertencia.
* **Cómo corregirlo:** Haz el skinning del accesorio a los huesos de la mano (Avatar_RightHand / dedos) para que se mueva con la mano. Los props que se sostienen, como las espadas, no son wearables.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#hands)

### Hides/replaces {#hides-replaces}

La lista de hides (Overrides en el Builder) dice qué slots y partes del cuerpo desaparecen cuando el ítem está puesto. Un ítem no puede ocultar su propia categoría, así que esa entrada no hace nada. Un skin reemplaza todo el avatar: el motor oculta debajo de él el cuerpo, el cabello, el vello facial, la ropa, los zapatos y los accesorios de mano, pero una mask, eyewear, earring, tiara, ítem top-head, hat o helmet que el jugador también usa se sigue dibujando encima, salvo que el skin oculte esos slots. Los curadores piden que los skins los oculten todos.

* **Resultado:** Advertencia.
* **Cómo corregirlo:** En el Builder, abre el ítem, ve a Overrides y edita las dos listas (**Hidden base body parts** y **Hidden wearable categories**). Quita la categoría propia del ítem. Para un skin, en **Hidden wearable categories** selecciona mask, eyewear, earring, tiara, top head, hat y helmet (y todas las demás opciones que se ofrecen), luego guarda y publica otra vez.
* **Más información:** [Uploading Wearables](../manage-collections/uploading-wearables.md#overrides)

### Los hides coinciden con el modelo {#hides-coverage}

Ocultar una parte del cuerpo la quita del avatar. Un ítem que oculta la cabeza tiene que ser una cabeza (un casco que la encierra, una máscara completa): un sombrero o un ítem top-head que oculta la cabeza deja al avatar sin cabeza. Un ítem que oculta las manos tiene que modelar las dos manos: un top o unos pantalones que ocultan las manos dejan los brazos terminando en la muñeca. Y una prenda larga tiene que ocultar el slot que cubre: un vestido en el slot upper body que llega a la parte baja de las piernas sin ocultar el lower body deja que los pantalones o la falda que usa el jugador lo atraviesen.

* **Resultado:** Error cuando el ítem oculta la cabeza o las manos sin cubrirlas. Advertencia para un upper body largo que no oculta el lower body.
* **Cómo corregirlo:** En el Builder, abre el ítem y ve a Overrides. En **Hidden base body parts**, desmarca Head o Hands salvo que el modelo realmente las reemplace: un ítem de cabeza tiene que ir desde arriba del hueso de la cabeza hasta pasarlo hacia el cuello, y un ítem de manos necesita las dos manos modeladas, no una. Para un vestido, abrigo o jumpsuit que llega a la parte baja de las piernas, selecciona Lower body en **Hidden wearable categories** (y modela las piernas que deja visibles), o acorta la prenda.
* **Más información:** [Uploading Wearables](../manage-collections/uploading-wearables.md#overrides)

### Malla estática {#static-mesh}

Los modelos de wearables no deberían contener animaciones ni shape keys: el motor las ignora en los wearables, así que solo suman tamaño de archivo.

* **Resultado:** Advertencia.
* **Cómo corregirlo:** Elimina las animaciones y shape keys sobrantes antes de exportar un wearable (en Blender: quita las actions en el Dope Sheet y las shape keys en Object Data). Se ignoran en el mundo y solo suman tamaño de archivo.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Spring bones {#spring-bones}

Los spring bones (cabello, colas o aretes que rebotan) tienen un límite de 12 por ítem, con sus valores de física dentro de los rangos permitidos.

* **Resultado:** Advertencia para más de 12 spring bones. Error para un parámetro fuera de su rango.
* **Cómo corregirlo:** Mantén 12 spring bones como máximo (nombres que contienen 'springbone') y mantén stiffness/gravity/drag dentro de los rangos permitidos.
* **Más información:** [Uploading Wearables](../manage-collections/uploading-wearables.md#spring-bones)

### Versiones masculina y femenina {#representations-match}

Los avatares masculino y femenino difieren en el pecho, la cintura y las caderas. Las dos versiones de una prenda de upper body o lower body deberían quedar ubicadas sobre sus cuerpos de la misma manera: una mucho más alta, más baja o más grande que la otra suele ser una exportación rota, y los curadores devuelven las cinturas a la altura equivocada y las costuras de cadera rotas. El cabello, los sombreros y otros ítems pueden diferir según el cuerpo a propósito y no se comparan.

* **Resultado:** Advertencia.
* **Cómo corregirlo:** Ponle el ítem a los dos cuerpos base en la vista previa del Builder. Si una versión queda mucho más alta, más baja o más grande que la otra, corrige su escala o posición en tu herramienta 3D y súbela otra vez.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Deformación del skinning {#skin-deformation}

El avatar mueve tu malla con sus propios huesos. Si el archivo lista sus joints en otro orden que el esqueleto del avatar, se vinculó a una pose de esqueleto diferente, perdió sus pesos de un lado, o tiene una parte con pesos al hueso equivocado, la malla colapsa, se estira o muestra picos apenas el avatar se mueve, aunque se vea bien en Blender.

* **Resultado:** Advertencia o error, según el problema y cuánto de la malla esté afectado.
* **Cómo corregirlo:** Haz el rig sobre la armature oficial del Blender toolkit (Avatar_File.blend) sin mover, escalar ni reorientar sus huesos, y no apliques las transformaciones de la armature (Ctrl+A): los huesos del avatar mantienen su escala de 0.01. En Weight Paint, revisa que los dos lados estén pintados igual, que las partes pequeñas que cuelgan sigan el hueso de la pieza de la que cuelgan, y que los ítems de cabeza tengan sus pesos en Avatar_Head. Luego posa la armature (brazos abajo, brazos arriba, cabeza girada) y busca picos.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#skin-weighting)

## Emotes

Estas verificaciones se ejecutan sobre los emotes: cuando subes el ítem, antes de que pagues, y otra vez en la revisión automática.

### Duración {#duration}

Los emotes tienen un límite de 10 segundos (300 frames a 30 fps).

* **Resultado:** Error por encima de 10 segundos. Advertencia cuando el frame rate es menor a 25 o mayor a 35 fps.
* **Cómo corregirlo:** Recorta la animación a 10 segundos: 300 frames a 30 fps. Configura la escena a 30 fps y corta los keyframes posteriores al frame 300.
* **Más información:** [Creating Emotes](../emotes/creating-emotes.md#the-animation-length)

### Clips de animación {#animation-clips}

Un emote tiene una animación de avatar, más una animación de prop de la misma longitud si usa un prop, nombradas con la convención _Avatar/_Prop.

* **Resultado:** Error.
* **Cómo corregirlo:** Mantén exactamente una action de avatar (más una action de prop de la misma longitud si el emote tiene un prop) y nómbralas Name_Avatar / Name_Prop.
* **Más información:** [Creating Emotes](../emotes/creating-emotes.md#number-of-animations)

### Huesos animados {#bone-targets}

Las pistas de animación solo pueden apuntar a los huesos del avatar (o a los del prop). Las pistas que apuntan a cualquier otra cosa no se reproducen en el mundo.

* **Resultado:** Error.
* **Cómo corregirlo:** Elimina las pistas de animación que apuntan a mallas o a objetos que no son del avatar: solo se pueden animar los huesos del rig del avatar (y la armature del prop).
* **Más información:** [Creating Emotes](../emotes/creating-emotes.md#the-animation-specifications)

### Cierre del loop {#loop-seam}

Los emotes en loop deben empezar y terminar en la misma pose. Si no, el bucle salta a la vista en cada repetición.

* **Resultado:** Advertencia.
* **Cómo corregirlo:** Copia la pose del primer frame y pégala en el último frame para que el bucle cierre limpio (Blender: selecciona todos los huesos, Copy Pose en el frame 1, Paste en el último frame).
* **Más información:** [Creating Emotes](../emotes/creating-emotes.md#the-animation-specifications)

### Movimiento de la raíz {#root-motion}

La animación debe mantener al avatar dentro del área de animación: dentro del radio documentado desde su centro (el cilindro del archivo de referencia y del Builder) y cerca del suelo. Un poco más allá del radio es una advertencia. Más lejos se rechaza.

* **Resultado:** Advertencia cuando las caderas se alejan más de 1 m del centro o se desplazan más de 1 m hacia arriba o hacia abajo. Error por encima de 1.5 m del centro o de 4 m hacia arriba o hacia abajo.
* **Cómo corregirlo:** Mantén las caderas dentro del radio del área de animación desde su centro y cerca del suelo: elimina los keyframes que alejan al avatar caminando, o empieza el emote más cerca del centro.
* **Más información:** [Creating Emotes](../emotes/creating-emotes.md#the-animation-specifications)

### Nombres de clips {#clip-names}

Los nombres de animación usan palabras con mayúscula inicial separadas por guiones bajos (Capitalized_Words_With_Underscores), sin espacios ni caracteres especiales.

* **Resultado:** Error para un nombre que no empieza con mayúscula o que usa espacios o caracteres especiales. Advertencia para una palabra en minúscula.
* **Cómo corregirlo:** Renombra la action con el formato Capitalized_Words_With_Underscores, sin espacios ni caracteres especiales (por ejemplo 'Party_Dance_Avatar').
* **Más información:** [Creating Emotes](../emotes/creating-emotes.md#naming)

### Props {#props}

Los props de emotes tienen un límite de 3,000 triángulos, 2 materiales, 2 texturas y 62 huesos.

* **Resultado:** Error.
* **Cómo corregirlo:** Reduce el prop a 3,000 triángulos, 2 materiales y 2 texturas, y emparéntalo a una armature llamada 'Armature_Prop'.
* **Más información:** [Props and Sounds](../emotes/props-and-sounds.md#the-basics-and-limitations)

### Audio {#audio}

El audio de un emote debe ser .mp3 u .ogg, estar dentro del límite de tamaño y durar más o menos lo mismo que la animación.

* **Resultado:** Error para un formato que no es .mp3 ni .ogg, o para un audio de más de 3 MB. Advertencia cuando el audio y la animación difieren en más de medio segundo.
* **Cómo corregirlo:** Convierte el sonido a .mp3 u .ogg, recórtalo a la longitud de la animación y mantén el audio total por debajo del límite de tamaño.
* **Más información:** [Props and Sounds](../emotes/props-and-sounds.md#format-and-limitations-for-audio-clips)

### Outcomes sociales {#social-outcomes}

Los emotes sociales pueden definir hasta 3 outcomes, y cada uno apunta a una animación que existe en el archivo.

* **Resultado:** Error.
* **Cómo corregirlo:** Define 3 outcomes como máximo y haz que cada uno apunte a un clip de animación que exista en el GLB.
* **Más información:** [Creating Emotes](../emotes/creating-emotes.md#number-of-animations)

### Área de los props {#prop-area}

Los props se pueden mover libremente dentro del área de animación, un cubo de 4 x 4 x 4 m centrado en el avatar, pero no pueden salir de él en ningún momento del emote. Cuánto baja un prop por debajo del suelo no tiene límite.

* **Resultado:** Advertencia cuando un prop sale hasta 25 cm del cubo. Error cuando sale más, o cuando los props tienen demasiados vértices para medirlos.
* **Cómo corregirlo:** Abre la colección Animation_Area_Reference del avatar file en Blender, reproduce todo el clip y mueve o achica cada prop que sale del cubo. Un prop que espera afuera hasta aparecer tiene que tener escala 0 hasta entonces.
* **Más información:** [Creating Emotes](../emotes/creating-emotes.md#ground-reference-and-animation-area)

## Contenido

Esta verificación se ejecuta sobre cada textura y cada miniatura, en la revisión automática, después de que publicas la colección.

### Códigos QR {#qr-code}

Los códigos QR que se pueden escanear se rechazan: su destino puede cambiar después de la revisión.

* **Resultado:** Error. Advertencia cuando una imagen no se pudo revisar, por ejemplo porque es demasiado grande.
* **Cómo corregirlo:** Quita el código QR de la textura o de la miniatura. Los destinos de los QR pueden cambiar después de la revisión, así que se rechazan directamente.
* **Más información:** [Content Policy](https://decentraland.org/content-policy/)

## Revisión con renders

Para estas verificaciones el Builder renderiza el ítem sobre el avatar y mira las imágenes. Se ejecutan en la revisión automática, después de que publicas la colección.

### Se renderiza {#render-valid}

Antes de juzgar cualquier otra cosa, el ítem tiene que verse: un modelo que carga pero no dibuja nada (texturas que faltan, materiales rotos, escala incorrecta) está roto para todos los que se lo ponen.

* **Resultado:** Error cuando no se ve nada. Advertencia cuando el ítem se ve muy pequeño.
* **Cómo corregirlo:** Abre el GLB exportado en la vista previa del Builder o con la importación glTF de Blender. Si no muestra nada, vuelve a exportar con las texturas embebidas, los materiales asignados y la malla a escala de avatar (unos 2 m de alto). Si se ve pero diminuto, revisa su escala contra el avatar.
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Honestidad de la miniatura {#thumbnail-honesty}

La miniatura debería mostrar el ítem que las personas van a recibir de verdad, con la misma forma reconocible, los mismos colores, las mismas texturas y los props incluidos.

* **Resultado:** Advertencia.
* **Cómo corregirlo:** Vuelve a generar la miniatura a partir del ítem actual. Quita los accesorios o efectos que no están incluidos, y muestra su geometría y sus texturas reales en una vista clara.
* **Más información:** [Uploading Wearables](../manage-collections/uploading-wearables.md#custom-thumbnails)

### Calidad visual {#visual-quality}

Lo que los jugadores ven sobre el avatar tiene que verse bien: sin piel que atraviesa la prenda, sin partes estiradas o flotando, sin texturas que faltan ni caras al revés, y con un tamaño que se ajusta al cuerpo. Estos son los defectos que los curadores devuelven con más frecuencia.

* **Resultado:** Advertencia.
* **Cómo corregirlo:** Revisa el ítem en los dos body shapes en la vista previa del Builder: corrige el clipping ajustando la malla u ocultando la parte del cuerpo afectada, vuelve a asignar los pesos de los vértices estirados a los huesos correctos, embebe y asigna cada textura, voltea las normales invertidas y exporta a escala de avatar (unos 2 m de alto).
* **Más información:** [Creating Wearables](../wearables/creating-wearables.md#best-practices)

### Calidad visual de emotes {#emote-quality}

Un emote se juzga por cómo se ve en movimiento: las poses rotas, los pies que flotan o se hunden, un salto visible cuando hace loop, o un avatar que casi no se mueve son las cosas que los curadores devuelven.

* **Resultado:** Advertencia.
* **Cómo corregirlo:** Recorre el clip en Blender con el rig de avatar de Decentraland: mantén los pies sobre el plano del suelo, termina un clip en loop en la misma pose con la que empieza, termina un clip que se reproduce una vez cerca de la pose de reposo, y evita que la raíz se desplace.
* **Más información:** [Creating Emotes](../emotes/creating-emotes.md#best-practices)

## Código de smart wearables

Esta verificación se ejecuta sobre los smart wearables, en la revisión automática, después de que publicas la colección.

### Código del smart wearable {#smart-wearable-code}

Un smart wearable ejecuta su código en el cliente de cada jugador que lo usa. Ese código no debe dañar ni engañar a los jugadores (tomar sus datos, pedir firmas de wallet, ejecutar código de otro lugar, moverlos o abrir enlaces por su cuenta) y no debe mostrarles publicidad ni promociones.

* **Resultado:** Error para código malicioso o spam. El código que es demasiado grande o demasiado confuso para revisar va a un curador.
* **Cómo corregirlo:** Quita el código que señala el hallazgo. Limita el código de un smart wearable a su efecto: animaciones, sonidos, UI e interacciones que el jugador inicia. Declara en scene.json cada permiso que el código necesita.
* **Más información:** [Smart Wearables](../../sdk7/projects/smart-wearables.md)
