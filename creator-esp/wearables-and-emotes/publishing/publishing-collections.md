---
description: >-
  Una descripción del proceso de publicación y aprobación para wearables de
  Decentraland
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/oPnXBby9S6MrsW83Y9qZ/wearables-and-emotes/publishing/publishing-collections
---

# Publishing Collections

Para instrucciones detalladas sobre cómo enviar tus colecciones para aprobación antes de la publicación, consulta [how to create a collection](../manage-collections/creating-a-collection.md). Este documento explica cómo funciona el proceso de aprobación al publicar wearables y emotes, qué revisa el Builder automáticamente, y qué criterios usa el Comité de Curación al revisar wearables. Para información detallada sobre el Comité de Curación, [comienza aquí](curation-committee.md).

### **El Proceso de Publicación** {#the-publication-process}

Una colección pasa por hasta tres revisiones antes de publicarse: las verificaciones del Builder antes de que pagues, la revisión automática después de que pagas (consulta [Revisión automática](automatic-review.md)) y, cuando la revisión automática deja algo para que decida una persona, un curador del [Comité de Curación](curation-committee.md). Una colección que pasa la revisión automática, sin errores, se aprueba automáticamente, aunque tenga advertencias.

{% hint style="info" %}
Los [Linked Wearables](../wearables/linked-wearables.md) no pasan por la revisión automática. Van directo a un curador.
{% endhint %}

#### 1. Revisa tus ítems

Abre tu colección en [**Decentraland Create**](https://decentraland.org/create). El Builder revisa el modelo 3D, la animación y la miniatura de cada ítem que subes, y muestra lo que encontró debajo de la vista previa del ítem.

![](../../../creator/images/wearables-and-emotes/publishing-collections/review_upload_findings.webp)

En la colección, un ítem con errores se marca en rojo y un ítem con advertencias se marca en amarillo. Haz clic en la marca para ver los **Validation results** de ese ítem.

![](../../../creator/images/wearables-and-emotes/publishing-collections/review_items_marked.webp)

![](../../../creator/images/wearables-and-emotes/publishing-collections/review_validation_results.webp)

Mientras un ítem esté marcado en rojo, el botón **Publish Collection** está deshabilitado. Corrige el ítem, o quítalo de la colección. Consulta [Revisión automática](automatic-review.md) para ver cada verificación y cómo corregirla.

La revisión automática revisa hasta 50 ítems a la vez. Una colección con más ítems va a un curador.

#### 2. Publica y paga

1. Haz clic en **Publish Collection**. El Builder revisa tus ítems otra vez. Si encuentra advertencias, muestra **A few things to review**. Puedes volver y corregirlas, o hacer clic en **Continue anyway**. Las advertencias no impiden que la colección se apruebe.

   ![](../../../creator/images/wearables-and-emotes/publishing-collections/review_publish_warnings.webp)

2. Confirma el nombre de la colección y tu email, y haz clic en **Confirm Details**. El nombre no se puede cambiar después de que pagas.

   ![](../../../creator/images/wearables-and-emotes/publishing-collections/review_publish_details.webp)

3. Revisa la lista de ítems y haz clic en **Confirm Items**.
4. Paga la [tarifa de publicación](#publication-fees) con Credits o MANA y haz clic en **Publish & Pay**.

{% hint style="warning" %}
La revisión automática se ejecuta **después** de que pagas, y ejecuta más verificaciones que las que hace el Builder antes del pago: renderiza cada ítem sobre el avatar, lee cada archivo y revisa el código de los smart wearables. Puede encontrar errores que tienes que corregir antes de que la colección avance. La tarifa no se reembolsa, pero no pagas otra vez para enviar a revisión los ítems corregidos.
{% endhint %}

#### 3. Revisión automática

Después del pago, la colección está **Under review** y el Builder muestra **Reviewing collection**. La revisión automática tarda unos 5 minutos. Mientras se ejecuta, los ítems de la colección son de solo lectura. Puedes cerrar el mensaje y volver más tarde.

![](../../../creator/images/wearables-and-emotes/publishing-collections/review_under_review.webp)

La revisión termina de una de tres maneras:

| Resultado                          | Qué pasa                                                                                                                              |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| La revisión pasó                   | La colección se aprueba automáticamente y cambia a **Published**, aunque tenga advertencias. Algunas colecciones igual van a un curador: consulta [Revisión de un curador](#4-curator-review). |
| La revisión encontró errores       | La colección cambia a **Needs fixes**, y los ítems con errores quedan marcados. Consulta [Corregir una colección](#fixing-a-collection). |
| La revisión no se pudo ejecutar    | Algunos ítems no se pueden revisar automáticamente. La colección va a un curador, y no necesitas hacer nada.                          |

Mientras se aprueba una colección que pasó, lo que suele tardar unos minutos, sus ítems siguen siendo de solo lectura.

#### 4. Revisión de un curador {#4-curator-review}

Cuando la revisión automática pasa, sin errores, la colección se aprueba automáticamente y cambia a **Published**, aunque tenga advertencias. No tienes que esperar a un curador.

Una colección que pasa igual va a un curador, en lugar de aprobarse automáticamente, cuando:

* Tiene un smart wearable. Cuando cambias una colección publicada, solo si cambiaste un smart wearable.
* Tiene un emote con sonido o un emote social.
* Un ítem recibió una advertencia de que su miniatura puede no mostrar el ítem, o de que una imagen no se pudo revisar en busca de códigos QR.
* Publicaste cambios después de alcanzar el límite diario de revisiones automáticas.
* La revisión automática dejó un ítem para que lo juzgue una persona. Ese ítem sigue yendo a un curador hasta que lo cambies.
* Un curador ya le pidió correcciones antes. Desde entonces decide un curador, hasta que un curador la aprueba.
* Se alcanzó el límite de aprobaciones automáticas de toda la plataforma en las últimas 24 horas.
* La aprobación automática falla.
* La enviaste con **Request curator review**.

Los [Linked Wearables](../wearables/linked-wearables.md) siempre van a un curador.

Mientras espera a un curador, la colección sigue **Under review**.

Un curador del Comité de Curación revisa estas colecciones, y las que no se pueden revisar automáticamente. Esto puede tardar hasta 48 horas. El curador evalúa las advertencias y revisa lo que la revisión automática no puede juzgar, como el contenido copiado o el uso de propiedad intelectual de otra persona. Consulta los [Criterios de Aceptación](#acceptance-criteria).

* Si el curador aprueba la colección, cambia a **Published**, y puedes comenzar a acuñar y vender sus ítems. Se habilitan **Put on sale** y **Send items**.

  ![](../../../creator/images/wearables-and-emotes/publishing-collections/review_published.webp)

* Si el curador pide correcciones, la colección cambia a **Needs fixes**. El curador selecciona los motivos y puede escribirte un mensaje.

  ![](../../../creator/images/wearables-and-emotes/publishing-collections/review_curator_requested_fixes.webp)

  Haz clic en **View feedback** para leer los motivos que seleccionó el curador y el mensaje que escribió. Después de corregir los ítems, haz clic en **Request review again**. La colección vuelve directamente a un curador, y puedes contarle qué cambiaste.

  ![](../../../creator/images/wearables-and-emotes/publishing-collections/review_curator_fixes_activity.webp)

#### Corregir una colección {#fixing-a-collection}

Cuando la revisión automática encuentra errores, el Builder muestra **Some items need your attention**, con los hallazgos de cada ítem. Cada hallazgo te dice qué está mal, dónde está y cómo corregirlo. Consulta [Revisión automática](automatic-review.md) para ver los detalles de cada verificación.

![](../../../creator/images/wearables-and-emotes/publishing-collections/review_needs_attention.webp)

La colección cambia a **Needs fixes**. Haz clic en **View feedback** para ver los hallazgos otra vez en cualquier momento.

![](../../../creator/images/wearables-and-emotes/publishing-collections/review_needs_fixes.webp)

Luego haz una de las siguientes cosas:

* **Corrige los ítems y haz clic en Request review again.** Abre el ítem en el editor, donde se listan los problemas, y usa **Replace model** en el menú del ítem para subir el archivo corregido. No puedes quitar un ítem de una colección una vez que pagaste por ella, así que cada ítem con errores tiene que corregirse. Si las correcciones las pidió la revisión automática, el botón **Request review again** aparece después de que cambias un ítem. La revisión automática se ejecuta otra vez, y la colección se aprueba automáticamente cuando pasa. Si las pidió un curador, consulta [Revisión de un curador](#4-curator-review).

  ![](../../../creator/images/wearables-and-emotes/publishing-collections/review_editor_issues.webp)

  ![](../../../creator/images/wearables-and-emotes/publishing-collections/review_request_again.webp)

* **Haz clic en Request curator review** si crees que la revisión automática marcó un ítem por error. La colección llega a un curador tal como está, y puedes agregar un mensaje para el curador. La revisión de un curador tarda más que la automática: hasta 48 horas.

  ![](../../../creator/images/wearables-and-emotes/publishing-collections/review_sent_to_curator.webp)

No pagas la tarifa de publicación otra vez.

#### Revisiones automáticas por día {#automated-reviews-per-day}

Puedes ejecutar hasta **5 revisiones automáticas por día**, contando todas tus colecciones, incluidas las revisiones que piden tus colaboradores y las que se ejecutan mientras un curador revisa tus cambios. El Builder muestra cuántas has usado. La cuenta se reinicia a las 00:00 UTC. Cuando llegas al límite, espera hasta el día siguiente o envía la colección a un curador, sin revisión automática. Los cambios a una colección publicada van a un curador por su cuenta. El Builder te indica cuánto tienes que esperar.

![](../../../creator/images/wearables-and-emotes/publishing-collections/review_daily_limit.webp)

Después de que la revisión automática encuentra errores, solo vuelve a ejecutarse cuando cambias un ítem: **Request review again** permanece oculto mientras los archivos sean los mismos que ya se revisaron.

#### Actividad y comentarios {#activity-and-comments}

Abre el menú **More actions** de tu colección y haz clic en **Activity** para ver todo lo que le pasó: cuándo la publicaste, el resultado de cada revisión automática con sus hallazgos, y lo que hicieron los curadores. Mientras la colección está en revisión o necesita correcciones, ahí también puedes escribirles a los curadores, y ellos pueden escribirte a ti.

![](../../../creator/images/wearables-and-emotes/publishing-collections/review_activity.webp)

Cuando un curador te escribe, la colección muestra un aviso con el botón **View comment**, que abre Activity.

![](../../../creator/images/wearables-and-emotes/publishing-collections/review_curator_comment.webp)

El comentario aparece arriba en Activity, sobre el cuadro donde puedes responder.

![](../../../creator/images/wearables-and-emotes/publishing-collections/review_curator_comment_activity.webp)

El Builder sigue creando un post para cada colección en el [Decentraland Forum](https://forum.decentraland.org/). Puedes abrirlo desde el menú **More actions** de la colección.

#### Cambiar una colección publicada {#changing-a-published-collection}

Para cambiar los ítems de una colección que ya está publicada, edítalos y haz clic en **Publish changes**. La revisión automática revisa los ítems que cambiaste, y los cambios se aprueban automáticamente cuando pasa, salvo en los casos que se listan en [Revisión de un curador](#4-curator-review), en los que un curador los aprueba. Hasta entonces, los jugadores y los compradores siguen viendo la última versión aprobada.

### **Tarifas de Publicación** {#publication-fees}

Hay una tarifa requerida para publicar ítems. Esta tarifa fue originalmente [votada por el DAO de Decentraland](https://governance.decentraland.org/proposal/?id=50092c00-c315-11eb-ac84-1705d1ae4a66) para disuadir a los usuarios de publicar un número excesivo de wearables en un intento de hacer "spam" en el mercado de wearables.

El 2 de septiembre de 2023 [una propuesta](https://governance.decentraland.org/proposal/?id=98d74360-3eae-11ee-88e6-1fe6cb69ee51) estableció las tarifas de publicación en 100 USD por ítem, a pagar en MANA de Polygon. El 28 de julio de 2026 [una nueva propuesta](https://decentraland.org/governance/proposal/?id=e2a13c58-d66d-412d-802f-83190d063636) redujo la tarifa de publicación a **25 USD por ítem**.

Por tiempo limitado, Decentraland Foundation cubre 20 USD, así que **solo pagas 5 USD por ítem**.

{% hint style="warning" %}
**📔 Nota**: Puedes mover MANA entre Ethereum y Polygon usando la [Account dApp](https://account.decentraland.org).
{% endhint %}

Por ejemplo, si publicas una colección con dos ítems y pagas en MANA cuando el precio de MANA es 0.25 USD, pagarás 40 MANA (5 USD por cada ítem dividido por el precio de MANA en USD) independientemente de la rarity (o cuántos NFTs se pueden acuñar) de esos ítems.

La tarifa completa, incluida la parte que cubre Decentraland Foundation, se transfiere a la tesorería de la DAO de Decentraland, donde se usa para ayudar a financiar el crecimiento de la plataforma a través de grants y otras iniciativas votadas por la mayor comunidad de Decentraland.

{% hint style="warning" %}
**📔 Nota**: Actualmente, debido al tiempo y recursos requeridos para revisar cada colección enviada, **la tarifa de publicación no es reembolsable**. Si tu colección es rechazada, no recibirás de vuelta lo que pagaste. Si tu colección no es aprobada inmediatamente, la revisión automática o el Comité de Curación te dirán qué corregir, y puedes enviarla a revisión otra vez sin pagar una segunda vez, pero la aceptación final de tu colección no puede ser garantizada.
{% endhint %}

### **Criterios de Aceptación** {#acceptance-criteria}

A continuación hay una descripción general de los criterios utilizados al determinar la elegibilidad de una colección. Gran parte de estos criterios se basa en la Sección 2 de la [Content Policy](https://decentraland.org/content/) de Decentraland.

Específicamente, los wearables no pueden:

* Involucrar ilegalidad, como piratería, actividad criminal, terrorismo o pornografía infantil
* Infringir derechos de propiedad intelectual de terceros
* Contener imágenes crueles u odiosas que puedan dañar, acosar, promover o condonar violencia contra, o que estén principalmente destinadas a incitar al odio de, animales, o individuos o grupos basados en raza u origen étnico, religión, nacionalidad, discapacidad, género, edad, estatus de veterano, u orientación sexual/identidad de género
* Contener contenido que sea difamatorio, falso, inexacto, engañoso, o invada la privacidad de otra persona
* Violar la Privacy Policy
* Contener cualquier contenido que promueva o pueda interpretarse como principalmente destinado a evadir las limitaciones descritas anteriormente

Por favor consulta la Content Policy completa [aquí](https://decentraland.org/content/) para detalles y definiciones adicionales. Cualquier envío que viole los criterios anteriores será rechazado.

#### Qué comprueba la revisión automática {#what-the-automated-review-checks}

Las reglas técnicas las miden el Builder y la revisión automática, así que conoces el resultado antes de que un curador vea tu colección:

* La cantidad de triángulos, materiales y texturas, el tamaño de las texturas y el tamaño del archivo.
* Las dimensiones del wearable.
* La armature y los skin weights, incluido cómo se deforma el wearable cuando el avatar se mueve.
* Las categorías que el wearable oculta.
* La miniatura.
* Para emotes, la duración, las animaciones, sus nombres, el área en la que se mueve el avatar, los props y el sonido.
* Códigos QR: una textura o miniatura con un código QR que se puede escanear se rechaza, porque la página a la que lleva puede cambiar después de la revisión.
* Para smart wearables, los archivos de la escena y lo que hace su código.

Consulta [Revisión automática](automatic-review.md) para ver la lista completa, y [Creating Wearables](../wearables/creating-wearables.md) y [Creating Emotes](../emotes/creating-emotes.md) para ver los límites.

#### Qué revisa un curador {#what-a-curator-checks}

Un curador revisa lo que una medición no puede decidir, y puede pedir correcciones por cualquiera de los siguientes motivos:

> * Los wearables no pueden imitar o copiar otros wearables que ya han sido publicados.
> * Los wearables no pueden contener ítems duplicados dentro de una colección. (Cada ítem dentro de una colección debe ser único.)
> * Los wearables deben preservar el mapeo UV del avatar para asegurar que los tonos de piel seleccionados por el usuario puedan renderizarse como se espera.
> * Los wearables con categorías engañosas pueden ser rechazados; por ejemplo, un sombrero que está categorizado como un ítem de lower body.
> * En el caso de la categoría hands, el wearable puede ser un accesorio de mano (pulseras, relojes, anillos, etc.) o un reemplazo completo de la mano. En todos los casos debe seguir la armature del avatar con skinning apropiado.
> * Los wearables deben seguir la estructura humanoide de armature para asegurar un gameplay de buena calidad. En este sentido, actualmente vehículos o mascotas no están permitidos porque estos no son wearables por definición.
> * Las advertencias de la revisión automática, como clipping, partes que se estiran cuando el avatar se mueve, o una miniatura que no muestra el ítem.
> * Los curadores del comité de curadores pueden enviar colecciones pero no aprobar las propias. En este caso, otro curador del comité necesita revisarla y aprobarla o pedir correcciones.

### **Atribuyendo Colaboradores** [**#**](https://docs.decentraland.org/creator/wearables/wearables-editor-user-guide/#attributing-collaborators)

Si colaboraste con otros artistas al crear tus ítems, puedes agregar atribuciones dentro del Wearables Editor. Esto solo se puede hacer después de publicar una colección.

Primero, navega a [**Decentraland Create**](https://decentraland.org/create) y selecciona la pestaña **Collections**. Selecciona la colección que contiene los ítems a los que quieres agregar atribuciones, haz clic en el ícono **…** junto al botón **Send Items**, y selecciona **Collaborators**.

Para agregar colaboradores, simplemente ingresa su dirección de Ethereum, y haz clic en **Add**. Puedes agregar tantos colaboradores como quieras. Para eliminar un colaborador, simplemente haz clic en **Remove** junto a la dirección del colaborador.

![](../../.gitbook/assets/add-collaborators.webp)

### **Vendiendo Ítems**

Después de que tu colección se aprueba y cambia a **Published**, sus ítems pueden venderse a otros usuarios en el metaverso.

Los ítems pueden venderse en **ventas primarias** y **ventas secundarias**.

* **Las ventas primarias** son realizadas por el smart contract de la Tienda de Decentraland. Durante una venta primaria, el **ítem se acuña automáticamente**, y se vende por el precio establecido por ti en el Wearable Editor.
* **Las ventas secundarias** son realizadas por el smart contract del Marketplace de Decentraland. Estas ocurren cada vez que un usuario vende un ítem en el Marketplace **después de que ha sido acuñado** o **comprado en una venta primaria**. Los ítems pueden venderse por cualquier precio en una venta secundaria.

Para ver ítems disponibles para comprar en ventas primarias y secundarias, dirígete al [**Decentraland Marketplace!**](https://market.decentraland.org/)

### **Ventas Primarias**

Las ventas primarias ocurren cuando uno de tus ítems se compra por primera vez. Estas ventas solo son realizadas por el smart contract de la Tienda de Decentraland.

Cuando un usuario hace una compra primaria de uno de tus ítems, la tienda **acuña el ítem automáticamente**, transfiere el ítem al comprador, y envía las ganancias de MANA a la dirección de beneficiario.

> ¡Recuerda! ¡No necesitas acuñar tus ítems para venderlos en ventas primarias!

Para vender tus ítems a través de ventas primarias, comienza navegando a [**Decentraland Create**](https://decentraland.org/create) y sigue los siguientes pasos:

Para habilitar Primary Sales, ve a la pestaña **Collections**, selecciona la que quieres habilitar y haz clic en el botón _**Put on sale**_ de cualquiera de los ítems de la colección. Si es la primera vez que pones a la venta un ítem de esta colección, se te pedirá que hagas clic en _**Enable sales**_. Después de confirmar, puedes continuar al siguiente paso para establecer el precio de tu ítem.

![](../../.gitbook/assets/25_enable_sales.webp)

Ahora necesitas establecer el precio y poner cada uno de tus ítems a la venta haciendo clic en su botón **Put up for sale** y establecer el precio que quieres que tenga. **Cuando esto esté hecho, tu ítem estará disponible para comprar dentro del** [**Marketplace**](https://market.decentraland.org/) **de Decentraland.**

![](../../.gitbook/assets/put_item_for_sale.webp)

Si las ventas de la colección están habilitadas y el precio de los ítems establecido, el [Marketplace](https://market.decentraland.org/) de Decentraland acuñará automáticamente uno de tus ítems cada vez que un usuario haga una compra primaria. Esto te permite acuñar y vender todos tus ítems disponibles hasta que se alcance el suministro máximo. Si quieres guardar uno o más de tus ítems antes de listarlos para venta, necesitas acuñar manualmente un ítem a una de tus propias direcciones de wallet.

Cualquier comprador de uno de tus ítems puede revenderlo en cualquier momento y a cualquier precio en el [Marketplace](https://market.decentraland.org/) de Decentraland.

**Todas las Ventas Primarias en la tienda en el mundo de Decentraland están sujetas a una tarifa del 2.5%, que se transfiere al DAO de Decentraland.**

Si vendes un ítem a través de una venta primaria, recibirás tu MANA en Polygon. Las ganancias de cualquier ítem vendido en Polygon residirán en la sidechain. Si quieres transferir tu MANA de la sidechain de Polygon a la cadena principal de Ethereum, tendrás que pagar una tarifa de transacción. Puedes hacerlo desde la página de [Accounts](https://account.decentraland.org/). Para más información sobre la sidechain de Polygon, consulta [esta publicación del blog](https://decentraland.org/blog/announcements/polygon-mana/).

#### **Deshabilitando Primary Sales**

Para quitar tus ítems de la lista, haz clic en el botón **Remove from sale** de los ítems que quieres eliminar. Esto solo se aplicará a las ventas primarias de tus ítems.

### **Ventas Secundarias**

Los ítems pueden venderse en ventas secundarias en cualquier momento, y por cualquier precio, en el Decentraland Marketplace solo después de:

* Han sido **acuñados**
* Han sido **comprados en una Venta Primaria**

En otras palabras, cualquiera que posea un NFT de un wearable puede venderlo en el Decentraland Marketplace. Hay royalties para wearables vendidos en ventas secundarias en Decentraland. Los royalties van al beneficiario del ítem.

### **Acuñando Wearables**

Acuñar es el proceso de crear los tokens no fungibles (NFTs) reales basados en los ítems que has subido al Wearables Editor.

Todos los wearables en Decentraland se acuñan en la sidechain de Polygon. Esto permite a los usuarios acuñar y transferir ítems sin pagar ninguna tarifa de gas (siempre que estas transacciones se realicen únicamente en la sidechain de Polygon).

Al igual que vender ítems en ventas primarias, no podrás acuñar ningún ítem dentro de una colección hasta que el proceso de revisión esté completo. Si tu colección todavía está bajo revisión, verás la etiqueta **"Under review"** agregada a tu colección, o **"Needs fixes"** si tienes que cambiar algo. Después de que haya sido revisada y aprobada, la etiqueta cambiará a **"Published"**, y podrás comenzar a acuñar tus ítems manualmente.

#### **Cómo Acuñar Ítems Manualmente**

Para acuñar ítems publicados, abre la colección que contiene los ítems que te gustaría acuñar, y haz clic en **Mint Items**.

![](../../.gitbook/assets/minting-items-1.webp)

Se te mostrará una ventana modal que contiene una lista de los ítems disponibles junto con el suministro disponible para cada uno. Recuerda, el suministro es el número total de ítems que puedes acuñar. Por ejemplo, si tu suministro dice 0/10, entonces has usado 0 de tu suministro total de 10.

![](../../.gitbook/assets/minting-items-2.webp)

Al acuñar, debes establecer la dirección que recibirá los ítems acuñados y debes establecer el número de ítems que quieres acuñar a esa dirección. No puedes acuñar más ítems de los que están disponibles en el suministro disponible.

Si ingresas tu propia dirección, entonces los ítems que se acuñan se transferirán a tu cuenta.

Puedes "regalar" ítems a cualquiera que desees ingresando su dirección en lugar de la tuya bajo Address.

Recuerda, estos ítems se acuñan y transfieren a la dirección ingresada gratis. El precio que estableces para los ítems solo se cobra en ventas primarias.

{% hint style="warning" %}
⚠️ Nota: Actualmente solo puedes acuñar 50 ítems por transacción.
{% endhint %}

¿Hay tarifas asociadas con acuñar ítems? No, los ítems se acuñan en la sidechain de Matic, eliminando así cualquier tarifa tradicionalmente asociada con acuñar NFTs en la blockchain principal de Ethereum.

#### **Agregando Minters a la Colección**

Para agregar minters, simplemente ingresa su dirección de Ethereum, y haz clic en **Add**. Puedes agregar tantos minters como quieras. Para eliminar un minter, simplemente haz clic en **Remove** junto a la dirección del minter.

![](../../.gitbook/assets/add-minters.webp)

#### **Transferencia de Propiedad de Colección**

Para transferir la propiedad de una Colección, necesitarás:

* La dirección de wallet usada para crear la Colección
* La nueva dirección de wallet a la que la transferirás
* El contrato de la colección

{% hint style="warning" %}
⚠️ Nota: Esto aplica solo a Wearables de Polygon.
{% endhint %}

Usa esta URL - `https://polygonscan.com/address/collection_address#writeContract` y reemplaza `collection_address` con el contrato de tu colección.

![](../../.gitbook/assets/ownership_transfer.webp)
