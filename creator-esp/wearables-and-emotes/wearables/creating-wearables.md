---
description: Tips y Directrices Para Crear Wearables de Decentraland
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/oPnXBby9S6MrsW83Y9qZ/wearables-and-emotes/wearables/creating-wearables
---

# Creating Wearables

![](../../.gitbook/assets/00_creating_wearables_banner.webp)

## Intro

Esta guía introduce los conceptos básicos para crear modelos 3D personalizados para wearables de Decentraland. Explica cómo funciona el sistema de avatar de Decentraland, e ilustra cómo modelar apropiadamente tus propios wearables.

_Nota: esta guía asume que ya tienes algún conocimiento básico a intermedio de modelado 3D. Si eres nuevo en el modelado 3D,_ [_comienza aquí_](https://docs.decentraland.org/creator/3d-modeling/3d-models/)_._

Antes de comenzar, descarga los archivos de ejemplo para mallas de referencia y texturas: [**Wearables Reference Models**](https://drive.google.com/drive/u/1/folders/12hOVgZsLriBuutoqGkIYEByJF8bA-rAU)

## El Sistema de Avatar de Decentraland

El "sistema de avatar" de Decentraland es la amplia colección de diferentes componentes corporales y subcomponentes que pueden ser decorados con wearables personalizados. Estos componentes son:

* Body shape
* Head
  * Head shape
  * Eyebrows
  * Eyes
  * Mouth
* Upper body
* Lower body
* Handwear
* Feet
* Accessories

### **Base Body Shape**

Después de descargar el archivo de ejemplo de avatar base, carga el modelo en tu editor 3D, como Blender.

Notarás que cada modelo contiene 8 mallas diferentes relacionadas con una armature. Estas mallas representan la cabeza, cejas, ojos, boca, parte superior del cuerpo, parte inferior del cuerpo, manos y pies. Puedes usar estos modelos de ejemplo como referencia y punto de partida para tu propio wearable personalizado.

Actualmente, hay dos formas de cuerpo: A o B.

![](../../.gitbook/assets/1_creating_wearables.webp)

### **Head**

![](../../.gitbook/assets/2_avatar_head.webp)

_La cabeza base incluye diferentes mallas adjuntas que pueden ser personalizables como wearables: Eyebrows, Eyes y Mouth funcionan como máscaras de transparencia renderizadas frente a la cara._

### **Upper Body**

![](../../.gitbook/assets/3_upper_body.webp)

_La parte superior del cuerpo, o torso, de un avatar. No incluye las manos._

### **Lower Body**

![](../../.gitbook/assets/4_lower_body.webp)

_La parte inferior del cuerpo incluye la pelvis y las piernas de un avatar._

### **Hands**

![](../../.gitbook/assets/54_hands.webp)

_Las manos son las mismas para Shape A y B, y comienzan en las muñecas de un avatar._

Para hacer guantes, anillos, relojes u otros accesorios de mano, consulta [Handwear](#handwear).

### **Feet**

![](../../.gitbook/assets/5_feet.webp)

_Los pies incluyen tobillos y pie._

{% hint style="warning" %}
**Importante: No modifiques los vértices "cortes/costuras" entre la cabeza, parte superior y parte inferior del cuerpo.**
{% endhint %}

Cada parte del cuerpo tiene tapas, haciéndolas "herméticas". Estas tapas existen para prevenir glitches desagradables si hay algún problema de clipping de animación debido a un mal skinning. Es mejor no eliminar estas tapas al editar la malla.

![](../../.gitbook/assets/14_body_parts.webp)

## Construyendo Modelos 3D para Wearables {#building-3d-models-for-wearables}

{% hint style="info" %}
**El Builder revisa estos límites por ti.** Cada ítem se mide cuando lo subes y otra vez cuando publicas su colección. Un **error** se debe corregir antes de poder publicar el ítem. Una **advertencia** no te detiene: decide un curador del [Comité de Curación](../publishing/curation-committee.md). Para ver la lista completa de verificaciones, consulta [Revisión automática](../publishing/automatic-review.md).
{% endhint %}

#### **Limitaciones de tris, materiales y texturas** {#tris-materials-and-texture-limitations}

Para asegurar que Decentraland funcione sin problemas para todos los jugadores, es importante crear modelos de wearables sin usar demasiados triángulos, materiales y texturas. El objetivo es mantener los modelos 3D tan simples como sea posible para que puedan ser fácilmente renderizados, sin sacrificar demasiado detalle.

**Triángulos**

Cada categoría tiene su propio presupuesto de triángulos:

| Categoría                                              | Triángulos |
| ------------------------------------------------------ | ---------- |
| hat, helmet, hair, upper body, lower body, feet        | 1,500      |
| mask, eyewear, earring, tiara, top\_head, facial hair   | 500        |
| accesorios de mano (hands\_wear)                        | 1,000      |
| skin                                                   | 5,000      |

Un ítem que supera su presupuesto hasta en un 10% recibe una advertencia. Más de un 10% por encima es un error.

{% hint style="warning" %}
**Wearable Tris Combiner:**

Si un wearable oculta otros slots, suma sus presupuestos al propio. Por ejemplo, un jumpsuit hecho como upper body que oculta el lower body tiene 1,500 + 1,500 = 3,000 triángulos.

* Ocultar las manos base suma 500 triángulos. Un accesorio de mano que reemplaza las manos tiene 1,000 + 500 = 1,500.
* Un ítem que oculta la cabeza suma los presupuestos de todos los slots de la cabeza (mask, eyewear, earring, tiara, top\_head, facial\_hair, hat, helmet y hair). Un helmet suma los presupuestos de los slots que oculta. En ambos casos el máximo es de 4,000 triángulos.
* Un skin siempre tiene 5,000 triángulos, sin importar lo que oculte.
{% endhint %}

**Texturas**

* No más de 2 texturas por wearable, o 5 para un skin. La textura del material de piel (AvatarSkin\_MAT) no cuenta.
* Las texturas deben ser cuadradas y de 1024x1024px o menos. Usa tamaños que sean potencia de dos (256, 512, 1024): otros tamaños reciben una advertencia.
* Las texturas deben ser imágenes PNG o JPEG de 8 bits por canal.

**Materiales**

* No más de 2 materiales por wearable, sin contar AvatarSkin\_MAT.
* Se permite un tercer material cuando uno de los materiales es emisivo o transparente, porque el color base, la emisión y el alpha no pueden compartir un material.
* Un skin puede usar hasta 5 materiales.

**Tamaño de archivo**

El ítem completo, incluidas su miniatura y su imagen de rarity, no puede superar los 3 MB, o 9 MB para un skin. Reducir las texturas es la forma más rápida de bajarlo.

#### Máximo Ancho, Alto y Profundidad de los Wearables

Hay un límite de distancia para los wearables para asegurar que no obstruyan la visibilidad de las pantallas de otros jugadores o invadan el espacio de la escena de manera excesiva.

La dimensión para los wearables no puede exceder:

> `Height: 2.42 m`, `Width: 2,42 m`, `Depth: 1,4 m`

![](../../.gitbook/assets/12_max_width_height.webp) ![](../../.gitbook/assets/13_max_depth.webp)

#### **Maps**

Los wearables de Decentraland actualmente soportan 3 tipos de maps, que son:

1. **Base Color**: Esta es la textura principal con los colores y detalles de tu modelo.
2. **Emission**: Este map es para las partes que brillan en tu modelo. El emission map va en un material separado específicamente para emisión.
3. **Alpha**: Este map es para manejar la transparencia. Usa el canal de opacidad de la textura. (_Siempre es preferible usar Alpha Clip en lugar de Alpha Blend, usando una textura en blanco y negro para el recorte_)

![](../../.gitbook/assets/6_maps.webp)

Debido a que el cliente de referencia de Decentraland usa un Toon Shader para los materiales de avatar, los demás maps se **ignoran**. No se ven en el mundo, pero igual cuentan para el límite de texturas y el tamaño de archivo:

* **Normal maps:** texturas usadas para simular detalles de alta resolución en modelos de bajo polígono codificando normales de superficie como valores RGB.
* **Roughness y metallic maps:** texturas usadas para definir la rugosidad y el aspecto metálico de la superficie de objetos 3D.
* **Occlusion maps:** texturas usadas para oscurecer las zonas que reciben menos luz.

Un ítem que incluye alguno de estos maps recibe una advertencia. Para conservar ese detalle en Decentraland, hornéalo en la textura de color base. Puedes encontrar más información sobre hornear texturas aquí: [https://docs.blender.org/manual/en/latest/render/cycles/baking.html](https://docs.blender.org/manual/en/latest/render/cycles/baking.html)

#### **Normals**

**El motor de Decentraland renderiza solo normales de un lado.** (Eso significa que un plano solo será visible desde un lado, el otro lado no se renderizará) Entonces, para asegurar que tu 3D esté absolutamente correcto con las normales podemos verificar eso de dos formas diferentes.

La primera es activar el "Backface culling" en la configuración de propiedades de Material, esta es una buena práctica para detectar normales invertidas, como en esta imagen:

![](../../.gitbook/assets/8_normals.webp) ![](../../.gitbook/assets/9_backface_culling.webp)

La segunda forma de verificar si las normales están bien es activando "Face orientation" en las opciones de superposición del viewport. Volverá tu modelo azul, pero no te preocupes. Las caras azules son las correctas y las rojas son las que necesitan ser corregidas, puedes encontrar esta opción aquí:

![](../../.gitbook/assets/10_normals_face.webp)

#### **Armature**

Recuerda no cambiar ninguna de las especificaciones, convenciones de nomenclatura, jerarquía o transformaciones de la armature dada. Cambiar cualquiera de estas hará que el wearable deje de funcionar en el cliente después de exportar.

![](../../.gitbook/assets/50_armature.webp)

Asegúrate de que la armature importada no tenga ningún hueso _end_ o _neutral_, de lo contrario el wearable no va a funcionar después de exportar al builder. Si estás importando un .fbx que tiene este problema puedes activar _**Ignore Leaf Bones**_ al importar la armature.

![](../../.gitbook/assets/53_ignore_leaf_bones.webp)

#### **Eyebrows, Eyes and Mouth**

Estas mallas funcionan con un shader transparente, por lo que no tienes que hacer nada aparte de crear tu propia textura png para el nuevo estilo de ceja, ojo o boca que deseas y colocarla correctamente en el mapa UV. Estas texturas deben ser cuadradas, de 1024x1024px o menos, y necesitan tener un canal alpha para transparencia. Una textura pequeña, como 256x256px, suele ser suficiente.

Aquí hay algunos ejemplos de texturas png:

![](../../.gitbook/assets/21_eyes.webp) ![](../../.gitbook/assets/22_eyebrows.webp) ![](../../.gitbook/assets/23_eyes_mask_uv.webp)

_Eyes y Eyebrows usan la misma malla y mapa UV._

![](../../.gitbook/assets/24_mouth.webp) ![](../../.gitbook/assets/25_mouth_mask_uv.webp)

_Malla y mapa UV de Mouth._

Para visualizar el resultado final necesitarás usar estos nodos (en Blender):

![](../../.gitbook/assets/26_eyes_nodes.webp) ![](../../.gitbook/assets/27_eyes_alpha.webp)

**Masks:** El Avatar Editor tiene diferentes opciones de color que los jugadores pueden elegir para personalizar sus avatares.

![](../../.gitbook/assets/28_eyes_tone.webp)

Estas elecciones de color se aplican a una máscara específica en el wearable.

![](../../.gitbook/assets/29_eyes_mask.webp) ![](../../.gitbook/assets/30_eyes_base.webp)

El área negra en la imagen de la izquierda (Eyes Mask) indica el área de la textura de la derecha (Eyes Base) que será coloreada. Es importante recordar que los iris siempre necesitan tener una escala de grises (si el iris es negro puro, el tinte no va a funcionar. Por el contrario, si el iris es blanco puro estaría completamente teñido por el color seleccionado usando el editor).

#### **Handwear**

Hay dos tipos de **Handwear** que puedes hacer bajo la misma categoría.

1. **Replacing Hands:**

![](../../.gitbook/assets/55_gloves.webp)

Si quieres crear handwear que reemplace ambas manos probablemente necesitarás sobrescribir la malla base _**hand**_. Haciendo eso, el límite para el wearable handwear sería 1500 tris.

2. **Hand Accessories:**

![](../../.gitbook/assets/56_dclwatch.webp)

También puedes crear accesorios de mano como relojes, pulseras, anillos, etc. En ese sentido, la mano no necesita ser sobrescrita y el límite es 1000 tris por ítem.

{% hint style="warning" %}
Nota: La categoría **handwear** es para accesorios de mano e ítems que reemplazan las manos. Todos deben seguir la armature del avatar con skinning apropiado: al menos la mitad del peso de skinning del ítem debe estar en los huesos de la mano (`Avatar_LeftHand`, `Avatar_RightHand` y los dedos). Un ítem que no tiene skinning a las manos, como una espada u otro prop sostenido en la mano, recibe una advertencia y un curador decide.

Un ítem solo puede ocultar las manos base (en el Builder, **Overrides > Hidden base body parts > Hands**) cuando modela las dos manos. Si no, los brazos del avatar terminan en la muñeca y el ítem recibe un error.
{% endhint %}

#### **Hair and Facial Hair**

Hay dos cosas importantes para recordar al crear wearables de cabello personalizados.

Primero, intenta seguir la forma de la cabeza. Siempre puedes referirte a la malla de cabeza proporcionada en los archivos de ejemplo si necesitas un lugar para comenzar.

![](../../.gitbook/assets/31_hair_base.webp)

Segundo, si quieres que los usuarios puedan cambiar el color del cabello o vello facial usando el editor de avatar, entonces necesitas pintar el cabello en escala de grises y usar "Hair" en el nombre del material (ejemplo "M\_Hair\_Short"). Si quieres incluir otro objeto que no esté influenciado por el tinte, simplemente no agregues esa convención de nomenclatura.

![](../../.gitbook/assets/32_hair_mat.webp) ![](../../.gitbook/assets/33_hair_tx.webp) ![](../../.gitbook/assets/49_tint_hair.webp)

_Los tonos más bajos de gris aparecerán más oscuros y los tonos más altos de gris aparecerán más brillantes, multiplicados por el color seleccionado por el usuario en el editor de avatar._

### **Base Materials and Textures**

Hay tres materiales básicos para modelos de avatar. Uno es el material usado para el wearable en sí, otro se usa para la piel y otro para las cejas, ojos y boca.

![](../../.gitbook/assets/15_avatar_skin_mat.webp)

Cada malla base viene con su propia textura de piel.

![](../../.gitbook/assets/16_Avatar_MaleSkinBase.webp) ![](../../.gitbook/assets/17_Avatar_FemaleSkinBase.webp)

La textura de piel está hecha en escala de grises para que permita al motor de renderizado teñir la piel del avatar usando el editor según la preferencia del usuario. Para poder teñir el color de piel usando el editor, el nombre del material debe ser _AvatarSkin\_MAT_.

![](../../.gitbook/assets/18_skin_tone.webp)

{% hint style="warning" %}
Importante: siempre preserva el mapeo UV para cualquier parte del cuerpo que esté expuesta por un wearable, como las piernas expuestas por shorts o faldas.
{% endhint %}

¡Puedes crear texturas personalizadas para tus wearables! Sin embargo, siempre es mejor usar un solo archivo de textura muy pequeño para cada wearable. ¡Usar la textura predeterminada AvatarWearable\_MAT proporcionada en los archivos de ejemplo garantizará que tus wearables sean eficientes!

![](../../.gitbook/assets/20_wearables_uv.webp)

{% hint style="warning" %}
Para prevenir activar shaders específicos de características faciales, no incluyas '\_mouth', '\_eyebrows' o '\_eyes' en el nombre de ninguna malla. Estos términos están reservados para características faciales, y usarlos inapropiadamente aplicará el shader equivocado a la malla.
{% endhint %}

✨ En caso de que quieras hacer tus propias texturas para el modelo recomendamos los siguientes addons para mejor UV Unwrapping:

**UVPacker**

UvPacker es un addon gratuito que te ayuda a empaquetar y organizar tus uvs con solo unos clics. Como Decentraland trabaja con texturas de hasta 1024x para los wearables, esta herramienta es una gran ayuda para crear mejores y más organizadas texturas.

Puedes descargar directamente desde el sitio web aquí:

[**https://www.uv-packer.com/download/**](https://www.uv-packer.com/download/)

**UVToolKit**

UvToolKit es un addon que te ayuda a expandir tus configuraciones y opciones de UV para crear grandes UVs en blender.

Aquí está el enlace para la descarga: [**https://alexbel.gumroad.com/l/NbMya**](https://alexbel.gumroad.com/l/NbMya)

### **Skin Weighting**

Skin weighting es el proceso de determinar qué huesos en el rigging del avatar afectan qué wearables durante una animación.

Al hacer skin weighting de nuestros nuevos wearables, hay varias consideraciones que necesitamos tener en cuenta.

Cada asset debe estar weighted al esqueleto completo. Por ejemplo, un asset de upper body se verá así al aplicar skin weights:

![](../../.gitbook/assets/34_rig.webp)

Los wearables que se encuentran en intersecciones entre partes del cuerpo deben estar completamente weighted al mismo hueso. Por ejemplo, en estas dos zonas verdes, los vértices en el cuello necesitan estar completamente weighted solo al hueso "Neck".

![](../../.gitbook/assets/35_head_cuts.webp)

#### **Key Bones**

Los huesos "clave" para usar al hacer skin weighting son:

**Head Bone:** para el cabello, aretes, tiaras, ojos, cejas, boca y cualquier accesorio que necesite seguir el movimiento de la cabeza.

**Neck Bone:** para los vértices de intersección de la cabeza principal y parte superior del cuerpo.

**Hips Bone:** para los vértices de intersección de la parte superior del cuerpo y parte inferior del cuerpo.

**Right Leg and Left Leg Bones:** para los vértices de intersección de la parte inferior del cuerpo y pies.

**Right Forearm and Left Forearm** para los vértices de intersección de las manos.

{% hint style="warning" %}
⚠️ **Hint**

* Recuerda, ¡puedes usar cualquier hueso para influenciar los vértices de cualquier malla! Por ejemplo, podrías crear una nueva malla de pie para un par de botas altas, y hacer skin weight de la parte superior de la bota a los "Leg Bones". O, podrías crear cabello largo y usar los huesos "Shoulder" o "Spine" para influenciar el cabello cuando el avatar se mueva.
* Siempre es recomendable mantener simetría de ambos lados del rig, izquierda y derecha deben tener influencias de huesos similares.
* Un vértice no puede ser influenciado por más de 4 huesos o joints, y sus pesos deben sumar 1. En el modo Weight Paint de Blender, usa **Weights > Limit Total** (4) y luego **Weights > Normalize All**.
* Cada vértice necesita pesos. Un vértice sin pesos queda fijo en su lugar mientras el avatar se mueve, y recibe una advertencia.
* Ten en cuenta exportar la armature exactamente como la proporcionada en la documentación. Si tiene otros huesos como _"\_end\_bones"_ o similar no va a funcionar en el cliente.
{% endhint %}

#### **Cómo revisa el Builder el skinning**

El Builder aplica el skinning a tu malla igual que el cliente de Decentraland y busca partes que se romperían cuando el avatar se mueve. La mayoría de estos problemas no se ven en Blender:

* **Huesos desconocidos o sobrantes.** Cada hueso al que la malla tiene pesos debe ser uno de los 62 huesos de la armature del avatar o un spring bone. Los huesos renombrados y los huesos _"\_end"_ o _"\_neutral"_ sobrantes son un error.
* **Armature modificada.** El cliente empareja los huesos por su posición en el archivo, no por su nombre. Una armature que fue movida, escalada, reorientada o reordenada hace que la malla colapse o muestre picos en el mundo. Usa la armature de los archivos de referencia tal como está, y no apliques sus transformaciones (Ctrl+A): los huesos del avatar mantienen su escala de 0.01.
* **Un lado sin pesos.** Cuando una malla es igual de ambos lados, sus pesos izquierdos y derechos deberían coincidir. La forma más rápida de corregirlo es volver a unir la malla a la armature: **Alt+P > Clear and Keep Transformation**, y luego **Ctrl+P > With Automatic Weights**. **Weights > Mirror** no funciona con los nombres de los huesos del avatar.
* **Partes que se estiran.** El Builder mueve los brazos, la cabeza, el torso y las piernas por poses estándar y mide cuánto se estiran los bordes de la malla. Las partes pequeñas que cuelgan deberían seguir el hueso de la pieza de la que cuelgan.
* **Ítems de cabeza.** Los sombreros, el cabello y otros ítems de cabeza deberían tener al menos la mitad de su peso en `Avatar_Head`.

Antes de exportar, posa la armature con los brazos abajo, los brazos arriba y la cabeza girada, y busca picos.

#### **Versiones masculina y femenina**

Cuando un wearable de upper body o lower body tiene un modelo diferente para cada body shape, ambos modelos deberían quedar ubicados sobre sus cuerpos de la misma manera. Si uno queda mucho más alto, más bajo o más grande que el otro, el ítem recibe una advertencia: por lo general es una exportación rota. Revisa el ítem en los dos body shapes en la vista previa del Builder.

#### **Exporting Wearables**

Al exportar wearables, asegúrate de que no haya otros huesos fuera de la Armature dada. Un problema común al importar armatures entre diferentes software es la aparición de huesos _"\_end"_ o _"\_neutral"_. Asegúrate de eliminar esos antes de exportar. De lo contrario, es muy probable que los wearables no funcionen en el cliente después.

![](../../.gitbook/assets/51_export_wearables.webp)

Para exportar el wearable, selecciona el objeto y luego la armature. Asegúrate de no exportar nada más, como cámaras, luces u objetos vacíos. Un archivo que incluye cámaras o luces recibe un error. En el panel de exportación glTF de Blender, desmarca **Cameras** y **Punctual Lights**.

A continuación, exporta el wearable en formato _glTF2.0_, como un solo archivo **.glb**. Un archivo **.gltf** también funciona cuando sus texturas y buffers están embebidos en él. Asegúrate de exportar solo el wearable con sus propiedades de skinning, y sin ninguna otra característica innecesaria como animación o shape keys. El motor las ignora en los wearables, así que solo suman tamaño de archivo, y el ítem recibe una advertencia.

![](../../.gitbook/assets/52_export_wearables.webp)

## Qué Busca la Revisión Visual {#best-practices}

Después de que publicas una colección, el Builder renderiza cada ítem en los dos body shapes, de frente, de lado y de espaldas, de pie y corriendo. Luego busca en esas imágenes los problemas que los curadores devuelven con más frecuencia:

* **Clipping:** la piel del avatar atraviesa el ítem. Ajusta la malla, u oculta la parte del cuerpo que el ítem cubre.
* **Skinning roto:** partes que se estiran, flotan o se quedan atrás cuando el avatar se mueve. Vuelve a asignar los pesos de esos vértices a los huesos correctos.
* **Problemas de texturas:** texturas que faltan o caras que están al revés. Embebe y asigna cada textura, y voltea las normales invertidas.
* **Escala incorrecta:** el ítem es demasiado grande o demasiado pequeño para el cuerpo. Expórtalo a escala de avatar: el avatar mide unos 2 m de alto.

Cada uno de estos casos es una advertencia que un curador evalúa. Un ítem que no se ve en absoluto en uno de sus body shapes recibe un error.

Revisa tu ítem en los dos body shapes en la vista previa del Builder antes de publicar.

## Buenas Prácticas Para Modelado

### **Cambia Tu Malla De T-Pose A A-Pose**

Cuando estás haciendo wearables, la mejor manera de visualizar el resultado final, y para facilitar cómo manejas la topología y posición del wearable es trabajar con el modelo en A-Pose. Para hacer eso tienes que seguir estos simples pasos:

1. Primero selecciona la parte superior del cuerpo, luego tienes que activar "**Edit mode**" y "**On cage**" en el modificador de armature.

![](../../.gitbook/assets/36_60_1.webp)

2. Ahora, en pose mode puedes rotar los brazos 60°.

![](../../.gitbook/assets/37_60_2.webp)

3. Puedes editar tu malla en A-Pose en lugar de T-pose.

![](../../.gitbook/assets/38_60_3.webp)

4. Pero también es bueno tener en cuenta que puedes alternar fácilmente de A-Pose a T-Pose simplemente activando de nuevo "Edit mode" y "On cage" en el modificador de armature.

![](../../.gitbook/assets/39_60_4.webp)

### **Joint deformation:**

Para obtener los mejores resultados en la topología del wearable cuando se trata de joints (brazos o piernas, por ejemplo) es importante tener buenas prácticas al crear loops. Aquí podemos ver la diferencia en la deformación de la malla para diferentes loop cuts:

![](../../.gitbook/assets/40_joints.webp)

Una buena manera de asegurar que todo se esté deformando correctamente es hacer un weight paint como el siguiente ejemplo:

![](../../.gitbook/assets/41_joint_weight.webp) ![](../../.gitbook/assets/42_joint_weight_02.webp)

### **Skirts**

Un consejo útil y buena práctica al modelar faldas/vestidos es agregar loopcuts adicionales en las intersecciones de los pliegues. Esto será muy útil cuando tengas que pintar los weights del rig.

![](../../.gitbook/assets/43_skirt.webp)

Con estos loopcuts la influencia del vértice se ve mucho más suave y te da mejores resultados cuando estás animando una falda/vestido.

Aquí hay un ejemplo de cómo debería ser la influencia del hueso:

![](../../.gitbook/assets/44_skirt.webp)

### **Hats**

Una buena práctica al crear sombreros es agregar cabello a la malla base del sombrero y luego ocultar la categoría _hair_ usando el editor. Hacer esto va a prevenir que el sombrero haga clip con otros cabellos y reducir resultados inesperados.

![](../../.gitbook/assets/45_hat.webp)

### **Add Polygon Count**

Un consejo valioso es siempre hacer seguimiento del polycount de tus modelos. Para hacer eso en blender necesitas activar estadísticas en el panel de superposiciones del viewport.

![](../../.gitbook/assets/46_poly_count.webp)

### Recursos

En esta carpeta compartida puedes encontrar modelos base, texturas y varios otros recursos, incluyendo ejemplos de wearables completamente creados. Siéntete libre de aprovechar estos recursos al crear los tuyos propios.

[**Wearables Reference Models**](https://drive.google.com/drive/u/1/folders/12hOVgZsLriBuutoqGkIYEByJF8bA-rAU)
