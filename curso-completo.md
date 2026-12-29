# Pasarelas de pago

> El pago en línea de punta a punta, contado para cualquier área: pasarelas, PSP y agregadores, el *checkout* y la API de pagos, los pagos recurrentes, los otros medios de pago, la tokenización, 3-D Secure, la conciliación del comercio, los *marketplaces* y la orquestación entre varios adquirentes.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/pasarelas-de-pago/

---

# Tabla de contenido

*Los 11 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/temario.html.

## Parte 1 · Vender en línea

Quién participa en una compra sin tarjeta presente y qué modelo de pasarela le conviene a cada comercio.

### 01. El mapa: una compra sin tarjeta presente

Los actores de una compra en línea, en una página, y por qué cobrar sin tarjeta en la mano es más riesgoso que en el mostrador.

- La analogía del pedido por teléfono: el vendedor nunca ve la tarjeta
- La compra en línea en una sección (el panorama está en Cómo funciona un banco, cap. 16)
- Comercio, pasarela, adquirente, red y emisor: el recorrido de una compra
- Tarjeta no presente: por qué es más riesgosa y quién paga el fraude
- Autorizar, capturar y liquidar: los tres momentos que el comercio ve
- La tienda del curso y su primera venta

**Laboratorios**

- Sigue la compra: la tienda vende un collar; mira cada salto desde el botón «Pagar» hasta el emisor y de vuelta, y qué ve el comercio en su panel en cada momento
- Mostrador o internet: la misma compra con tarjeta presente y no presente; mira qué datos viajan, qué prueba falta y quién paga si era fraude

**Lo que te llevas:** En línea falta la tarjeta y falta el cliente: todo lo que hace una pasarela es reponer esas dos pruebas sin espantar la venta.

### 02. Pasarela, PSP, agregador y orquestador: quién es quién

Los modelos de negocio del pago en línea, qué hace cada uno y cuál le conviene a una tienda pequeña, a una grande y a un *marketplace*.

- La pasarela pura: el cable entre la tienda y su adquirente
- El proveedor de servicios de pago (PSP): pasarela, adquirencia y liquidación en un solo contrato
- El agregador o facilitador de pagos: el comercio que vende bajo el contrato de otro
- El orquestador: una capa encima de varias pasarelas y adquirentes
- Ejemplos públicos del mercado y lo que ofrece cada modelo
- Cómo elige un comercio: costo, plazos de pago, países, medios de pago y riesgo

**Laboratorios**

- ¿Qué modelo le sirve?: mueve el tamaño de la tienda, los países donde vende y los medios de pago que necesita, y mira qué modelo conviene y cuánto pagaría al mes en cada uno
- ¿Quién tiene el contrato?: arrastra comercio, pasarela, agregador y adquirente, y mira quién responde ante la red por cada venta en cada modelo

**Lo que te llevas:** Antes de elegir tecnología se elige modelo: quién firma con el adquirente decide quién asume el riesgo y quién le paga al comercio.

## Parte 2 · El checkout y la integración

La página donde el cliente paga, la API con que la tienda habla con la pasarela, los cobros que se repiten y los medios de pago que no son tarjetas.

### 03. El *checkout*: la página donde se gana o se pierde la venta

Página alojada, campos incrustados, SDK móvil o API directa: lo que ve el cliente, lo que toca la tienda y el alcance de PCI que trae cada opción.

- La analogía de la caja del supermercado: si la fila es larga, el cliente deja el carrito
- Página alojada y redirección: la tienda nunca toca la tarjeta
- Campos incrustados (*iframes*) y SDK móvil: el diseño de la tienda con los datos en la pasarela
- API directa: control total y alcance completo
- El alcance de PCI de cada opción, en una línea (los cuestionarios están en Cómo funciona un banco, cap. 22)
- Diseño que convierte: campos, mensajes de error, autocompletado y pagar con un toque
- Enlaces de pago y cobros por redes sociales: vender sin tienda

**Laboratorios**

- Arma el *checkout*: elige página alojada, campos incrustados o API directa, y mira qué sistemas de la tienda pasan a ver el número de la tarjeta
- El carrito abandonado: agrega y quita campos, pasos y mensajes de error, y mira cómo cambia la tasa de conversión de mil clientes simulados

**Lo que te llevas:** El mejor *checkout* es el que pide menos y toca menos: menos campos para el cliente y menos datos de tarjeta para la tienda.

### 04. La API de pagos: autorizar, capturar, devolver y avisar

Cómo habla la tienda con la pasarela: los estados de un pago, la idempotencia, los avisos (*webhooks*) y el entorno de pruebas.

- Los estados de un pago: creado, autorizado, capturado, anulado, devuelto, fallido
- Autorizar y capturar juntos o por separado: la tienda que cobra al despachar
- Anulación y devolución: total, parcial y cuánto tarda en verla el cliente
- Idempotencia: el clic doble que no debe cobrar dos veces
- Avisos (*webhooks*): la pasarela le cuenta a la tienda lo que pasó, aunque nadie pregunte
- Entornos de prueba y tarjetas de prueba
- Detrás de la API, en una línea: ISO 8583 hacia el adquirente (a fondo en Procesadores de tarjetas)

**Laboratorios**

- Consola de la API: crea un pago, autorízalo, captúralo y devuélvelo por partes; mira cada estado, la respuesta y el aviso que llega a la tienda
- El clic doble: manda el mismo pago dos veces con y sin clave de idempotencia, y corta la respuesta en el medio; mira cuántas veces se cobra

**Prácticas**

- Abre una cuenta de prueba (*sandbox*) en una pasarela pública y haz un pago aprobado, uno rechazado y una devolución con sus tarjetas de prueba. Qué observar: los estados que devuelve la API y los avisos que llegan a una URL de prueba

**Lo que te llevas:** Un pago en línea es una máquina de estados: la tienda no adivina, consulta el estado y escucha los avisos.

### 05. Pagos recurrentes y tarjeta guardada

Suscripciones, cobros iniciados por el comercio, tarjetas que vencen y reintentos: cobrar todos los meses sin pedirle la tarjeta al cliente.

- Tarjeta guardada (*card on file*): el permiso del cliente y lo que se guarda
- Pagos iniciados por el cliente y por el comercio: por qué la red quiere saber la diferencia
- Suscripciones: período de prueba, prorrateo, cambio de plan y cancelación
- La tarjeta que vence o se reemplaza: los servicios de actualización de tarjetas
- Reintentos inteligentes: cuándo volver a intentar un cobro rechazado y cuándo no
- La baja fácil: reglas de protección al consumidor sobre suscripciones

**Laboratorios**

- La suscripción mensual: crea un plan, cobra doce meses, cambia de plan a mitad y deja que la tarjeta venza en el mes ocho; mira qué cobros pasan con y sin actualización de tarjetas
- Reintentos: mueve cuándo y cuántas veces se reintenta según el código de rechazo, y mira cuántos clientes se recuperan y cuántos rechazos de más se generan

**Lo que te llevas:** Cobrar todos los meses depende de dos cosas: marcar bien quién inició el pago y mantener viva la tarjeta guardada.

### 06. Otros medios de pago: billeteras, transferencias, QR y compra ahora, paga después

Lo que el cliente espera ver en el *checkout* además de la tarjeta, cómo funciona cada medio y qué cambia para la tienda en riesgo, costo y plazo de pago.

- Billeteras en la web y en la app: pagar con un toque (la billetera en la tienda física está en Puntos de venta)
- Transferencias y pagos inmediatos desde el *checkout* (los rieles a fondo están en Switch transaccional y pagos inmediatos)
- Pago con QR y efectivo con referencia en un comercio cercano
- Compra ahora, paga después (BNPL): quién presta y quién asume el riesgo
- Débito directo y domiciliación
- Medios locales: por qué en cada país gana uno distinto

**Laboratorios**

- Elige tus medios: activa y desactiva medios de pago en el *checkout* de la tienda y mira la conversión, el costo, el plazo de cobro y el riesgo de devolución de cada uno
- Un pago, cinco caminos: la misma compra con tarjeta, billetera, transferencia inmediata, QR y efectivo; mira cuándo sabe la tienda que cobró y si se puede revertir

**Lo que te llevas:** Cada medio de pago trae su propio riesgo, costo y plazo: ofrecer los que usa el cliente sube la venta, pero cada uno se cuadra distinto.

## Parte 3 · Seguridad sin tarjeta presente

Cómo se reemplaza el número de la tarjeta por algo que no sirva si se lo roban y cómo se prueba que quien paga es el dueño.

### 07. Tokenización: el número que no sirve si te lo roban

El token de la pasarela, el token de la red y el del teléfono: quién los crea, dónde viven, cómo se renuevan y qué le queda al ladrón.

- La analogía de la ficha del guardarropa: sirve para recuperar el abrigo, no para abrir la casa
- El token de la pasarela: la bóveda que guarda el número por la tienda
- El token de la red y el proveedor de servicios de tokens (TSP): un token por comercio y un criptograma por compra
- El token del dispositivo: la tarjeta que se carga en la billetera del teléfono y quién la aprueba
- El ciclo de vida del token: se suspende, se renueva y sobrevive al cambio de tarjeta
- Cifrado punto a punto, en una línea (a fondo en Cómo funciona un banco, cap. 21)
- Lo que reduce del alcance de PCI DSS, en una línea (a fondo en el cap. 22)

**Laboratorios**

- Roba la base: guarda la tarjeta de un cliente en la tienda con cada tipo de token, roba la base de datos y mira qué puede hacer el ladrón con lo que encontró
- La tarjeta reemplazada: el banco le cambia la tarjeta al cliente; mira qué pasa con su suscripción si la tienda guardó el número, un token de pasarela o un token de red

**Lo que te llevas:** Un token sirve en un solo lugar para una sola cosa: si se lo roban de ahí, no sirve en ningún otro.

### 08. 3-D Secure: probar que quien paga es el dueño

Los tres dominios, el servidor 3DS, el directorio y el servidor de control de acceso del emisor, el flujo sin fricción y con desafío, las exenciones y quién paga el fraude.

- La analogía del portero que llama al dueño del apartamento antes de dejar pasar
- Los tres dominios: comercio y adquirente, red, y emisor
- Las piezas: servidor 3DS, servidor de directorio y servidor de control de acceso (ACS) del emisor
- Sin fricción y con desafío: los datos del dispositivo y la decisión del emisor
- El desafío: clave de un solo uso, aprobación en la app o biometría
- Exenciones y autenticación reforzada (SCA) de PSD2 como referencia pública
- El cambio de responsabilidad: quién paga el fraude después de autenticar
- Ataques de prueba de tarjetas (*card testing*): bots, límites y cuándo exigir 3-D Secure (los motores antifraude están en Motores antifraude)

**Laboratorios**

- El flujo 3DS: paga en la tienda y sigue cada mensaje entre servidor 3DS, directorio y ACS; cambia los datos del dispositivo y mira cuándo el emisor aprueba sin fricción y cuándo desafía
- Fricción contra fraude: mueve la proporción de compras que se desafían y mira cuántos fraudes se detienen, cuántos clientes abandonan y quién paga cada pérdida
- Ataque de prueba de tarjetas: un bot prueba mil tarjetas en la tienda; activa límites, desafíos y bloqueos, y mira cuántas pruebas pasan

**Lo que te llevas:** 3-D Secure le pregunta al emisor si conoce al cliente: autenticar traslada el fraude al emisor, desafiar de más espanta la venta.

## Parte 4 · El dinero del comercio

Lo que pasa con la plata después de la venta: cuadrar el mes, repartirla entre muchos vendedores y no perder ventas por rechazos.

### 09. Conciliación: lo que vendí, lo que me autorizaron y lo que me llegó

Cuadrar los pedidos de la tienda con los pagos de la pasarela y los depósitos del banco, con comisiones, devoluciones, contracargos y monedas en el medio.

- La analogía de la libreta del almacén que se compara con el extracto del banco
- Las tres fuentes: el sistema de pedidos, el reporte de la pasarela y el estado de cuenta
- El archivo de liquidación de la pasarela: ventas, comisiones, impuestos, devoluciones y retenciones
- Los contracargos que llegan descontados (el proceso de la disputa está en Procesadores de tarjetas)
- Ventas en otra moneda y diferencias de cambio
- Automatizar el cuadre: la referencia que viaja de punta a punta
- Las partidas que no cuadran y cómo se investigan

**Laboratorios**

- Cuadra el mes: cruza los pedidos, el reporte de la pasarela y el depósito del banco de la tienda; encuentra las cinco diferencias y explica cada una
- La referencia perdida: quita la referencia del pedido en distintos puntos de la cadena y mira cuántas partidas dejan de cuadrar solas

**Prácticas**

- Descarga el reporte de pagos de prueba de la cuenta *sandbox* de una pasarela pública y crúzalo en una hoja de cálculo con una lista de pedidos inventada. Qué observar: qué columna te permite emparejar cada pago con su pedido y qué comisión se descontó

**Lo que te llevas:** Conciliar es seguir una referencia desde el pedido hasta el banco: si viaja completa, el cuadre se hace solo; si se pierde, alguien lo hace a mano.

### 10. Agregadores y *marketplaces*: cobrar por muchos vendedores

El facilitador de pagos y el *marketplace*: afiliar subcomercios, dividir cada pago, pagar a cada vendedor y asumir su riesgo.

- La analogía del mercado de pulgas con una sola caja
- El facilitador de pagos (*payment facilitator*): el contrato maestro y los subcomercios
- Afiliar subcomercios rápido sin dejar entrar a cualquiera: conocer al vendedor y su riesgo
- Pago dividido: la comisión del *marketplace* y la parte de cada vendedor
- Pagos a vendedores: plazos, retenciones y reservas para contracargos
- La regulación: dinero de terceros, dinero electrónico y las licencias en cada país

**Laboratorios**

- La tienda se vuelve *marketplace*: suma diez artesanos, divide cada venta entre ellos y la plataforma, y mira cuánto y cuándo recibe cada uno
- La reserva: mueve el porcentaje retenido a los vendedores y mira quién paga cuando uno desaparece con contracargos pendientes

**Lo que te llevas:** Un agregador vende acceso rápido a los pagos y a cambio responde por cada vendedor: su negocio es tan bueno como su control de riesgo.

### 11. Orquestación y tasa de aprobación: no perder ventas por rechazos

Por qué se rechazan compras buenas, cómo se enruta entre varios adquirentes, qué ganan las ventas transfronterizas con adquirencia local y qué indicadores mirar.

- La tasa de aprobación: cuántas compras buenas se pierden y por qué
- Los códigos de rechazo agrupados: del emisor, de fraude, técnicos y de datos
- Varios adquirentes: enrutamiento por costo, por país y por tasa de aprobación
- Conmutación por falla: si un adquirente se cae, el siguiente
- Ventas al exterior: adquirencia local frente a transfronteriza
- El tablero del comercio: aprobación, costo por venta, contracargos y tiempo de respuesta

**Laboratorios**

- Enrutador: reparte mil compras entre tres adquirentes ficticios con reglas por país, monto y tarjeta, y mira la tasa de aprobación y el costo total; luego apaga uno
- Lee los rechazos: mira los rechazos de un mes de la tienda, agrúpalos por causa y decide cuáles se pueden recuperar y cómo

**Lo que te llevas:** Cada compra rechazada sin motivo es una venta perdida: medir la aprobación y enrutar bien gana más que bajar la comisión.

---

# El mapa: una compra sin tarjeta presente

*Viernes, 21:40. Patricia compra un collar en una tienda de artesanías y nadie toca su tarjeta. En unos segundos se ponen de acuerdo la tienda, la pasarela, el banco de la tienda, la red de tarjetas y el banco de Patricia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html.

Viernes 1 de octubre de 2027, 21:40. **Patricia Rojas** está en su sala, con el teléfono en la mano. En **Barro y Telar**, una tienda en línea de artesanías, encontró un collar de semillas y cerámica: **38,00** dólares, más **4,00** de envío. Total, **42,00**. Toca «Pagar», escribe los datos de su tarjeta de crédito terminada en **4417** y a los pocos segundos lee «Pago aprobado. Pedido confirmado».

Al otro lado de la ciudad, **Jacinta Albornoz**, ceramista y dueña de la tienda, ve entrar el pedido `BT-1001` en su panel. Es su **primera venta**. Junto al pedido aparece un estado, `autorizado`, y un identificador, `PE-9C2D10`. Jacinta no vio la tarjeta, no la tocó y no la va a ver. Aun así, el lunes va a despachar el collar confiando en que el dinero llegará.

¿En qué se apoya esa confianza? Este capítulo presenta a todos los que intervinieron y explica por qué cobrar así es distinto de cobrar en el mostrador.

## La analogía del pedido por teléfono: el vendedor nunca ve la tarjeta

> **Imagínalo así.** Imagina una panadería que acepta pedidos por teléfono. Un cliente llama, pide una torta y dicta los dieciséis números de su tarjeta. La panadera no puede comprobar nada: no sabe si quien llama es el dueño, si la tarjeta es robada o si mañana el cliente dirá «yo no pedí nada». Lo único que tiene es un papel con números que cualquiera pudo haber copiado.
>
> Ahora imagina que, antes de aceptar el pedido, la panadera puede hacer tres cosas: preguntar al banco del cliente si la tarjeta sirve, pedirle que confirme desde su teléfono que es él, y guardar la tarjeta de tal manera que el papel con los números nunca exista. Eso es, en esencia, lo que hace una pasarela de pagos.

El pedido por teléfono es el antepasado directo de la compra en línea. En la jerga de las tarjetas se conoce como **MOTO** (*Mail Order / Telephone Order*, pedido por correo o por teléfono), y tanto el MOTO como internet comparten la misma marca: **tarjeta no presente** (*card not present*, **CNP**). La diferencia es de escala. Un estafador con un teléfono prueba unas pocas tarjetas en una tarde; con un programa, miles en media hora (lo verás en el capítulo [8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html)).

La analogía se rompe en un punto: por teléfono hay una persona que puede notar algo raro en la voz. Una tienda en línea no oye a nadie. Todo lo que sabe de quien compra son datos.

## La compra en línea en una sección (el panorama está en Cómo funciona un banco, cap. 16)

El panorama completo, con las tres formas de pedir la tarjeta, los tokens, 3-D Secure y la conciliación de un comercio, está en [Cómo funciona un banco, cap. 16](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html). Este curso lo abre pieza por pieza. Aquí va lo mínimo.

Una compra en línea resuelve **dos problemas** que en el mostrador resuelve el aparato:

| Problema | En el mostrador | En línea |
|---|---|---|
| ¿La tarjeta es auténtica? | el chip firma la compra con una clave que no se puede copiar | solo hay números; se compensa con **tokens** (*token*, un sustituto del número de la tarjeta que no sirve fuera de su contexto) y reglas de riesgo |
| ¿Quien paga es el dueño? | el **PIN** (*Personal Identification Number*, clave secreta), la huella del teléfono o la firma | se pregunta al banco del cliente con 3-D Secure |

La **pasarela de pagos** (*payment gateway*) es el programa, operado por una empresa, que se pone entre la tienda y el sistema bancario: pide la tarjeta, la protege, pregunta al banco y devuelve la respuesta. La de este curso se llama **Pasarela Ejemplo**, y es ficticia.

## Comercio, pasarela, adquirente, red y emisor: el recorrido de una compra

Cinco actores, cada uno con un trabajo que ningún otro hace.

| Actor | En inglés | Qué hace | En la primera venta |
|---|---|---|---|
| **Comercio** | *merchant* | vende, despacha y responde ante el cliente | Barro y Telar |
| **Pasarela** | *payment gateway* | recibe los datos del pago, los protege y los lleva a quien decide | Pasarela Ejemplo |
| **Adquirente** | *acquirer* | tiene el contrato con la red por el comercio (o por su facilitador) y recibe el dinero de las ventas | Adquirencia Ejemplo |
| **Red de tarjetas** | *card network* | conecta a todos los adquirentes con todos los emisores y fija las reglas | una red internacional |
| **Emisor** | *issuer* | entregó la tarjeta, decide si aprueba y le cobra al cliente | Banco Ejemplo, con Procesadora Ejemplo |

En Barro y Telar, que es un **subcomercio** (*sponsored merchant*, comercio dado de alta bajo el contrato de otro), Pasarela Ejemplo tiene ese contrato con Adquirencia Ejemplo y le abona a la tienda ([cap. 2](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html)).

Dos nombres más aparecen en los contratos. El **procesador** (*processor*) es quien mueve los mensajes y lleva los registros por cuenta de un banco; en el caso, **Procesadora Ejemplo** lo hace para Banco Ejemplo. Y el **titular** (*cardholder*) es la persona dueña de la tarjeta: Patricia.

*Diagrama: **Quién rodea a la primera venta.** Arriba, la tienda y su clienta; en el medio, la pasarela y el adquirente, del lado del comercio; abajo, la red y el emisor. A la derecha, lo que hacen el adquirente, la red y el emisor. La flecha continua va hacia el banco; la punteada vuelve.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html#01-diagrama-1))

Fíjate en que hay **dos lados**. Del lado del comercio están la tienda, la pasarela y el adquirente. Del lado del cliente están el emisor y su procesador. La red es el puente. Por eso se habla del modelo de **cuatro partes** (titular, comercio, emisor y adquirente) con la red en el centro; los detalles están en [Cómo funciona un banco, cap. 12](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html).

El camino exacto de Patricia, de principio a fin, es este:

1. Su navegador carga los campos de la tarjeta, que sirve Pasarela Ejemplo y no la tienda. Patricia la escribe, el número viaja directo a la pasarela y vuelve un token; con él, la tienda crea el pedido y pide el cobro.
2. El **servidor 3DS** (*3DS Server*) de Pasarela Ejemplo pregunta al **directorio** (*Directory Server*) de la red quién atiende esa tarjeta.
3. El directorio entrega la consulta al **ACS** (*Access Control Server*, servidor de control de acceso) del emisor, que aquí opera Procesadora Ejemplo. El ACS responde que Patricia es quien dice ser, sin molestarla.
4. Pasarela Ejemplo pide la **autorización** a Adquirencia Ejemplo, que la manda por la red hasta Procesadora Ejemplo y el sistema de Banco Ejemplo, en un mensaje **ISO 8583** `0100` (el idioma de las transacciones con tarjeta, que se explica en [Cómo funciona un banco, cap. 13](https://aaramirez.github.io/banca/13-iso-8583.html)).
5. El emisor aprueba con el código `00` y la autorización `615093`, en un `0110`. La respuesta baja por el mismo camino.
6. Pasarela Ejemplo avisa a la tienda con un **webhook** (aviso que la pasarela envía al servidor del comercio) y la tienda marca el pedido como confirmado.

3-D Secure (3DS) es la consulta que hace el emisor para saber si quien compra es el dueño: el capítulo [8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html) la abre mensaje por mensaje.

*Diagrama: **La primera venta, salto a salto.** Las columnas son los participantes y el tiempo baja. Las flechas continuas son preguntas y las punteadas, respuestas. Los números 1 a 6 son los pasos de la lista de arriba; un paso puede tener varias flechas. Todo ocurre en pocos segundos.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html#01-diagrama-2))

> **Laboratorio interactivo: Sigue la compra**
>
> La tienda vende un collar. Avanza salto por salto desde el botón «Pagar» hasta el emisor y de vuelta, mira qué datos conoce cada uno y qué muestra el panel de Jacinta en cada momento. Antes de la respuesta del banco, prueba a cambiarla por un rechazo.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html#01-lab-1

## Tarjeta no presente: por qué es más riesgosa y quién paga el fraude

En una compra con **tarjeta presente** (**CP**, *card present*), el **chip** genera un código único para esa compra (un **criptograma**, *cryptogram*) y el PIN o la huella demuestran que la persona tiene algo más que el plástico. En una compra con **tarjeta no presente** (CNP) solo viajan datos que se pueden leer y copiar:

- el **PAN** (*Primary Account Number*, número principal de la cuenta, los 16 dígitos);
- la fecha de vencimiento;
- el nombre del titular;
- el **código de seguridad** del reverso (**CVV2** o **CVC2**, *Card Verification Value*, valor de verificación), que la norma de seguridad de las tarjetas prohíbe guardar después de autorizar.

Si alguien roba esos datos, puede usarlos sin tener la tarjeta. Por eso el fraude se concentra en las compras remotas: se hace a distancia, de forma masiva y sin mostrar la cara.

*Diagrama: **Lo que prueba cada compra.** A la izquierda, la compra en el mostrador; a la derecha, en línea. Las casillas verdes son pruebas que existen; las rojas, pruebas que faltan y que la pasarela y el emisor tienen que reemplazar de otra forma.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html#01-diagrama-3))

> **Laboratorio interactivo: Mostrador o internet**
>
> Elige cómo se hizo la compra y mira qué datos viajan y qué pruebas faltan. Antes de leer la regla, apuesta quién paga si la compra era fraude.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html#01-lab-2

¿Y quién pierde el dinero? Si Patricia encuentra en su estado de cuenta una compra que no hizo, la reclama a su banco y empieza un **contracargo** (*chargeback*): el emisor le devuelve el dinero y lo pide de vuelta al lado del comercio. Las reglas de las redes deciden quién lo asume. En términos generales:

| Situación | ¿Quién suele pagar el fraude? |
|---|---|
| Compra con chip y PIN en el comercio | el emisor |
| Compra en línea sin autenticar al cliente | el comercio, a través de su adquirente |
| Compra en línea autenticada con 3-D Secure | el emisor |

La tabla es una simplificación: las reglas cambian según la red, el país y el tipo de tarjeta, y un reclamo por mercadería que no llegó no depende de la autenticación. El proceso de la disputa está en [Procesadores de tarjetas, cap. 12](https://aaramirez.github.io/procesadores-de-tarjetas/12-contracargos.html). La idea que queda: **quien no autentica, suele quedarse con la pérdida**. A una tienda pequeña eso le importa mucho: perdería el collar y el dinero.

La venta de Patricia se autenticó: el ACS respondió `Y` (autenticada) sin preguntarle nada, porque Patricia ya era clienta conocida de su banco y el monto es bajo. A eso se le llama flujo **sin fricción** (*frictionless*). Si mañana alguien desconocido usara su tarjeta, el emisor podría pedirle una prueba, el **desafío** (*challenge*).

## Autorizar, capturar y liquidar: los tres momentos que el comercio ve

Cuando Jacinta mira su panel, hay tres momentos distintos que un comercio aprende a no confundir:

1. **Autorización** (*authorization*): el emisor confirma que la tarjeta sirve y **reserva** los 42,00 del límite de Patricia. No se mueve dinero todavía.
2. **Captura** (*capture*): el comercio confirma que cobra. Barro y Telar autoriza al pagar y **captura al despachar**, que suele ser el día hábil siguiente.
3. **Liquidación** (*settlement*) y **abono**: el dinero llega a la cuenta del comercio, ya descontada la comisión.

> **Imagínalo así.** Es como reservar una mesa con tarjeta. La autorización aparta el dinero («esto es tuyo, no lo gastes en otra cosa»); la captura es el momento de pasar la cuenta; la liquidación es cuando la plata entra en la caja del restaurante.

*Diagrama: **Tres momentos en tres días distintos.** El tiempo avanza de izquierda a derecha. La autorización ocurre el viernes por la noche, la captura el lunes al despachar y el abono el miércoles. Debajo de cada punto, el estado que ve Jacinta y el dinero que se movió.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html#01-diagrama-4))

En la primera venta, los números fueron:

| Momento | Fecha y hora | Estado del cobro | Dinero |
|---|---|---|---|
| Autorización | viernes 1-10, 21:40 | `autorizado` | ninguno se mueve: hay 42,00 reservados |
| Captura | lunes 4-10, 10:05 | `capturado` | el cobro entra en el circuito de liquidación |
| Abono | miércoles 6-10, 11:00 | (el cobro sigue `capturado`) | **40,27** en la cuenta de la tienda |

La tarifa de Pasarela Ejemplo para una tarjeta nacional es **3,40 % más 0,30** por venta. Sobre 42,00, el 3,40 % es 1,428, que se redondea a 1,43; con los 0,30 fijos, la **comisión es 1,73** y el neto, **40,27**. El abono llega **D+2 hábil**: dos días hábiles después de la captura.

Si la tienda nunca capturara, la autorización **caducaría a los 7 días** y el banco liberaría el dinero. Ese plazo depende de la red y del tipo de pago; en las pasarelas del mercado suele ir de unos pocos días a una semana. Un comercio que despacha a las tres semanas necesita otra estrategia. La compensación y la liquidación entre bancos se explican en [Procesadores de tarjetas, cap. 10](https://aaramirez.github.io/procesadores-de-tarjetas/10-compensacion.html).

### Práctica (en el navegador): ¿Cuánto dura una autorización en el mundo real?

Abre la documentación pública de Stripe sobre [retener un pago para capturarlo después](https://docs.stripe.com/payments/place-a-hold-on-a-payment-method) (Stripe es un ejemplo del mercado; no necesitas cuenta).

1. Busca la tabla de compras sin tarjeta presente (*card-not-present*).
2. Anota el plazo que dan para Visa y para Mastercard, tanto si inicia el cliente como si inicia el comercio.
3. Busca qué pasa con el cobro si vence el plazo sin capturar.

**Qué observar:** los plazos cambian según la red y según quién inició el pago; la página, a diciembre de 2026, mostraba entre 5 y 7 días para la mayoría de las tarjetas en línea. Si el plazo vence sin captura, el cobro queda cancelado y los fondos se liberan. El curso usa **7 días** como regla de Pasarela Ejemplo.

> **En la práctica.** Cuando un comercio dice «me aprobaron la venta y no me pagan», pregunta en cuál de los tres momentos está. ¿El cobro está solo `autorizado` (falta capturar)? ¿Está `capturado` (falta que pase el plazo de abono)? ¿O ya se abonó y el comercio busca el monto bruto en vez del neto? Con el identificador del cobro y la fecha se responde en un minuto.

## La tienda del curso y su primera venta

Barro y Telar es una tienda en línea de cerámica del taller de Jacinta y de tejidos de tejedoras de Valle Hondo, en `barroytelar.example`. El pedido promedio es de 45,00 y el envío nacional cuesta 4,00. La integra **Leandro Ugueto**, un desarrollador independiente. Jacinta hace las preguntas de negocio: cada capítulo del curso responde una.

*Diagrama: **El recorrido del curso.** Cada fila es un capítulo y la pregunta que se hace Jacinta. Los capítulos 2 a 4 cuentan los preparativos de esta primera venta; del 5 en adelante la tienda ya vende.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html#01-diagrama-5))

Lo que Jacinta necesita saber hoy es corto: el pedido está autorizado, hay que despachar el lunes y el dinero neto, 40,27, llegará el miércoles. Lo que todavía no sabe es qué pasa si Patricia reclama, qué hace si la pasarela cae o cómo cuadrar cien pedidos. Para eso está el resto del curso.

### Práctica (en la terminal): Prepara tu carpeta y sigue una compra por dentro

Vas a crear la carpeta `pasarelas-de-pago` con un entorno virtual (*virtual environment*, una instalación de Python aislada para este proyecto), que usan las prácticas de todo el curso, y un programa que recorre los saltos de la primera venta y calcula lo que llega a la cuenta. Necesitas [Python 3](https://www.python.org/downloads/); el programa usa solo la biblioteca estándar y no envía nada por la red.

```
# Windows (PowerShell)
mkdir $HOME\pasarelas-de-pago
cd $HOME\pasarelas-de-pago
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS y Linux
mkdir -p ~/pasarelas-de-pago
cd ~/pasarelas-de-pago
python3 -m venv .venv
source .venv/bin/activate
```

Si PowerShell no deja activar el entorno, ejecuta `Set-ExecutionPolicy -Scope Process RemoteSigned` (vale solo para esa ventana) y repite la activación.

Guarda en la carpeta este programa como `cap01_recorrido.py`.

```
# Sigue una compra en línea salto a salto. Todo es simulado.
import sys
from datetime import date, timedelta
from decimal import Decimal, ROUND_HALF_UP

SALTOS = ["navegador", "servidor_3ds", "directorio", "acs", "adquirente",
          "red", "emisor", "aviso_a_la_tienda"]

def comision(monto):
    """Tarifa de Pasarela Ejemplo, tarjeta nacional: 3,40 % + 0,30."""
    pct = (monto * Decimal("0.034")).quantize(Decimal("0.01"), ROUND_HALF_UP)
    return pct + Decimal("0.30")

def dos_dias_habiles(desde):
    dia, faltan = desde, 2
    while faltan:
        dia += timedelta(days=1)
        if dia.weekday() < 5:          # lunes a viernes (sin feriados)
            faltan -= 1
    return dia

monto = Decimal(sys.argv[1]) if len(sys.argv) > 1 else Decimal("42.00")
cae = sys.argv[2] if len(sys.argv) > 2 else ""
if cae and cae not in SALTOS:
    sys.exit(f"No conozco '{cae}'. Saltos: {', '.join(SALTOS)}")

print(f"Cobro de {monto} (pedido BT-1001)")
for numero, salto in enumerate(SALTOS, 1):
    if salto == cae:
        print(f"  {numero}. {salto}: NO RESPONDE")
        if salto in ("servidor_3ds", "directorio", "acs"):
            print("     sin autenticación (estado U): se puede autorizar igual, "
                  "pero el fraude quedaría en el comercio")
            continue
        if salto == "aviso_a_la_tienda":
            print("     el banco ya aprobó, pero la tienda no se entera: "
                  "hay que consultar el estado")
        else:
            print("     la venta no se completa")
        break
    print(f"  {numero}. {salto}: ok")
else:
    c = comision(monto)
    capturado = date(2027, 10, 4)      # lunes: se despacha y se captura
    print(f"Comisión {c} · neto {monto - c}")
    print(f"Capturado el {capturado} · abono el {dos_dias_habiles(capturado)}")
```

Con el entorno activado, ejecútalo así:

```
python cap01_recorrido.py
python cap01_recorrido.py 96.00
python cap01_recorrido.py 42.00 acs
python cap01_recorrido.py 42.00 aviso_a_la_tienda
```

1. Comprueba que con 42,00 salen los números de la tabla de arriba.
2. Calcula a mano la comisión de 96,00 antes de ejecutar la segunda línea.

**Qué observar:** con 42,00 el neto es 40,27 y el abono cae el 6 de octubre. Con 96,00 la comisión es 3,56 (3,26 + 0,30) y el neto 92,44. Si no responde el ACS, la venta puede seguir sin autenticar (el capítulo [8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html) lo explica), con el riesgo del lado de la tienda. La última línea muestra el caso incómodo: el banco aprobó, pero la tienda no se enteró; por eso existen los avisos repetidos y la consulta de estado (capítulo [4](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html)). El programa es una simplificación: no hay mensajes reales ni reintentos.

> **Un caso real.** Una tienda en línea de la región despachaba apenas veía «pago aprobado» en la pantalla del cliente, sin mirar el panel de su pasarela. Un comprador envió una captura de pantalla editada de esa pantalla para pedir que le mandaran el producto. Desde entonces, la tienda marca un pedido como pagado solo cuando la pasarela lo confirma a su servidor, y nunca por lo que muestra el navegador del cliente.

**Lo que te llevas:** En línea falta la tarjeta y falta el cliente: todo lo que hace una pasarela es reponer esas dos pruebas sin espantar la venta.

### Pruébate

- **¿Qué actor decide si la compra se aprueba?**
  Respuesta: El emisor de la tarjeta (aquí Banco Ejemplo, con Procesadora Ejemplo). Los demás llevan la pregunta y la respuesta.
- **¿Qué significa que una compra sea CNP?**
  Respuesta: Tarjeta no presente: internet, teléfono o correo, donde no hay chip que firme y solo viajan datos que se pueden copiar.
- **Entre autorizado y capturado, ¿cuándo se mueve dinero?**
  Respuesta: En ninguno de los dos se abona al comercio: la autorización reserva el monto y la captura confirma el cobro; el dinero llega con la liquidación y el abono.
- **En la venta de 42,00, ¿cuánto recibe Jacinta y cuándo?**
  Respuesta: 40,27 (42,00 menos 1,73 de comisión), el miércoles 6 de octubre a las 11:00.
- **¿Quién suele pagar el fraude de una compra en línea sin autenticar?**
  Respuesta: El comercio, a través de su adquirente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se calcula el dígito de Luhn que tienen todos los números de tarjeta y qué errores de tecleo no detecta?
   Pista: busca «algoritmo de Luhn limitaciones».
2. ¿Qué distingue al número de una tarjeta de débito del de una de crédito para que una tienda lo sepa sin preguntar?
   Pista: busca «BIN» o «IIN» de tarjetas.
3. ¿Qué es un código de respuesta `05` y por qué se considera poco informativo?
   Pista: busca «do not honor» en tarjetas.
4. ¿Cuánto tiempo tiene un titular para reclamar un cargo y quién fija ese plazo?
   Pista: mira las reglas de reclamos que publica tu banco o una red de tarjetas.

### Para saber más

- [Cómo funciona un banco, cap. 16: pasarelas de pago y comercio electrónico](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html) · el panorama
- [Cómo funciona un banco, cap. 12: tarjetas y redes](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html) · el modelo de cuatro partes
- [Procesadores de tarjetas, cap. 7: la autorización paso a paso](https://aaramirez.github.io/procesadores-de-tarjetas/07-la-autorizacion-paso-a-paso.html) · qué decide el emisor
- [EMVCo: 3-D Secure (inglés)](https://www.emvco.com/emv-technologies/3-d-secure/) · norma
- [Stripe: retener un pago y capturarlo después (inglés)](https://docs.stripe.com/payments/place-a-hold-on-a-payment-method) · documentación de ejemplo

---

# Pasarela, PSP, agregador y orquestador: quién es quién

*Lunes 6 de septiembre de 2027. Jacinta quiere cobrar con tarjeta antes de octubre y encuentra cuatro clases de proveedores que dicen hacer lo mismo. La diferencia está en quién firma el contrato.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html.

Lunes 6 de septiembre de 2027. **Jacinta Albornoz** tiene el catálogo listo, las fotos de sus piezas y la cuenta del negocio en Banco Ejemplo (`11-0061229-7`). Le falta cobrar. Busca «pasarela de pagos» y aparecen ofertas que mezclan las mismas palabras: unas cobran una mensualidad, otras un porcentaje por venta, unas piden un contrato con un banco y otras dicen «empieza hoy». Ella quiere una respuesta antes de octubre.

La pregunta que ordena todo no es técnica. Es **quién firma el contrato con el adquirente**, porque de ahí salen quién asume el riesgo y por dónde llega el dinero.

## La pasarela pura: el cable entre la tienda y su adquirente

Antes de leer las definiciones, ubica los contratos de cada modelo. Si te equivocas, mejor: ahí está lo que este capítulo quiere enseñar.

> **Laboratorio interactivo: ¿Quién tiene el contrato?**
>
> Elige un modelo y arrastra (o toca) cada participante a la casilla que te parece: quién firma con el adquirente, quién responde ante la red, quién paga si el comercio desaparece con reclamos pendientes y quién le deposita a la tienda. Después pulsa «Comprobar».
>
> Toca un participante y luego una casilla, o arrástralo. Un mismo participante puede ir en varias casillas.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-lab-2

> **Imagínalo así.** Una pasarela pura es como el cable que conecta una caja registradora con el banco: lleva y trae mensajes de forma segura, pero no es dueña del dinero ni de la relación. El contrato para cobrar con tarjeta lo firma la tienda con su banco.

La **pasarela de pagos** pura (*payment gateway*) recibe los datos de pago de la tienda, los protege, los envía al **adquirente** (*acquirer*, el banco o la entidad que tiene el contrato con el comercio) y devuelve la respuesta. No toca el dinero. La tienda firma dos contratos: uno con la pasarela, por el servicio técnico, y otro con su adquirente, que le asigna un **número de afiliación** (**MID**, *Merchant Identification Number*, identificador de comercio) y le cobra la **tasa de descuento** (lo que el adquirente retiene de cada venta; su composición está en [Puntos de venta, cap. 2](https://aaramirez.github.io/puntos-de-venta/02-adquirencia.html)).

*Diagrama: **La pasarela pura en una venta.** La pasarela lleva los mensajes; el adquirente tiene el contrato con la tienda y le deposita el dinero. Mira que la flecha del abono no pasa por la pasarela.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-diagrama-1))

En el curso, así trabajan **Hogar Ejemplo** y la panadería de Clotilde Mejías, que en enero de 2028 abrirá su tienda en línea con Pasarela Ejemplo sobre el contrato que ya tiene con Adquirencia Ejemplo. La tarifa de pasarela pura de Pasarela Ejemplo es **25,00 al mes más 0,10 por transacción**, y aparte va la tasa del adquirente.

## El proveedor de servicios de pago (PSP): pasarela, adquirencia y liquidación en un solo contrato

> **Imagínalo así.** En vez de contratar por separado la luz, el agua y el gas, alquilas un local «con servicios incluidos». Pagas un solo recibo y no te enteras de cómo se arma por dentro.

El **proveedor de servicios de pago**, o **PSP** (*payment service provider*), junta en un contrato varias funciones: la pasarela, el vínculo con un adquirente (o él mismo actúa como adquirente), la **liquidación** (el movimiento del dinero) y los reportes. La tienda recibe un solo abono, un solo informe y una sola tarifa, por lo general un porcentaje más un monto fijo por venta.

*Diagrama: **Un solo contrato.** Arriba, los dos contratos que la tienda tendría con una pasarela pura. Abajo, el PSP que los agrupa: la tienda firma una vez y el PSP se encarga del adquirente.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-diagrama-2))

Cuando el PSP hace que la tienda no necesite contrato propio con el adquirente, actúa como **facilitador** (o agregador), que es el siguiente modelo. Algunos PSP grandes ofrecen a comercios grandes una cuenta propia con adquirencia incluida; la forma concreta depende del contrato, así que conviene leerlo.

## El agregador o facilitador de pagos: el comercio que vende bajo el contrato de otro

> **Imagínalo así.** En una feria de artesanos hay una sola caja. El organizador tiene el permiso ante la ciudad y cada puesto vende bajo ese permiso. Si un puesto estafa a alguien, quien responde ante la ciudad es el organizador.

El **facilitador de pagos** (*payment facilitator*, el término de las reglas de las redes), también llamado **agregador**, firma **un contrato maestro** con un adquirente y da de alta bajo él a muchos comercios pequeños, los **subcomercios** (*submerchants* o *sponsored merchants*, comercios patrocinados). La tienda no necesita su propio contrato con el adquirente, por eso puede empezar en pocos días.

A cambio, el facilitador responde por cada subcomercio ante su adquirente, así que revisa quién entra, vigila lo que vende y puede retener dinero. El adquirente sigue respondiendo ante la red por todo. Las redes exigen, además, que un subcomercio que crece mucho firme un contrato directo con un adquirente; el umbral lo fija cada red y cada región.

*Diagrama: **Un contrato maestro y muchos subcomercios.** La red trata con el adquirente; el adquirente, con el facilitador; y el facilitador, con cada tienda. Las líneas son responsabilidad, de arriba hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-diagrama-3))

Este es el modelo que Jacinta elige: Pasarela Ejemplo actúa como **facilitador** (PSP) y Barro y Telar queda como subcomercio bajo su contrato maestro con Adquirencia Ejemplo. Para el alta, Pasarela Ejemplo le pide:

- el registro del negocio;
- un documento de identidad de Jacinta;
- la cuenta bancaria donde quiere cobrar;
- un sitio con las políticas de envío y devolución visibles.

El objetivo de esos papeles es **conocer al cliente y al negocio** (en inglés, *KYC*, *Know Your Customer*, y *KYB*, *Know Your Business*): quién vende, qué vende y si el nombre no aparece en listas de comercios dados de baja por fraude (las redes mantienen registros así). Jacinta declara un volumen de **3 000,00 al mes**.

El **miércoles 8 de septiembre**, **Casilda Ochoa**, gerenta de riesgo y afiliación de Pasarela Ejemplo, aprueba el alta. Barro y Telar recibe el identificador de subcomercio **`PEJ-SUB-004127`** y el **MCC** (*Merchant Category Code*, código de categoría del comercio) **5970**, que corresponde a tiendas de materiales de arte y manualidades. No se le retiene una reserva al inicio, pero durante los primeros 90 días cada pedido tiene un **límite de 1 000,00**.

*Diagrama: **El alta de un subcomercio.** La tienda entrega documentos, el facilitador los revisa y decide: aprueba, pide más o rechaza. La aprobación queda registrada con un identificador y con los límites iniciales.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-diagrama-4))

La tarifa de Barro y Telar como subcomercio es **3,40 % más 0,30** por venta con tarjeta nacional, **1,50 % adicional** con tarjeta extranjera, sin mensualidad, con abono a la cuenta en **D+2 hábil** (dos días hábiles después de la captura) a las 11:00. Qué puede hacer un ***marketplace*** (mercado en línea donde venden varios vendedores bajo una plataforma) que cobra por otros está en el capítulo [10](https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html).

*Diagrama: **El dinero con facilitador.** Las flechas continuas son mensajes de la venta y las punteadas, dinero. El adquirente no le abona a la tienda: le entrega el dinero a Pasarela Ejemplo, que descuenta su comisión y abona a Barro y Telar en D+2 hábil. Compáralo con la figura de la pasarela pura.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-diagrama-6))

## El orquestador: una capa encima de varias pasarelas y adquirentes

> **Imagínalo así.** Un despachador de taxis no tiene taxis propios. Recibe tu pedido y lo manda al que esté libre, más cerca o más barato. Si uno se avería, llama a otro.

El **orquestador de pagos** (*payment orchestrator*) es una capa de software que se conecta con **varias** pasarelas, adquirentes y medios de pago y decide por cuál mandar cada cobro, según el país, el monto, el costo o la tasa de aprobación. La tienda integra una sola vez. El orquestador normalmente **no es adquirente ni tiene el dinero**: cada proveedor que está detrás sigue con su contrato con la tienda. Spreedly y Primer son ejemplos públicos de este tipo de producto.

*Diagrama: **Una conexión, varios caminos.** El orquestador recibe el cobro y elige entre dos adquirentes y un medio local. Si el primero falla, puede probar con el segundo. El enrutamiento a fondo está en el capítulo [11](https://aaramirez.github.io/pasarelas-de-pago/11-orquestacion-y-aprobacion.html).* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-diagrama-5))

A Barro y Telar no le hace falta todavía: tiene una sola pasarela y un solo país. Empieza a tener sentido cuando hay varios países, varios adquirentes o un volumen que justifique el costo.

## Ejemplos públicos del mercado y lo que ofrece cada modelo

Estas empresas aparecen solo como ejemplos públicos, sin recomendarlas. Muchas ofrecen más de un modelo, así que lee qué contrato firmas, no cómo se presentan. En la tabla, **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es la puerta por la que un programa usa el servicio, y el ***checkout*** es la página de pago.

| Ejemplo | Cómo suele presentarse | Qué mirar |
|---|---|---|
| [Stripe](https://docs.stripe.com/payments/checkout) | PSP con página de pago, campos incrustados y API; producto aparte para *marketplaces* | países donde opera y tipo de cuenta |
| [Adyen](https://docs.adyen.com/online-payments/) | PSP y adquirente en varios países, orientado a empresas medianas y grandes | requisitos mínimos de volumen y contrato |
| Mercado Pago | agregador en América Latina, con enlaces de pago y *checkout* | plazo de abono y reglas de retención |
| PayPal y Braintree | billetera y pasarela | qué parte es billetera y qué parte pasarela |
| dLocal | pagos locales para vender a países emergentes | qué medios locales cubre en cada país |
| Spreedly, Primer | orquestadores | con qué pasarelas y adquirentes se conectan |

Y así queda el modelo, resumido:

|  | Pasarela pura | PSP o facilitador | Orquestador |
|---|---|---|---|
| Contrato con el adquirente | la tienda | el PSP (la tienda es subcomercio) | la tienda, con cada uno |
| Quién deposita el dinero | el adquirente | el PSP | cada adquirente |
| Tiempo de alta habitual | semanas | días | semanas |
| Lo que cambia la tienda | un proveedor técnico | todo en un paquete | una sola integración para varios |

## Cómo elige un comercio: costo, plazos de pago, países, medios de pago y riesgo

Jacinta compara tres cosas y deja dos para después.

**Costo.** Con pasarela pura debería firmar además con un adquirente. Adquirencia Ejemplo le cotiza, en este ejemplo, **3,00 %** por una tienda en línea nueva (es más alta que la de la panadería, 2,70 % con crédito en el mostrador, porque en línea no hay tarjeta presente). Pide además unas tres semanas de alta. La cuenta a 3 000,00 al mes, con pedidos de 45,00 (unos 67 pedidos) y todas las tarjetas nacionales:

| Modelo | Cuenta del mes | Costo |
|---|---|---|
| Facilitador | 3,40 % de 3 015,00 = 102,51; más 67 × 0,30 = 20,10 | **122,61** |
| Pasarela pura | 25,00; más 67 × 0,10 = 6,70; más 3,00 % de 3 015,00 = 90,45 | **122,15** |

A ese volumen cuestan casi lo mismo. El facilitador, además, la deja vender en dos días, sin mensualidad. Si la tienda llega a 412 pedidos por 18 540,00 en un mes, la pasarela pura costaría **622,40** y el facilitador **753,96**: 131,56 menos al mes. Por eso la decisión se revisa cuando el volumen cambia.

**Plazo de pago.** El facilitador abona en D+2 hábil; el adquirente de la panadería, al día hábil siguiente (T+1). Con ventas de 3 000,00 al mes, un día de diferencia es poco; con 300 000,00, es flujo de caja que importa.

**Países y medios.** Barro y Telar vende en un país. El facilitador trae billeteras, PagoAhora, efectivo con referencia y «compra ahora, paga después» sin más contratos (capítulo [6](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html)).

**Riesgo.** Con el facilitador, él responde ante el adquirente y puede frenar la cuenta o retener dinero si ve algo raro. Con contrato propio, el riesgo y la negociación son de la tienda.

> **Laboratorio interactivo: ¿Qué modelo le sirve?**
>
> Mueve el tamaño de la tienda, el pedido promedio, el porcentaje de tarjetas extranjeras, los países y los medios de pago que necesita. Mira cuánto costaría cada modelo al mes y cuál cumple lo que pides. Los precios de la pasarela pura y del orquestador son de ejemplo.
>
> Supuestos. Pasarela pura: 25,00 al mes, 0,10 por transacción y 3,00 % de tasa del adquirente (1,00 % adicional si la tarjeta es extranjera). Facilitador: la tarifa de Pasarela Ejemplo, 3,40 % + 0,30 (1,50 % adicional extranjera). Orquestador (precios de ejemplo): 300,00 al mes, dos conexiones de 25,00, 0,10 por transacción y 2,50 % (0,50 % adicional extranjera).
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html#02-lab-1

### Práctica (en la terminal): Encuentra el punto donde conviene cambiar de modelo

En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda este programa como `cap02_modelos.py`. Los precios son de ejemplo.

```
# Costo mensual de dos modelos para una tienda en línea (en dólares).
import sys
from decimal import Decimal as D, ROUND_HALF_UP

def c(x):
    return x.quantize(D("0.01"), ROUND_HALF_UP)

def facilitador(n, ventas, extr):
    return c(ventas * D("0.034") + n * D("0.30") + extr * D("0.015"))

def pasarela_pura(n, ventas, extr, tasa=D("0.030")):
    return c(D("25") + n * D("0.10") + ventas * tasa + extr * D("0.010"))

ticket = D(sys.argv[1]) if len(sys.argv) > 1 else D("45")
extranjeras = D(sys.argv[2]) / 100 if len(sys.argv) > 2 else D("0")

print("pedidos  ventas     facilitador  pasarela pura  conviene")
for n in [20, 40, 64, 67, 100, 151, 412, 900]:
    v = ticket * n
    ext = v * extranjeras
    f, p = facilitador(n, v, ext), pasarela_pura(n, v, ext)
    mejor = "facilitador" if f <= p else "pasarela pura"
    print(f"{n:>7}  {v:>9}  {f:>11}  {p:>13}  {mejor}")
```

```
python cap02_modelos.py
python cap02_modelos.py 90
python cap02_modelos.py 45 30
```

1. Busca en la primera tabla la fila donde cambia la respuesta.
2. Compara el resultado con un pedido promedio de 90,00: ¿cambia a la misma cantidad de pedidos o antes?

**Qué observar:** con un pedido promedio de 45,00 la pasarela pura empieza a ser más barata a partir de unos 66 pedidos; con 90,00, antes, porque pesa más el porcentaje y menos la mensualidad. Con 30 % de ventas extranjeras el punto se mueve otra vez. El programa no cuenta el tiempo de alta, ni la diferencia de plazo de abono, ni el trabajo de conciliar dos reportes.

### Práctica (en el navegador): Lee lo que te cobrarían de verdad y busca tu categoría

Usa páginas públicas sin cuenta.

1. Abre la [página de precios de Stripe](https://stripe.com/pricing), solo como ejemplo, y apunta cuántos componentes distintos tiene la tarifa: porcentaje, monto fijo, recargo internacional, cargos por devolución o disputa.
2. Abre la [lista de categorías de comercio](https://docs.stripe.com/issuing/categories) y busca `5970`.
3. Busca la categoría de un negocio que conozcas y anota su código.

**Qué observar:** la tarifa casi nunca es un solo número, y la versión de la página depende del país desde el que la abras. El 5970 aparece como tiendas de materiales de arte y manualidades; el código de categoría puede cambiar la tasa que pagas y las reglas que te aplican.

> **En la práctica.** Cuando ayudes a un comercio a elegir, pregunta en este orden: ¿cuánto vende y en cuántos pedidos?, ¿en qué países?, ¿qué medios de pago piden sus clientes?, ¿cuándo necesita el dinero?, ¿qué pasa si le congelan la cuenta? La tecnología se elige después: la contestación a la última pregunta suele pesar más que medio punto de comisión.

> **Un caso real.** Un comercio pequeño de la región vendía boletos de una rifa con un agregador y, de un día para otro, tuvo un pico de ventas muy por encima de lo declarado. El agregador retuvo los fondos mientras pedía comprobantes. El negocio no había avisado y tampoco había leído la cláusula de retención. La solución fue comunicar la campaña antes, entregar la documentación y revisar el límite.

**Lo que te llevas:** Antes de elegir tecnología se elige modelo: quién firma con el adquirente decide quién asume el riesgo y quién le paga al comercio.

### Pruébate

- **¿Quién firma con el adquirente en el modelo de facilitador?**
  Respuesta: El facilitador firma un contrato maestro; cada tienda es subcomercio bajo ese contrato.
- **¿Qué hace una pasarela pura con el dinero?**
  Respuesta: Nada: solo lleva los mensajes. El dinero va del adquirente a la cuenta del comercio.
- **¿Qué pide Pasarela Ejemplo para afiliar a Barro y Telar?**
  Respuesta: Registro del negocio, identidad de la dueña, cuenta bancaria y un sitio con políticas de envío y devolución visibles.
- **¿Para qué sirve un orquestador?**
  Respuesta: Para conectar una sola vez y enrutar cada cobro entre varias pasarelas o adquirentes; no tiene el dinero.
- **¿Por qué el facilitador puede retener fondos o rechazar un alta?**
  Respuesta: Porque responde ante su adquirente por lo que hace cada subcomercio: el riesgo es suyo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué distingue un MCC de alto riesgo y por qué algunas categorías no se aceptan?
   Pista: busca «high-risk MCC».
2. ¿Cuánto tiempo permanece un comercio en MATCH, la lista de comercios dados de baja que mantiene Mastercard, y cómo puede salir?
   Pista: busca «Mastercard MATCH terminated merchant».
3. ¿Qué es un *merchant of record* y en qué se diferencia de un facilitador?
   Pista: busca «merchant of record vs payment facilitator».
4. ¿Qué licencias pide la regulación de tu país a quien mueve dinero de terceros?
   Pista: mira el sitio del regulador bancario o del banco central.

### Para saber más

- [Puntos de venta, cap. 2: adquirencia y tasa de descuento](https://aaramirez.github.io/puntos-de-venta/02-adquirencia.html) · cómo se arma la tasa
- [Stripe: Connect, la solución para marketplaces (inglés)](https://docs.stripe.com/connect) · documentación de ejemplo
- [Adyen: pagos en línea (inglés)](https://docs.adyen.com/online-payments/) · documentación de ejemplo
- [Lista de categorías de comercio (MCC), inglés](https://docs.stripe.com/issuing/categories) · referencia
- [Registro de proveedores de servicios de Visa (inglés)](https://www.visa.com/splisting/) · consulta pública

---

# El checkout: la página donde se gana o se pierde la venta

*Lunes 13 de septiembre de 2027. Leandro arma la página de pago de Barro y Telar. Puede hacerla de varias formas, y cada una cambia lo que ve el cliente y lo que toca la tienda.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html.

Lunes 13 de septiembre de 2027. **Leandro Ugueto** se sienta con **Jacinta Albornoz** frente a la computadora. La tienda ya tiene catálogo, carrito y alta como subcomercio de Pasarela Ejemplo. Falta la última pantalla: el **checkout** (la pantalla o las pantallas de pago), donde el cliente escribe su tarjeta y toca «Pagar».

Jacinta quiere que se vea como el resto de la tienda, «con mis colores, sin saltos raros». Leandro le advierte que esa decisión también define cuánto trabajo de seguridad le toca a ella. Las dos cosas están atadas.

## La analogía de la caja del supermercado: si la fila es larga, el cliente deja el carrito

> **Imagínalo así.** En un supermercado, si la caja pide nombre, dirección, teléfono y fecha de nacimiento antes de cobrar, y la fila se alarga, mucha gente deja el carrito. En una tienda en línea pasa lo mismo, pero nadie ve la fila: solo se ve un carrito abandonado.

La **conversión** (*conversion rate*) es la proporción de personas que, habiendo empezado a pagar, terminan. Cada campo, cada paso y cada error que no se entiende la baja. Y la seguridad suele tirar en la otra dirección: pedir más datos y comprobaciones. Un buen *checkout* consigue las dos cosas: pide poco y protege mucho.

La segunda pregunta es qué sistemas ven el número de la tarjeta. Antes de leer las opciones, predícelo.

> **Laboratorio interactivo: Arma el *checkout***
>
> Elige una forma de pedir la tarjeta, marca qué partes de la tienda reciben o pueden leer lo que se escribe en el formulario legítimo y pulsa «Comprobar». Luego mete un script malicioso en la página y mira qué puede hacer con cada opción.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-lab-1

## Página alojada y redirección: la tienda nunca toca la tarjeta

Con la **página alojada** (*hosted payment page*), la tienda crea el cobro y **redirige** al cliente a una página que sirve la pasarela, en su propio dominio. El cliente paga allí y vuelve a la tienda. La tienda no recibe la tarjeta en ningún momento.

*Diagrama: **La redirección.** La tienda pide un cobro, recibe una dirección y manda al cliente a ella. La tarjeta solo viaja entre el navegador y la pasarela. La vuelta a la tienda es para mostrar algo al cliente; el pago se confirma con el aviso de la pasarela.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-diagrama-1))

Ventajas: es la opción más rápida de montar y la que menos carga a la tienda con normas de seguridad. Desventajas: el cliente cambia de dirección y de diseño, y si la página de la pasarela se ve distinta, algunos desconfían. Además, **la vuelta al sitio no prueba nada**: el cliente puede cerrar la pestaña antes de volver o abrir la dirección de «gracias» a mano. El pedido se marca pagado con el aviso firmado (capítulo [4](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html)).

## Campos incrustados (*iframes*) y SDK móvil: el diseño de la tienda con los datos en la pasarela

Un **iframe** (*inline frame*, marco incrustado) es una ventana dentro de una página que carga otra página, de otro dominio. Con **campos incrustados** (*hosted fields*), la tienda dibuja su página, pero las casillas del número, el vencimiento y el código viven en un marco servido por la pasarela.

> **Imagínalo así.** Es una ventanilla en el mostrador de la tienda que en realidad pertenece al banco: el cliente la ve como parte del local, pero el dependiente no puede meter la mano.

El navegador protege el marco con la **política del mismo origen** (*same-origin policy*): el código de una página no puede leer lo que hay dentro de un marco de otro dominio. Cuando el cliente termina, el marco le entrega a la tienda un **token** (un sustituto del número, que en el capítulo [7](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html) se explica a fondo), no la tarjeta.

*Diagrama: **Campos incrustados.** La página es de la tienda, el marco es de la pasarela. La tarjeta va del marco a la pasarela y lo único que vuelve a la tienda es un token.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-diagrama-2))

Pero el marco no lo resuelve todo. Un atacante que consiga meter un **script** (programa que corre en la página) en el sitio de la tienda no puede leer el marco, pero sí puede **taparlo con un formulario falso** idéntico y copiar lo que el cliente escriba (*e-skimming*, robo de datos en la página). La forma de reducir ese riesgo es controlar qué scripts corren, con una **política de seguridad de contenido** (**CSP**, *Content Security Policy*): una cabecera que le dice al navegador desde qué dominios puede cargar programas y marcos.

| Directiva de la CSP | Qué permite | Para qué sirve aquí |
|---|---|---|
| `script-src` | de qué sitios se cargan programas | que solo corran los de la tienda y los aprobados |
| `connect-src` | a dónde pueden enviar datos los programas de la página (por ejemplo con `fetch`) | que un programa ajeno no mande la tarjeta a otro servidor (`form-action` no lo frena) |
| `frame-src` | qué marcos puede abrir la página | que el marco de pago solo venga de la pasarela |
| `form-action` | a dónde puede enviarse un formulario | que un formulario falso no envíe a otro sitio |
| `frame-ancestors` | quién puede meter esta página en un marco (la pone la pasarela) | que nadie más incruste los campos |

La inyección de programas en páginas web se trata en [Seguridad informática, cap. 7](https://aaramirez.github.io/seguridad-informatica/07-inyeccion-y-web.html).

En el teléfono hay una opción paralela: el **SDK móvil** (*Software Development Kit*, paquete de desarrollo), una biblioteca de la pasarela que la app de la tienda incluye y que dibuja las casillas y manda la tarjeta, de modo que el código de la app no necesita tocarla (no hay un aislamiento como el del marco: una app maliciosa o mal hecha podría capturarla). Barro y Telar no tiene app: en el teléfono usa **la misma página web** con los mismos campos incrustados.

## API directa: control total y alcance completo

Con la **API directa**, la tienda construye todo el formulario, recibe el número y lo manda desde su servidor a la pasarela por la **API** (*Application Programming Interface*, interfaz de programación de aplicaciones). El diseño es libre y no hay marcos.

*Diagrama: **API directa.** La tarjeta pasa por el navegador y por el servidor de la tienda antes de llegar a la pasarela. Cada punto que la toca (servidor, registros, copias de respaldo) tiene que cumplir las normas completas.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-diagrama-3))

El problema es lo que toca el número: el servidor, la memoria, los **registros** (*logs*, las anotaciones que el programa escribe) si alguien imprime el pedido entero, las copias de respaldo y cualquier programa que corra en la página. Hay una variante intermedia, el **envío directo** (*direct post*): el formulario es de la tienda, pero el navegador envía los datos a la pasarela sin pasar por el servidor. Alivia al servidor, pero quien controle la página puede copiar la tarjeta. Para una tienda como Barro y Telar, la API directa sería un costo sin beneficio.

## El alcance de PCI de cada opción, en una línea (los cuestionarios están en Cómo funciona un banco, cap. 22)

**PCI DSS** (*Payment Card Industry Data Security Standard*, estándar de seguridad de datos de la industria de tarjetas) se aplica a todo lo que guarde, procese o transmita datos de tarjeta; muchos comercios se validan con un **SAQ** (*Self-Assessment Questionnaire*, cuestionario de autoevaluación). En una línea por opción:

| Opción | SAQ habitual | Qué toca la tienda |
|---|---|---|
| Página alojada con redirección | SAQ A | nada de la tarjeta |
| Campos incrustados (*iframe*) | SAQ A, si la tienda confirma que su sitio no es susceptible a ataques de scripts | la página que envuelve el marco |
| Envío directo desde el navegador | SAQ A-EP | la página que construye el formulario |
| API directa por el servidor | SAQ D | servidor, registros y redes |

El cambio más reciente: PCI DSS 4.0.1 exige desde el 31 de marzo de 2025 inventariar y autorizar los scripts de las páginas de pago y detectar cambios en ellas (requisitos 6.4.3 y 11.6.1). En enero de 2025 el consejo que mantiene la norma quitó esos requisitos del SAQ A y añadió, a cambio, un criterio de elegibilidad: el comercio debe confirmar que su sitio no es susceptible a ataques de scripts. Según la [aclaración del consejo](https://blog.pcisecuritystandards.org/faq-clarifies-new-saq-a-eligibility-criteria-for-e-commerce-merchants), ese criterio se aplica a las páginas con un marco incrustado y no a las que redirigen. El comercio puede cumplirlo con controles como los de esos requisitos o pidiendo confirmación a su proveedor. **Quien confirma qué cuestionario corresponde es el adquirente** (o el facilitador); el detalle está en [Cómo funciona un banco, cap. 22](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html).

Leandro elige **campos incrustados**: Jacinta conserva su diseño, la tarjeta no pasa por su tienda y el cuestionario es el SAQ A, a cambio de cuidar sus scripts.

*Diagrama: **Cuánto de la tienda queda dentro del alcance.** Cada fila muestra qué partes del sistema de la tienda tocan los datos de tarjeta o pueden afectar su seguridad. Más verde es menos trabajo.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-diagrama-4))

## Diseño que convierte: campos, mensajes de error, autocompletado y pagar con un toque

Lo que ayuda a que el cliente termine no es un secreto:

- **Pedir solo lo necesario.** Para cobrar con tarjeta hacen falta número, vencimiento, código y, a veces, nombre. El resto, fuera o marcado como opcional.
- **No obligar a crear una cuenta.** Se puede ofrecer después de pagar.
- **Mostrar el total con el envío desde el principio.** El costo sorpresa al final es un clásico motivo de abandono.
- **Autocompletado** (*autocomplete*). El navegador rellena la tarjeta si el formulario declara qué es cada campo con los valores del estándar HTML: `cc-name`, `cc-number`, `cc-exp` y `cc-csc`. Además `inputmode="numeric"` abre el teclado de números en el teléfono.
- **Mensajes de error claros**, junto al campo: «El vencimiento es 04/32, no 13/32» sirve; «Error 400» no.
- **Pagar con un toque:** una billetera o una tarjeta ya guardada quita casi todos los campos. Hay además una interfaz del navegador para esto, la **Payment Request API**. Las billeteras se tratan en el capítulo [6](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html).

*Diagrama: **Dos versiones de la misma pantalla.** A la izquierda, una con campos de más, cuenta obligatoria y error confuso; a la derecha, la de Barro y Telar, con lo mínimo y el total visible.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-diagrama-5))

> **Laboratorio interactivo: El carrito abandonado**
>
> Agrega y quita campos, pasos y mensajes de error, y mira cuántos de 1 000 clientes simulados terminan de pagar. ¿Puedes pasar de 700 sin ofrecer pago con un toque? El modelo es inventado: sirve para comparar, no para predecir tu tienda.
>
> Modelo inventado: cada obstáculo quita una proporción de los clientes que quedan (envío sorpresa 15 %, cuenta obligatoria 12 %, cada campo de más 1,5 %, cada pantalla extra 3 %, redirección 4 %). Uno de cada cinco se equivoca al escribir (uno de cada diez con autocompletado; la mitad de eso con un toque) y abandona el 50 % con error confuso o el 15 % con error claro. Con un toque, los campos de más pesan la mitad. Uno de cada cuatro se va por otras razones.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-lab-2

### Práctica (en la terminal): Levanta una tienda y una pasarela en tu computadora y mira qué ve cada una

Este programa crea una tienda en el puerto 8000 y una «pasarela» en el 8001, que para el navegador es **otro origen**. Solo acepta la tarjeta de prueba `4444 3333 2222 1111`, que es ficticia: **nunca escribas una real**. En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda este programa como `cap03_checkout.py`.

```
# Tienda (puerto 8000) y pasarela (puerto 8001) simuladas. Solo en tu computadora.
import secrets
import threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs, urlsplit

TIENDA = "http://127.0.0.1:8000"
PASARELA = "http://127.0.0.1:8001"
PRUEBA = "4444333322221111"            # único número que se acepta
CSP = ("default-src 'self'; script-src 'self' 'unsafe-inline'; "
       f"style-src 'unsafe-inline'; frame-src {PASARELA}; "
       f"form-action 'self' {PASARELA}")

CAMPOS = """<form method="post" action="{accion}">
Número <input name="numero" autocomplete="cc-number" inputmode="numeric" value="{prueba}"><br>
Vence <input name="vence" autocomplete="cc-exp" value="04/32" size="5">
CVC <input name="cvc" autocomplete="cc-csc" value="123" size="3"><br>
<input type="hidden" name="volver" value="{volver}">
<button>Pagar 42,00</button></form>"""

INCRUSTADA = """<h1>Barro y Telar: campos incrustados</h1>
<iframe id="pp" src="{p}/campos" width="420" height="180"></iframe>
<p><button onclick="leer()">La tienda intenta leer el número</button></p>
<pre id="log"></pre>
<script src="{p}/otro.js"></script>
<script>
const log = t => document.getElementById('log').textContent += t + "\\n";
function leer() {{
  try {{ log(document.getElementById('pp').contentWindow.document.body.innerHTML); }}
  catch (e) {{ log('El navegador lo impide: ' + e.name); }}
}}
window.addEventListener('message', m => {{
  if (m.origin === '{p}') log('La pasarela envió solo este token: ' + m.data);
}});
</script>"""

class Base(BaseHTTPRequestHandler):
    def responder(self, cuerpo, estado=200, extra=None):
        datos = ("<!doctype html><meta charset='utf-8'><title>prueba</title>"
                 + cuerpo).encode()
        self.send_response(estado)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        for k, v in (extra or {}).items():
            self.send_header(k, v)
        self.send_header("Content-Length", str(len(datos)))
        self.end_headers()
        self.wfile.write(datos)

    def formulario(self):
        n = int(self.headers.get("Content-Length", 0))
        return {k: v[0] for k, v in parse_qs(self.rfile.read(n).decode()).items()}

    def log_message(self, formato, *args):
        print(f"  [{self.server.server_port}] {formato % args}")

class Tienda(Base):
    def do_GET(self):
        ruta = urlsplit(self.path).path
        csp = {"Content-Security-Policy": CSP}
        if ruta == "/":
            self.responder(
                "<h1>Barro y Telar</h1><p>Collar: 42,00 con envío</p><ul>"
                f"<li><a href='{PASARELA}/pagina'>Página alojada</a>"
                "<li><a href='/incrustado'>Campos incrustados</a>"
                "<li><a href='/directa'>API directa</a></ul>", extra=csp)
        elif ruta == "/incrustado":
            self.responder(INCRUSTADA.format(p=PASARELA), extra=csp)
        elif ruta == "/directa":
            self.responder("<h1>API directa</h1>" + CAMPOS.format(
                accion="/cobrar", prueba=PRUEBA, volver=""), extra=csp)
        elif ruta == "/gracias":
            self.responder("<h1>Gracias</h1><p>Pero el pedido se confirma con el "
                           "aviso de la pasarela, no con esta página.</p>", extra=csp)
        else:
            self.responder("No existe", 404)

    def do_POST(self):
        f = self.formulario()
        if f.get("numero", "").replace(" ", "") != PRUEBA:
            return self.responder("Usa solo la tarjeta de prueba.", 400)
        print(f"  !! EL SERVIDOR DE LA TIENDA recibió el número completo: {f['numero']}")
        self.responder("<h1>API directa</h1><p>Tu servidor vio el número completo: "
                       "mira la terminal.</p>")

class Pasarela(Base):
    def do_GET(self):
        ruta = urlsplit(self.path).path
        if ruta == "/pagina":
            self.responder("<h1>Pasarela Ejemplo (simulada)</h1>" + CAMPOS.format(
                accion="/pagar", prueba=PRUEBA, volver=TIENDA + "/gracias"))
        elif ruta == "/campos":
            self.responder(CAMPOS.format(accion="/pagar", prueba=PRUEBA, volver=""),
                           extra={"Content-Security-Policy":
                                  f"frame-ancestors {TIENDA}"})
        elif ruta == "/otro.js":
            self.responder("alert('script de otro sitio')")
        else:
            self.responder("No existe", 404)

    def do_POST(self):
        f = self.formulario()
        if f.get("numero", "").replace(" ", "") != PRUEBA:
            return self.responder("Usa solo la tarjeta de prueba.", 400)
        token = "tok_" + secrets.token_hex(6)
        print(f"  pasarela: número ····{PRUEBA[-4:]} guardado, devuelvo {token}")
        if f.get("volver"):
            return self.responder("", 303, {"Location": f["volver"]})
        self.responder("<p>Listo.</p><script>parent.postMessage('" + token
                       + "', '" + TIENDA + "')</script>")

if __name__ == "__main__":
    for puerto, clase in ((8000, Tienda), (8001, Pasarela)):
        servidor = ThreadingHTTPServer(("127.0.0.1", puerto), clase)
        threading.Thread(target=servidor.serve_forever, daemon=True).start()
    print(f"Tienda en {TIENDA}  ·  Ctrl+C para detener")
    try:
        threading.Event().wait()
    except KeyboardInterrupt:
        print("Detenido")
```

Ejecútalo y abre `http://127.0.0.1:8000` en el navegador:

```
python cap03_checkout.py
```

1. Abre **Página alojada**, mira la barra de direcciones (cambia al puerto 8001) y pulsa «Pagar». Vuelves a la tienda.
2. Abre **Campos incrustados**, pulsa «La tienda intenta leer el número» y después paga dentro del marco.
3. Abre **API directa**, paga y mira la terminal.
4. Detén el programa con `Ctrl+C`.

**Qué observar:** en la redirección el número nunca llega a la tienda. En el marco, el navegador impide leerlo (`SecurityError`) y la tienda solo recibe un token. En la API directa la terminal imprime el número completo: eso es lo que pone a ese servidor bajo las normas completas. El programa es de juguete: sin cifrado (**HTTPS**, *HTTP Secure*, la versión cifrada del protocolo de la web), no lo pongas en internet.

### Práctica (en el navegador): Mira con las herramientas del navegador lo que la página carga

Con el programa anterior corriendo, abre las herramientas de desarrollo con `F12`.

1. En la pestaña **Red** (*Network*), recarga **Campos incrustados** y haz clic en la primera petición. Busca la cabecera `Content-Security-Policy`.
2. En la pestaña **Consola** (*Console*), busca el mensaje que dice que un script fue bloqueado.
3. En la pestaña **Elementos** (*Elements*), despliega el `iframe` y comprueba de qué dirección viene.

**Qué observar:** la página intenta cargar un script desde la «pasarela» que la política no permite, y el navegador lo bloquea con un aviso en la consola. Es la defensa que reduce el riesgo de un script ajeno; no sustituye revisar qué scripts autorizas.

## Enlaces de pago y cobros por redes sociales: vender sin tienda

Jacinta también vende por mensajes en redes sociales. Para eso no necesita *checkout* propio: genera en el panel de la pasarela un **enlace de pago** (*payment link*), una dirección que abre una página alojada con el monto y el producto ya puestos, y lo manda por mensaje o lo convierte en un código **QR** (*Quick Response*, el cuadrado que se lee con la cámara del teléfono).

*Diagrama: **Vender sin tienda.** La vendedora crea el enlace, lo envía, el cliente paga en la página de la pasarela y el aviso llega a la vendedora. El enlace no necesita ni sitio web ni código.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html#03-diagrama-6))

Ojo con dos cosas. La primera: un enlace de pago lo puede copiar cualquiera; ponle vencimiento y un solo uso cuando puedas. La segunda: los estafadores mandan enlaces que imitan a las pasarelas, así que conviene que el cliente reconozca el dominio. Y el fraude y los reclamos siguen existiendo: una venta por mensaje es, otra vez, una venta sin tarjeta presente.

> **En la práctica.** Si un comercio pregunta qué opción elegir, pregúntale quién va a mantener la página y cuántas veces cambia. Quien no tiene a nadie que cuide el código suele estar mejor con una página alojada o un enlace; quien quiere su diseño y puede revisar sus scripts, con campos incrustados. Y pide revisar la página de pago cuando agreguen un píxel de publicidad o un chat: cada script nuevo cuenta.

> **Un caso real.** En una tienda de la región, el equipo de publicidad agregó un programa de analítica en todas las páginas, incluida la de pago, sin avisar a nadie. No pasó nada grave, pero la revisión de seguridad lo encontró porque el equipo llevaba un inventario de scripts. Desde entonces, la página de pago tiene su propia política con una lista corta de dominios autorizados.

**Lo que te llevas:** El mejor *checkout* es el que pide menos y toca menos: menos campos para el cliente y menos datos de tarjeta para la tienda.

### Pruébate

- **¿Por qué un campo dentro de un marco de la pasarela no puede ser leído por el código de la tienda?**
  Respuesta: Por la política del mismo origen del navegador: el marco viene de otro dominio.
- **¿Basta con usar un *iframe* para estar libre de todo riesgo de robo de tarjetas?**
  Respuesta: No: un script malicioso en la página puede tapar el marco con un formulario falso; por eso hay que controlar los scripts.
- **¿Qué SAQ suele corresponder a una API directa que pasa por el servidor de la tienda?**
  Respuesta: SAQ D, porque el servidor procesa y transmite datos de tarjeta.
- **¿Por qué la página de «gracias» no sirve para marcar un pedido como pagado?**
  Respuesta: El cliente puede no volver o abrirla a mano; el pago se confirma con el aviso firmado de la pasarela.
- **¿Para qué sirve declarar `cc-number` en un campo?**
  Respuesta: Para que el navegador reconozca el campo y ofrezca autocompletarlo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la integridad de subrecursos (SRI) y cómo ayuda con scripts de terceros?
   Pista: busca «Subresource Integrity».
2. ¿Qué problema resuelve el atributo `sandbox` de un `iframe`?
   Pista: mira la documentación de MDN sobre `iframe`.
3. ¿Cómo deben diseñarse los formularios para lectores de pantalla?
   Pista: busca «WCAG formularios etiquetas».
4. ¿Qué controla la cabecera `Permissions-Policy` sobre las funciones de pago de un marco?
   Pista: busca «Permissions-Policy payment».
5. ¿Qué datos del navegador reúne la pasarela para 3-D Secure?
   Pista: busca «EMV 3DS browser data» (el capítulo 8 lo retoma).

### Para saber más

- [PCI SSC: aclaración sobre el SAQ A y las tiendas en línea (inglés)](https://blog.pcisecuritystandards.org/faq-clarifies-new-saq-a-eligibility-criteria-for-e-commerce-merchants) · lectura
- [MDN: política del mismo origen (inglés)](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) · referencia
- [MDN: política de seguridad de contenido (inglés)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) · guía
- [web.dev: buenas prácticas de formularios de pago (inglés)](https://web.dev/articles/payment-and-address-form-best-practices) · guía
- [W3C: Payment Request API (inglés)](https://www.w3.org/TR/payment-request/) · norma
- [WHATWG: valores de autocompletar (inglés)](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html) · norma

---

# La API de pagos: autorizar, capturar, devolver y avisar

*Martes 28 de septiembre de 2027. Faltan tres días para la primera venta de Barro y Telar y Leandro Ugueto quiere estar seguro de una cosa: que cuando alguien toque «Pagar» dos veces, solo se le cobre una. Para eso hay que saber cómo conversa la tienda con la pasarela: qué estados tiene un pago, qué pasa cuando la respuesta se pierde y cómo se entera la tienda de lo que ocurrió después.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html.

Martes 28 de septiembre de 2027. Jacinta Albornoz ya tiene su cuenta de subcomercio en Pasarela Ejemplo y los campos de tarjeta aparecen en la página de pago de [Barro y Telar](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html). Falta lo que no se ve: el programa de la tienda tiene que pedirle a la pasarela que cobre, saber cómo terminó, devolver dinero cuando haga falta y enterarse de lo que pase aunque nadie pregunte. Leandro, el desarrollador que la integra, lo resuelve con una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones): un conjunto de peticiones que un programa le hace a otro por internet, con reglas fijas sobre qué se manda y qué se contesta.

Jacinta pregunta lo que de verdad le importa: «Si la señora se impacienta y toca dos veces, ¿le cobro dos veces?». La respuesta es que no, pero solo si Leandro hace una cosa bien. Este capítulo la explica junto con todo lo que rodea a un cobro.

> **Imagínalo así.** Piensa en el mostrador de una panadería que entrega números. Cada pedido tiene un estado claro: recibido, en el horno, listo, entregado, cancelado. El mozo no adivina en qué va un pan: mira el número. Y si el cliente pide dos veces «el número 37», no se hornea dos veces el pan. La API de pagos es ese mostrador: el número es el identificador del cobro y el estado es la respuesta a «¿en qué va?».

## Los estados de un pago: creado, autorizado, capturado, anulado, devuelto, fallido

Un cobro en Pasarela Ejemplo no es un «sí» o un «no». Es un objeto con identificador (`PE-4B1A01`, por ejemplo) que cambia de **estado** (*status*) a lo largo de su vida. Las órdenes que la tienda puede dar dependen del estado en que esté.

*Diagrama: **La vida de un cobro.** Cada caja es un estado y cada flecha, lo que lo hace cambiar. En un pago de la clienta con tarjeta, el cobro va de `creado` a `requiere_autenticacion` (aunque el 3-D Secure sea sin fricción y ella no vea nada), y de ahí a `autorizado` y `capturado`. Un cobro que lanza la tienda sola ([cap. 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html)) pasa de `creado` a `autorizado` sin autenticación. De ahí se sale con devoluciones. La salida lateral `anulado` solo existe mientras no se capture, y `fallido` es el final de un cobro que no se aprobó.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html#04-diagrama-1))

| Estado | Qué significa | Qué puede pedir la tienda |
|---|---|---|
| `creado` | la petición existe, todavía no hay respuesta del banco (o se espera un pago en efectivo) | esperar el aviso |
| `requiere_autenticacion` | el cobro está pasando por 3-D Secure, con o sin desafío | esperar o mostrar el desafío ([cap. 8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html)) |
| `autorizado` | el banco reservó el monto en la tarjeta; el dinero no se movió | capturar o anular |
| `capturado` | la tienda confirmó el cobro y entra a la liquidación | devolver (todo o parte) |
| `devuelto_parcial` | se devolvió una parte | devolver el resto |
| `devuelto` | se devolvió todo | nada |
| `anulado` | se soltó la reserva sin cobrar (o caducó) | nada |
| `fallido` | rechazado o no se pudo completar | crear un cobro nuevo |

Lo que viaja por la API son objetos sencillos, escritos en **JSON** (*JavaScript Object Notation*, texto con pares de nombre y valor). Un pedido de cobro de Barro y Telar en el entorno de pruebas se ve así (las cifras van en **centavos enteros** para que nunca se pierda un decimal):

```
POST https://pasarela.ejemplo.com/v1/cobros
Authorization: Bearer pe_test_sk_…
Idempotency-Key: bt-1001-7c1e
Content-Type: application/json

{"pedido": "BT-1001", "monto": 4200, "moneda": "USD",
 "captura": "manual", "token": "tok_pe_9Kq2…"}
```

Y la respuesta:

```
HTTP/1.1 201 Created

{"id": "PE-4B1A01", "pedido": "BT-1001", "monto": 4200, "moneda": "USD",
 "estado": "autorizado", "capturado": 0, "devuelto": 0,
 "autorizacion": "204417", "tarjeta": {"marca": "visa", "ultimos4": "1111"},
 "caduca": "2027-10-05T16:10:00-04:00"}
```

Tres detalles de ese intercambio:

- **El número de tarjeta no aparece.** La casilla de la tarjeta vive en un marco de la pasarela ([cap. 3](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html)), así que lo que la tienda manda es un **token** (`tok_…`), un sustituto que solo sirve para este comercio.
- **Hay dos claves de acceso.** La **clave publicable** (*publishable key*, `pe_test_pk_…`) va en la página y solo permite crear tokens; la **clave secreta** (*secret key*, `pe_test_sk_…`) vive únicamente en el servidor de la tienda y puede cobrar y devolver. Si la secreta se publica en un repositorio o en el código de la app, hay que revocarla el mismo día.
- **Los errores tienen forma fija.** Un fallo de la petición (no un rechazo del banco) responde con un código **HTTP** (*HyperText Transfer Protocol*, el protocolo de la web) de la familia 4xx o 5xx y un cuerpo como `{"error": {"codigo": "estado-invalido", "mensaje": "…"}, "traceId": "…"}`. El `traceId` es lo que se le dicta al soporte para que encuentre esa petición exacta ([Backend y APIs, cap. 14](https://aaramirez.github.io/backend/14-lineamientos.html)).

Ojo con la diferencia: un **rechazo** (el banco dijo que no) no es un error de la API. La petición salió bien y creó un cobro con `estado: "fallido"` y `"rechazo": "51"`, fondos insuficientes. Confundirlos es un fallo común: el programa reintenta como si fuera una avería y solo consigue otro rechazo.

Cuando Jacinta quiera listar los cobros del mes, la API no le devuelve miles de golpe: entrega **páginas** (*pagination*). `GET /v1/cobros?limite=20&despues=PE-4B1A20` trae los veinte siguientes al último que ya se vio.

## Autorizar y capturar juntos o por separado: la tienda que cobra al despachar

Autorizar es reservar; **capturar** (*capture*) es confirmar que se cobra. Barro y Telar no quiere cobrar lo que todavía no empaquetó, así que pide `"captura": "manual"`: el banco reserva los 42,00 y, al despachar, la tienda ordena la captura. Si vendiera un archivo descargable, pediría `"captura": "automatica"` y todo ocurriría en un solo paso.

*Diagrama: **Cobrar al despachar.** Los números siguen el orden. Los pasos ① a ⑤ ocurren mientras la clienta está en la página; los pasos ⑥ a ⑧, cuando la tienda entrega el paquete al mensajero.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html#04-diagrama-2))

|  | Juntos (`automatica`) | Por separado (`manual`) |
|---|---|---|
| Cuándo se cobra | en el acto | al despachar |
| Si no hay mercadería | hay que devolver (tarda y puede tener costo) | se anula sin mover dinero |
| Riesgo | la tienda cobra antes de entregar | la autorización **caduca** |
| Útil para | contenido digital, servicios inmediatos | productos físicos, reservas |

La reserva no es eterna. En Pasarela Ejemplo una autorización sin capturar **caduca a los 7 días** y el cobro pasa a `anulado`. Cada red y cada país fijan plazos propios, así que conviene mirar el contrato. También se puede capturar menos de lo autorizado (llegó una pieza de dos), y el resto de la reserva se libera. Capturar más de lo autorizado no se permite.

El motivo de fondo es el de [Banca, cap. 16](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html): «aprobado» no es «en mi cuenta». Autorizar, capturar y liquidar son tres momentos distintos.

## Anulación y devolución: total, parcial y cuánto tarda en verla el cliente

Hay dos maneras de deshacer un cobro, y la diferencia está en si ya se capturó.

- **Anulación** (*void* o *cancel*): antes de capturar. La reserva se suelta y el dinero nunca se movió. La clienta ve desaparecer el movimiento pendiente, en general en pocos días según su banco.
- **Devolución** (*refund*): después de capturar. Se genera un movimiento nuevo en sentido contrario. Puede ser **total** o **parcial**, y puede haber varias parciales mientras la suma no supere lo cobrado.

*Diagrama: **Antes y después de capturar.** A la izquierda, la anulación: la venta no llega a existir. A la derecha, la devolución: la venta existió y el dinero vuelve, con un plazo que depende del banco del cliente.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html#04-diagrama-5))

Con la API de Barro y Telar, devolver el envío de 4,00 de un pedido de 42,00 es:

```
POST https://pasarela.ejemplo.com/v1/cobros/PE-4B1A01/devoluciones
Authorization: Bearer pe_test_sk_…
Idempotency-Key: bt-1001-dev-1

{"monto": 400}
```

El cobro queda en `devuelto_parcial` con `"devuelto": 400`. Si después se devuelven los 38,00 restantes, queda en `devuelto`.

¿Cuánto tarda la clienta en verlo? La pasarela envía la orden enseguida, pero el crédito lo publica su banco. Stripe, como ejemplo del mercado, indica en su documentación que una devolución a tarjeta se ve aproximadamente **5 a 10 días hábiles** después, y que una devolución hecha muy pronto puede aparecer como si el cargo nunca hubiera existido. También advierte que las comisiones del cobro original no se devuelven: cada pasarela fija lo suyo, y en la conciliación del [cap. 9](https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html) se ve cómo aparece.

Devolver no es lo mismo que un **contracargo** (*chargeback*): la devolución la decide la tienda; el contracargo lo inicia el cliente a través de su banco, con plazos y pruebas propios ([Procesadores de tarjetas, cap. 12](https://aaramirez.github.io/procesadores-de-tarjetas/12-contracargos.html)). Una devolución a tiempo suele evitar un contracargo.

Antes de seguir, prueba las órdenes en una consola.

> **Laboratorio interactivo: Consola de la API**
>
> Crea un cobro, autorízalo, captúralo y devuélvelo por partes. Antes de pedir cada orden, piensa si la pasarela la aceptará en el estado actual. Mira el estado, la petición, la respuesta y los avisos que llegan a la tienda. Con las tarjetas que no piden desafío, el paso por `requiere_autenticacion` solo se ve en los avisos.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html#04-lab-1

## Idempotencia: el clic doble que no debe cobrar dos veces

Este es el problema de Jacinta. La tienda envía el cobro y la respuesta no llega: ¿se cobró o no? Puede haberse perdido la petición (no pasó nada) o la respuesta (ya pasó todo). Desde el lado de la tienda se ven igual: un tiempo de espera agotado. Y la clienta, que ve la rueda girando, vuelve a tocar «Pagar».

En el ensayo del martes, a las 16:10, Leandro toca «Pagar» dos veces en la página de prueba. La tienda puede mandar con cada petición una **clave**, una etiqueta que la acompaña. Antes de leer cómo se resuelve, apuesta.

> **Laboratorio interactivo: El clic doble**
>
> Elige cómo genera la tienda la clave, dónde se corta la conexión y si el segundo envío cambia el monto. Apuesta cuántos cobros quedarán y después ejecuta. Mira cuántas veces se cobra de verdad.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html#04-lab-2

La solución es la **idempotencia** (*idempotency*): que repetir la misma petición tenga el mismo efecto que hacerla una vez. Para una lectura es natural, pero crear un cobro no lo es: cada `POST` podría crear uno nuevo. La **RFC** (*Request for Comments*, documento con el que se publican las normas de internet) 9110, la norma de HTTP, dice justamente que `POST` no es idempotente. La salida es que la tienda genere, **una sola vez por intención de pago**, una **clave de idempotencia** y la mande en la cabecera `Idempotency-Key`. El grupo HTTPAPI del **IETF** (*Internet Engineering Task Force*, la organización que publica las normas de internet) tiene un borrador sobre esa cabecera, todavía no es una norma.

*Diagrama: **La misma petición dos veces.** Es el ensayo de Leandro, con la clave `bt-1001-7c1e`: la tienda manda el cobro, la respuesta se pierde (cruz naranja) y repite con la **misma** clave y el **mismo** cuerpo. La pasarela reconoce la clave y contesta lo que ya contestó, sin volver a ir al banco.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html#04-diagrama-3))

Lo que Pasarela Ejemplo hace con cada clave:

- **Primera vez:** ejecuta el cobro y guarda la clave, una huella de la petición y la respuesta. Recuerda las claves durante **24 horas**.
- **Misma clave, misma petición:** devuelve la respuesta guardada. No cobra de nuevo.
- **Misma clave, otro cuerpo:** responde `422` con `clave-reutilizada`, porque seguramente es un error del programa.
- **Misma clave mientras la primera sigue en curso:** responde `409` con `peticion-en-curso`; la tienda espera un momento y pregunta otra vez.

La regla para Leandro tiene dos partes. La clave sale de la **intención**, no del intento: se crea cuando la clienta empieza a pagar el pedido y se conserva en todos los reintentos. Y cada operación que mueve dinero lleva la suya: el cobro, la captura, la devolución. El cómo se guarda del lado del servidor es el tema de [Backend y APIs, cap. 16](https://aaramirez.github.io/backend/16-idempotencia.html).

Nota que la tienda tampoco debe confiar en el botón: deshabilitarlo mientras carga ayuda, pero no protege de una recarga, de un corte de red ni de un reintento automático. La clave sí.

### Práctica (en la terminal): La mini pasarela: estados e idempotencia

Sin cuentas ni internet: una pasarela en memoria con las mismas reglas que acabas de leer. En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda esto como `pp04_cobros.py`:

```
# Una pasarela en miniatura: estados de un cobro e idempotencia (en memoria).
import json, hashlib

ESTADOS = {"autorizado": {"capturar": "capturado", "anular": "anulado"},
           "capturado": {"devolver": "devuelto"},
           "devuelto_parcial": {"devolver": "devuelto"}}
RECHAZOS = {"tok_ok": None, "tok_sin_fondos": "51", "tok_no_aprobar": "05", "tok_vencida": "54"}
cobros, claves = {}, {}

def crear(pedido, centavos, token, clave):
    huella = hashlib.sha256(json.dumps([pedido, centavos, token]).encode()).hexdigest()
    if clave in claves:
        anterior, respuesta = claves[clave]
        if anterior != huella:
            return 422, {"error": {"codigo": "clave-reutilizada"}}
        return 201, respuesta
    codigo = RECHAZOS[token]
    cobro = {"id": f"PE-4B1A{len(cobros) + 1:02d}", "pedido": pedido, "monto": centavos,
             "estado": "fallido" if codigo else "autorizado", "devuelto": 0}
    if codigo:
        cobro["rechazo"] = codigo
    cobros[cobro["id"]] = cobro
    claves[clave] = (huella, dict(cobro))
    return 201, dict(cobro)

def actuar(ident, accion, centavos=None):
    cobro = cobros[ident]
    nuevo = ESTADOS.get(cobro["estado"], {}).get(accion)
    if nuevo is None:
        return 409, {"error": {"codigo": "estado-invalido",
                               "mensaje": f"no se puede {accion} un cobro {cobro['estado']}"}}
    if accion == "devolver":
        resto = cobro["monto"] - cobro["devuelto"]
        centavos = resto if centavos is None else centavos
        if not 0 < centavos <= resto:
            return 422, {"error": {"codigo": "monto-excede", "mensaje": f"quedan {resto} centavos"}}
        cobro["devuelto"] += centavos
        if cobro["devuelto"] < cobro["monto"]:
            nuevo = "devuelto_parcial"
    cobro["estado"] = nuevo
    return 200, dict(cobro)

def mostrar(titulo, respuesta):
    codigo, cuerpo = respuesta
    print(f"{titulo}\n   {codigo} {json.dumps(cuerpo, ensure_ascii=False)}")
    return cuerpo

c = mostrar("1. Cobro de prueba", crear("BT-1001", 4200, "tok_ok", "bt-1001-7c1e"))
mostrar("2. Clic doble (misma clave)", crear("BT-1001", 4200, "tok_ok", "bt-1001-7c1e"))
mostrar("3. Misma clave, otro monto", crear("BT-1001", 4300, "tok_ok", "bt-1001-7c1e"))
mostrar("4. Sin fondos", crear("BT-1002", 4200, "tok_sin_fondos", "bt-1002-aa01"))
mostrar("5. Devolver sin capturar", actuar(c["id"], "devolver", 400))
mostrar("6. Capturar al despachar", actuar(c["id"], "capturar"))
mostrar("7. Devolver el envío", actuar(c["id"], "devolver", 400))
mostrar("8. Devolver de más", actuar(c["id"], "devolver", 4000))
mostrar("9. Devolver el resto", actuar(c["id"], "devolver"))
print("Cobros creados:", len(cobros))
```

```
python pp04_cobros.py
```

1. Antes de correrlo, anota qué código esperas en los pasos 3, 5 y 8.
2. Agrega un paso que anule el cobro `PE-4B1A01` después de capturarlo.

**Qué observar:** el clic doble (paso 2) devuelve el mismo cobro y el contador queda en 2, no en 3; cambiar el monto con la misma clave da `422`; devolver antes de capturar da `409`; y el rechazo del paso 4 no es un error: es un cobro `fallido` con su código.

## Avisos (*webhooks*): la pasarela le cuenta a la tienda lo que pasó, aunque nadie pregunte

La respuesta a la petición no lo cuenta todo. La clienta puede cerrar la pestaña antes de que la página vuelva, el banco puede tardar, un pago en efectivo se completa horas después y un contracargo llega semanas más tarde. Por eso la pasarela llama a la tienda cuando algo cambia: es un **webhook** (aviso que un sistema envía a una dirección del otro cuando ocurre un evento). Barro y Telar registra `https://barroytelar.example/avisos/pasarela`.

Un aviso lleva el tipo de evento, el identificador del cobro y su propio identificador (`evt_…`), y una cabecera `PE-Firma`:

```
POST /avisos/pasarela HTTP/1.1
Host: barroytelar.example
PE-Firma: t=1822164000,v1=c9519e887b4bb42990a583ec2071ebea6fd9b5a9fa54d0ac18e5cee679841aef

{"id":"evt_7a21","tipo":"cobro.autorizado","cobro":"PE-4B1A01","monto":4200}
```

`t` es la hora del envío en segundos desde 1970 (esta marca corresponde a las 16:40 del 28-9-2027) y `v1` es la firma **HMAC-SHA256** (*Hash-based Message Authentication Code*, código de autenticación de mensajes con una función de resumen): un sello que solo puede calcular quien conoce el secreto compartido. Se calcula sobre `t`, un punto y los bytes exactos del cuerpo. (El ejemplo usa el secreto ficticio `secreto-de-ejemplo-no-usar`, el mismo de la práctica.)

*Diagrama: **Reintentos y recepción.** Arriba, los momentos en que la pasarela envía el mismo aviso si no recibe una respuesta 2xx, contados desde el primer envío. Abajo, los cuatro pasos de la tienda, en orden.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html#04-diagrama-4))

La tienda hace cuatro cosas, en este orden:

1. **Verificar la firma** sobre los bytes crudos del cuerpo y comprobar que la marca de tiempo sea reciente (cinco minutos). Sin esto, cualquiera podría inventarse un «pagado».
2. **Mirar si ya procesó ese `evt_`.** Los avisos pueden llegar repetidos y en desorden.
3. **Anotarlo y responder `200` rápido.** El trabajo pesado (correo, factura, inventario) va después.
4. **Actuar según el estado actual del cobro,** no solo según el evento que llegó: ante la duda, `GET /v1/cobros/PE-4B1A01`.

Si la tienda no confirma, Pasarela Ejemplo reintenta a 1, 5 y 30 minutos y a 2, 6 y 24 horas (6 reintentos). Si todos fallan, marca el aviso como **fallido** y aparece en el panel. Los detalles de la técnica están en [Backend y APIs, cap. 17](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html).

### Práctica (en la terminal): Un receptor de avisos que no se deja engañar

Este programa levanta una «tienda» en tu computadora (solo en `127.0.0.1`), le manda avisos firmados y prueba los casos difíciles. Usa solo la biblioteca estándar de Python. En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda esto como `pp04_avisos.py`:

```
# Recibe avisos en localhost, comprueba la firma PE-Firma y descarta repetidos.
import hashlib, hmac, json, threading, time, urllib.error, urllib.request
from http.server import BaseHTTPRequestHandler, HTTPServer

SECRETO = b"secreto-de-ejemplo-no-usar"
vistos, intentos = set(), {}

def firmar(marca, cuerpo):
    return hmac.new(SECRETO, f"{marca}.".encode() + cuerpo, hashlib.sha256).hexdigest()

class Tienda(BaseHTTPRequestHandler):
    def do_POST(self):
        cuerpo = self.rfile.read(int(self.headers["Content-Length"]))
        partes = dict(p.split("=", 1) for p in self.headers["PE-Firma"].split(","))
        vigente = abs(time.time() - int(partes["t"])) <= 300
        if not (vigente and hmac.compare_digest(firmar(partes["t"], cuerpo), partes["v1"])):
            return self.responder(400, "firma o marca de tiempo inválida")
        aviso = json.loads(cuerpo)
        intentos[aviso["id"]] = intentos.get(aviso["id"], 0) + 1
        if aviso["id"] == "evt_002" and intentos["evt_002"] == 1:
            return self.responder(503, "la base de datos no responde")
        if aviso["id"] in vistos:
            return self.responder(200, "repetido, ya estaba anotado")
        vistos.add(aviso["id"])
        self.responder(200, f"anotado: {aviso['tipo']} {aviso['cobro']}")

    def responder(self, codigo, texto):
        self.send_response(codigo)
        self.end_headers()
        self.wfile.write(texto.encode())

    def log_message(self, *args):
        pass

def enviar(aviso, puerto, marca=None, alterar=False):
    cuerpo = json.dumps(aviso).encode()
    marca = int(marca or time.time())
    firma = firmar(marca, cuerpo)
    if alterar:
        cuerpo = cuerpo.replace(b"4200", b"4201")
    peticion = urllib.request.Request(f"http://127.0.0.1:{puerto}/avisos/pasarela", data=cuerpo,
                                      headers={"PE-Firma": f"t={marca},v1={firma}"})
    try:
        with urllib.request.urlopen(peticion) as r:
            return r.status, r.read().decode()
    except urllib.error.HTTPError as e:
        return e.code, e.read().decode()

servidor = HTTPServer(("127.0.0.1", 0), Tienda)
puerto = servidor.server_port
threading.Thread(target=servidor.serve_forever, daemon=True).start()

uno = {"id": "evt_001", "tipo": "cobro.autorizado", "cobro": "PE-4B1A01", "monto": 4200}
dos = {"id": "evt_002", "tipo": "cobro.capturado", "cobro": "PE-4B1A01", "monto": 4200}
print("auténtico      ", enviar(uno, puerto))
print("repetido       ", enviar(uno, puerto))
print("alterado       ", enviar(uno, puerto, alterar=True))
print("hora vieja     ", enviar(uno, puerto, marca=time.time() - 3600))
for espera in (0, 1, 2):                 # reintentos con esperas cortas
    time.sleep(espera)
    codigo, texto = enviar(dos, puerto)
    print(f"intento tras {espera} s", (codigo, texto))
    if codigo < 300:
        break
servidor.shutdown()
```

```
python pp04_avisos.py
```

1. Cambia el `3600` de «hora vieja» por `60` y vuelve a correrlo.
2. Comenta las dos líneas que descartan el aviso repetido (`if aviso["id"] in vistos:` y la que sigue) y mira qué pasa.

**Qué observar:** el aviso alterado y el antiguo reciben `400`; el repetido recibe `200` pero no se anota de nuevo; el `evt_002` recibe `503` la primera vez y entra en el reintento. Con 60 segundos, el aviso «viejo» pasa: la ventana de tiempo protege solo de repeticiones antiguas, y para las recientes hace falta la lista de eventos ya vistos.

## Entornos de prueba y tarjetas de prueba

Ninguna tienda prueba con dinero real. La pasarela ofrece un **entorno de pruebas** (*sandbox* o *test mode*): la misma API, con claves `pe_test_…`, sin bancos verdaderos. Al pasar a producción se usan las claves `pe_live_…` y nada más cambia en el código. Cada entorno tiene sus propios pedidos, cobros y avisos, así que el `BT-1001` de prueba no es el `BT-1001` que la clienta comprará el viernes.

Las pasarelas publican **tarjetas de prueba** que provocan resultados a voluntad. Las de Pasarela Ejemplo son ficticias, cumplen la comprobación de Luhn (una cuenta con los dígitos que detecta errores de tecleo) y sirven solo en pruebas, con cualquier vencimiento futuro y cualquier código de seguridad:

| Tarjeta de prueba | Resultado |
|---|---|
| `4444 3333 2222 1111` | aprobada |
| `4444 3333 2222 0519` | rechazada `51`, fondos insuficientes |
| `4444 3333 2222 0055` | rechazada `05`, no aprobar |
| `4444 3333 2222 0543` | rechazada `54`, tarjeta vencida |
| `4444 3333 2222 3224` | pide 3-D Secure con desafío |

Esa tarde Leandro las recorre una por una, comprueba que un rechazo no deje un pedido «pagado», prueba una devolución parcial, hace el clic doble y solo entonces cambia a las claves de producción. El paso a producción tiene su lista corta: claves secretas solo en el servidor, dirección de avisos con HTTPS y secreto distinto, y un pago real de poco monto que se devuelve.

### Práctica (en el navegador): (Opcional) Lo mismo en el entorno de pruebas de una pasarela real

Stripe es un ejemplo del mercado. **Pide crear una cuenta gratuita**; si no quieres registrarte, haz la práctica anterior, que prueba las mismas ideas. Nunca escribas una tarjeta real: el modo de prueba acepta las de su [documentación](https://docs.stripe.com/testing).

1. Entra en el panel en modo de prueba y abre [webhook.site](https://webhook.site) en otra pestaña para obtener una dirección desechable.
2. En el panel, agrega esa dirección como destino de eventos (*webhook*) y elige `payment_intent.succeeded`, `payment_intent.payment_failed`, `charge.succeeded` y `charge.refunded`.
3. Crea un **enlace de pago** (*payment link*) con un producto de 42,00 USD y ábrelo.
4. Paga con `4242 4242 4242 4242` (aprobada), fecha futura y cualquier CVC; después abre el enlace otra vez y prueba con `4000 0000 0000 0002` (rechazada).
5. Sobre el pago aprobado, emite una devolución parcial desde el panel.
6. Vuelve a webhook.site y abre cada aviso recibido.

**Qué observar:** los nombres de los estados que devuelve la API, cuántos avisos llegan por cada acción y la cabecera de firma que trae cada uno. Compáralos con `PE-Firma`: la idea es la misma, el nombre cambia.

## Detrás de la API, en una línea: ISO 8583 hacia el adquirente

Debajo de `POST /v1/cobros`, la pasarela habla con Adquirencia Ejemplo en **ISO 8583**, el formato de mensajes de las transacciones con tarjeta: un pedido `0100` y una respuesta `0110`. La API es la cara amable de esa conversación; el detalle de los campos está en [Procesadores de tarjetas, cap. 6](https://aaramirez.github.io/procesadores-de-tarjetas/06-iso-8583-a-fondo.html).

> **Un caso real.** El grupo de trabajo HTTPAPI del IETF describe la cabecera `Idempotency-Key` en un borrador que recomienda responder `422` cuando una clave se reutiliza con otro contenido y `409` cuando la primera petición todavía está en curso. Varias pasarelas ya aceptaban claves así antes del borrador: es un caso en que la práctica fue delante de la norma.

> **En la práctica.** Si atiendes a comercios, pide siempre el identificador del cobro y el `traceId`, nunca el número de la tarjeta. Si un comercio dice «me cobraron dos veces», pregunta si su programa manda una clave de idempotencia y si reutiliza la misma al reintentar. Si es de tecnología, revisa que la clave secreta no esté en la página ni en la app.

**Lo que te llevas:** Un pago en línea es una máquina de estados: la tienda no adivina, consulta el estado y escucha los avisos.

### Pruébate

- **¿Qué diferencia hay entre anular y devolver?**
  Respuesta: Se anula antes de capturar y el dinero nunca se mueve; se devuelve después de capturar, con un movimiento en sentido contrario.
- **Un cobro responde `201` con `estado: "fallido"` y `rechazo: "51"`. ¿Es un error de la API?**
  Respuesta: No. La petición funcionó; el banco rechazó por fondos insuficientes.
- **La respuesta del cobro se pierde. ¿Qué hace la tienda?**
  Respuesta: Repite la petición con la misma clave de idempotencia, o consulta el estado. No crea una clave nueva.
- **¿Por qué la tienda verifica la firma sobre los bytes crudos?**
  Respuesta: Porque si reconvierte el JSON puede cambiar un espacio u orden y la firma ya no coincide; además sin firma cualquiera puede enviar un aviso falso.
- **¿Qué pasa con una autorización de Pasarela Ejemplo que no se captura?**
  Respuesta: Caduca a los 7 días y el cobro queda anulado.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **UUID** y por qué se usa como clave de idempotencia?
   Pista: busca «UUID versión 4 [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)».
2. ¿Por qué algunas tiendas aceptan avisos solo desde ciertas direcciones IP, además de comprobar la firma, y qué riesgo tiene confiar solo en eso?
   Pista: busca «webhook IP allowlist».
3. ¿Qué es **TLS** y por qué las direcciones de avisos deben ser `https`?
   Pista: busca «transport layer security».
4. ¿Qué pasa con los avisos si el reloj del servidor de la tienda está atrasado, y cómo se mantiene sincronizado?
   Pista: busca «NTP sincronización de reloj».
5. ¿Cómo se guarda un secreto en un servidor sin escribirlo en el código?
   Pista: busca «variables de entorno gestor de secretos».

### Para saber más

- [RFC 9110: semántica de HTTP (en inglés)](https://www.rfc-editor.org/rfc/rfc9110) · norma
- [IETF: la cabecera Idempotency-Key, borrador (en inglés)](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) · borrador
- [RFC 2104: HMAC (en inglés)](https://www.rfc-editor.org/rfc/rfc2104) · norma
- [Stripe: peticiones idempotentes (en inglés)](https://docs.stripe.com/api/idempotent_requests) · referencia
- [Stripe: anular y devolver (en inglés)](https://docs.stripe.com/refunds) · referencia
- [Stripe: recibir webhooks (en inglés)](https://docs.stripe.com/webhooks) · referencia

---

# Pagos recurrentes y tarjeta guardada

*Viernes 15 de octubre de 2027. Patricia se suscribe a la «Caja del mes» de Barro y Telar: 24,00 dólares cada día 15, sin volver a escribir su tarjeta. Tres meses después su tarjeta ya no existe y el cobro de enero pasa igual. Este capítulo explica por qué.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html.

Viernes 15 de octubre de 2027. Jacinta lanza la **«Caja del mes»**: cada día 15, una pieza de cerámica y un tejido de Valle Hondo por **24,00**. Patricia Rojas, su primera clienta, marca la casilla «Guardar mi tarjeta y cobrarme cada mes» y paga con su crédito terminada en **4417**.

A Jacinta le preocupa otra cosa: «¿Cada mes le voy a pedir la tarjeta? ¿Y si cambia de tarjeta? ¿Y si se quiere ir?». Son las tres preguntas de cualquier suscripción. La respuesta corta: el permiso se da una vez, el número no lo guarda la tienda y la puerta de salida tiene que estar a la vista.

> **Imagínalo así.** Es como dejar la llave de tu casa a quien riega las plantas. La das una vez, con instrucciones claras («los lunes, solo el patio»), puedes pedirla de vuelta cuando quieras y, si cambias la cerradura, alguien tiene que entregarle la llave nueva, o el riego se interrumpe.

## Tarjeta guardada (*card on file*): el permiso del cliente y lo que se guarda

**Tarjeta guardada** (*card on file* o *credential on file*, credencial archivada) significa que el comercio o su pasarela recuerda con qué cobrar para no pedirlo otra vez. Guardar el número completo sería guardar el botín, así que se guarda un sustituto.

El permiso se llama **consentimiento** y conviene que sea explícito. Junto a la casilla de Patricia se lee: cuánto (24,00), cada cuánto (el día 15), desde cuándo y cómo se cancela. La tienda conserva esa constancia con fecha y hora: es lo que mostrará si un día alguien pregunta «¿yo autoricé esto?».

| Dónde queda | Qué es | Quién puede leer el número real |
|---|---|---|
| Barro y Telar | un identificador de cliente y la constancia del permiso | nadie: la tienda no tiene el número |
| **Bóveda** (*token vault*) de Pasarela Ejemplo | el almacén protegido que guarda la tarjeta y sus controles, y entrega una referencia | la pasarela |
| Red de tarjetas | un **token de red** (*network token*) para ese comercio | la red y el emisor |

El detalle de las tres clases de token está en el [cap. 7](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html). Aquí basta saber que, además de la bóveda, Pasarela Ejemplo pide a la red un token de red para la tarjeta de Patricia: **`4555 0198 2264 3715`** (el rango `45550198` es el de tokens de comercio electrónico de Banco Ejemplo). Se parece a un número de tarjeta, pero solo sirve para este comercio. Cada cobro lleva, además del token, el dato de seguridad que corresponde a quién lo inicia: si paga la clienta, un criptograma nuevo de un solo uso; si cobra la tienda sola (un **MIT**, *Merchant-Initiated Transaction*, operación iniciada por el comercio, que se explica abajo), lo que fije cada red, junto con la referencia al primer cobro.

Lo que **nunca** se guarda, ni cifrado, es el código de seguridad de tres dígitos (**CVV2**, *Card Verification Value 2*): la norma de la industria lo prohíbe después de autorizar. Por eso un cobro mensual no lo pide.

## Pagos iniciados por el cliente y por el comercio: por qué la red quiere saber la diferencia

No es lo mismo que la clienta toque «Pagar» a que la tienda cobre sola a las seis de la mañana. Las redes lo distinguen:

- **CIT** (*Cardholder-Initiated Transaction*, operación iniciada por el titular): la clienta está presente. Puede autenticarse con **3-D Secure** (el protocolo con el que el banco de la tarjeta comprueba que quien paga es el titular, [cap. 8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html)).
- **MIT** (la operación iniciada por el comercio): la tienda cobra según lo acordado, sin la clienta. No hay a quién preguntarle, así que el mensaje debe decir de dónde viene el permiso.

*Diagrama: **El primer cobro y los que siguen.** Arriba, el CIT: Patricia está presente, aprueba con su huella y la red entrega una **referencia** de esa operación. Abajo, el MIT del mes siguiente: lo lanza la tienda, lleva esa referencia y no pide desafío.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html#05-diagrama-1))

El vínculo es la **referencia a la operación original** (*original transaction reference*, a veces llamada identificador de transacción de la red): el primer cobro autorizado deja un identificador que los siguientes repiten. Al emisor le dice: «esto no es una compra sorpresa; la clienta la pidió y aquí está la primera». Sin esa marca, un cargo que aparece de madrugada sin CVV2 se parece mucho a un fraude, y los bancos lo rechazan más.

En el primer cobro del 15-10 (`PE-A51C10`, autorización `481205`), el banco de Patricia pide un desafío y ella lo aprueba con la huella. Sus datos clave quedan así:

| Campo | 15-10 (CIT) | 15-11 (MIT) |
|---|---|---|
| Quién lo inicia | la clienta | la tienda |
| Autenticación | 3-D Secure con desafío | ninguna: MIT |
| Motivo declarado | primer cobro de una suscripción | cobro recurrente |
| Referencia al primero | (la genera) | la del 15-10 |
| Monto | 24,00 | 24,00 |

En Europa, con la autenticación reforzada de la **PSD2** (*Second Payment Services Directive*, segunda directiva de servicios de pago) como referencia pública, la primera operación de una serie normalmente se autentica y las siguientes de igual monto pueden quedar fuera. Las reglas cambian según la región y la red: conviene preguntar al adquirente qué marcas exige.

## Suscripciones: período de prueba, prorrateo, cambio de plan y cancelación

Una suscripción es un programa con calendario: plan, cliente, próximo cobro y estado. Pasarela Ejemplo lo trae hecho (Patricia tiene la suscripción `PE-SUS-31A8`), y muchas pasarelas también; si no, lo escribe la tienda.

*Diagrama: **Estados de una suscripción.** El camino sano se queda en `activa`. Un cobro rechazado la lleva a `pago pendiente`, donde los reintentos o una tarjeta nueva la devuelven; si se agotan, queda `pausada`.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html#05-diagrama-2))

**Período de prueba** (*trial*): los primeros días no se cobra. La tienda guarda la tarjeta y cobra al terminar. Conviene avisar antes del primer cargo. Barro y Telar no ofrece prueba: la caja se envía y se cobra.

**Prorrateo** (*proration*): ajuste del precio cuando algo cambia a mitad de un período. Supón que Patricia quisiera pasar de la caja de 24,00 a la «Caja grande» de 36,00 el 30 de octubre, cuando del período del 15-10 al 14-11 (31 días) quedan 16. La diferencia es de 12,00 al mes y le corresponde

$$
12{,}00 \times \frac{16}{31} = 6{,}19
$$

(12,00 es la diferencia de precio; 16, los días que faltan; 31, los del período). Se cobra 6,19 y desde el 15-11 paga 36,00. Otras tiendas no prorratean y aplican el cambio desde el próximo período: lo importante es que la regla esté escrita.

**Cambio de plan:** si el nuevo monto es distinto, el MIT sigue citando la referencia original, pero conviene avisar y registrar la aceptación de la clienta.

**Cancelación:** se cierra al final del período ya pagado. Barro y Telar pone un botón «Cancelar» en «Mi suscripción» y un enlace en cada recibo.

Cada cobro emite su aviso (`cobro.capturado` o `cobro.fallido`, [cap. 4](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html)) y lleva su clave de **idempotencia** (*idempotency*, que repetir la misma petición no la ejecute dos veces): una sola por suscripción y por mes, para que un programador que corre dos veces no cobre dos veces. De los 24,00 la pasarela descuenta 3,40 % más 0,30, es decir 1,12, y abona 22,88.

Ahora juega doce meses.

> **Laboratorio interactivo: La suscripción mensual**
>
> Crea el plan, elige cómo guarda la tarjeta la tienda y si el plan cambia a mitad. En el mes ocho la tarjeta de la clienta deja de servir. Antes de correr los doce cobros, apuesta cuántos pasarán.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html#05-lab-1

## La tarjeta que vence o se reemplaza: los servicios de actualización de tarjetas

Las tarjetas vencen, se pierden y se reemplazan. Si la tienda guardó el número o el vencimiento, el cobro siguiente rebota. Hay dos soluciones que actúan en lugares distintos:

- **Actualizador de tarjetas** (*account updater*): Visa Account Updater y Mastercard Automatic Billing Updater son ejemplos públicos. El emisor informa a la red el número o el vencimiento nuevo (o que la cuenta se cerró) y los comercios o pasarelas inscritos los reciben, normalmente al consultar antes de cobrar.
- **Token de red:** el token no cambia. La red actualiza a qué tarjeta real apunta.

*Diagrama: **El cobro que sobrevive a la tarjeta.** El 11-1-2028 Banco Ejemplo bloquea la 4417 y el 12-1 emite la 0181. El 15-1-2028 la tienda cobra como si nada: el token es el mismo y la red lo lleva a la tarjeta nueva.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html#05-diagrama-3))

Eso es lo que le pasa a Patricia. El lunes 10 de enero de 2028 aparece un cargo de 89,00 que no reconoce; el martes 11 lo reclama y su banco bloquea la 4417; el miércoles 12 emite la tarjeta terminada en **0181**. El sábado 15 de enero el MIT de 24,00 sale con el mismo token y queda aprobado (`PE-D90A17`, autorización `719354`). Ella no hizo nada.

Los cobros de Patricia:

| Fecha | Cobro | Tipo | Autorización | Tarjeta detrás del token |
|---|---|---|---|---|
| 15-10-2027 | `PE-A51C10` | CIT | `481205` | 4417 |
| 15-11-2027 | `PE-B27E44` | MIT | `530962` | 4417 |
| 15-12-2027 | `PE-C38F02` | MIT | `668410` | 4417 |
| 15-1-2028 | `PE-D90A17` | MIT | `719354` | 0181 |

No todas las suscriptoras tienen token de red. A otra clienta, de un banco que todavía no lo ofrece, Pasarela Ejemplo le guarda la tarjeta (terminada en **7390**, vence 11/27) en su bóveda. El 15-12-2027 el cobro vuelve con `54`, tarjeta vencida. La pasarela consulta el actualizador, al día siguiente recibe el vencimiento nuevo y el reintento del 18-12 se aprueba. La clienta tampoco hizo nada, pero perdió tres días.

*Diagrama: **El actualizador de tarjetas en acción.** ① El banco de la clienta informa a la red el vencimiento nuevo. ② y ③ El 15-12 el cobro vuelve con `54`. ④ y ⑤ El 16-12 la pasarela consulta y recibe el dato. ⑥ y ⑦ El 18-12 el reintento se aprueba.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html#05-diagrama-5))

El actualizador no es magia: solo cubre emisores y comercios inscritos, no llega a todos los países y puede informar que la cuenta se cerró, caso en el que no hay número nuevo. Entonces queda pedirle la tarjeta a la clienta.

## Reintentos inteligentes: cuándo volver a intentar un cobro rechazado y cuándo no

Cuando un MIT falla, la tienda no tiene a la clienta delante. El código de rechazo dice qué hacer:

| Código | Qué dijo el emisor | Qué hace la tienda |
|---|---|---|
| `14`, `41`, `43`, `46`, `57` | tarjeta inexistente, perdida, robada, cuenta cerrada o transacción no permitida al titular | **no reintentar**: pedir otra |
| `54` | vencida | actualizador; si no, pedir datos |
| `51`, `61`, `65` | sin fondos o límite | reintentar otro día (el sueldo llega) |
| `05` | rechazo genérico | reintentar pocas veces y espaciado |
| `91`, `96` | banco o sistema caído | reintentar en unas horas |

*Diagrama: **Qué hacer según el código.** Cada rama termina en una acción. Abajo, el tope de Barro y Telar: aunque un código permita reintentar, no se insiste sin fin.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html#05-diagrama-4))

Insistir tiene costo. Las redes de tarjetas limitan cuántas veces se puede reintentar un mismo cobro en un período de 30 días, multan a quien se pasa y prohíben reintentar ciertos rechazos. Las cifras han cambiado en los últimos años, así que hay que preguntarlas al adquirente. Además cada reintento le deja un rastro a la clienta. Barro y Telar fija una regla simple: **hasta 4 intentos en 14 días** (el día 15, +3, +7 y +14) y, si ninguno pasa, pausa la suscripción y le escribe.

Las pasarelas venden **reintentos inteligentes** (*smart retries*): un modelo elige el momento con más probabilidad de éxito según el historial. Stripe, como ejemplo del mercado, lo documenta así. Sirve, pero la regla de no reintentar un `43` no la decide ningún modelo.

Un aviso amable ayuda tanto como el reintento: «no pudimos cobrar tu caja; actualiza tu tarjeta aquí», con un enlace a la página de la pasarela, no con un formulario por correo.

> **Laboratorio interactivo: Reintentos**
>
> Elige cuándo y cuántas veces se reintenta según el código de rechazo, apuesta cuántos clientes se recuperan y corre mil cobros fallidos simulados. Busca la política que recupera más sin pasarse.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html#05-lab-2

### Práctica (en la terminal): El cobrador de suscripciones

Un programa de tres meses con tres clientas inventadas: una con tarjeta que vence, otra con saldo justo y otra con tarjeta robada. En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda esto como `pp05_cobrador.py`:

```
# Cobrador de suscripciones con reintentos (fechas simuladas, sin dinero real).
from datetime import date, timedelta

CUOTA = 2400                                        # 24,00 en centavos
NUNCA = {"14", "41", "43", "46", "57"}
POLITICA = [0, 3, 7, 14]                            # días después del día de cobro

def banco(tarjeta, dia):
    """El banco simulado: devuelve '00' o un código de rechazo."""
    if tarjeta["estado"] == "robada":
        return "43"
    if dia >= tarjeta["vence"]:
        return "54"
    if dia in tarjeta.get("sin_saldo", []):
        return "51"
    return "00"

def actualizador(tarjeta, dia):
    """Servicio de actualización: el emisor informa el vencimiento nuevo."""
    if tarjeta["estado"] == "ok" and tarjeta["vence"] <= dia:
        tarjeta["vence"] = date(2030, 11, 30)
        return True
    return False

def cobrar_mes(nombre, tarjeta, dia, con_actualizador):
    for d in POLITICA:
        fecha = dia + timedelta(days=d)
        codigo = banco(tarjeta, fecha)
        print(f"  {fecha:%d-%m-%Y} {nombre}: {codigo}")
        if codigo == "00":
            return True
        if codigo in NUNCA:
            break
        if codigo == "54" and con_actualizador and actualizador(tarjeta, fecha):
            print("      actualizador: vencimiento nuevo recibido")
    print(f"      {nombre}: suscripción pausada")
    return False

for con in (False, True):
    print("\nCon actualizador de tarjetas" if con else "\nSin actualizador")
    clientas = {
        "vence en noviembre": {"estado": "ok", "vence": date(2027, 12, 1)},
        "saldo justo": {"estado": "ok", "vence": date(2029, 1, 1), "sin_saldo": [date(2027, 12, d) for d in range(15, 20)]},
        "tarjeta robada": {"estado": "robada", "vence": date(2029, 1, 1)},
    }
    cobrado = 0
    for mes in (date(2027, 11, 15), date(2027, 12, 15), date(2028, 1, 15)):
        for nombre, t in list(clientas.items()):
            if cobrar_mes(nombre, t, mes, con):
                cobrado += CUOTA
            else:
                del clientas[nombre]
    print(f"Cobrado: {cobrado / 100:.2f}".replace(".", ","))
```

Antes de correrlo, calcula cuánto se cobra en total con y sin actualizador. Luego ejecútalo:

```
python pp05_cobrador.py
```

1. Compara tu cuenta con los dos totales.
2. Cambia `POLITICA` a `[0, 1, 2, 3]` y mira qué pasa con la clienta del saldo justo.

**Qué observar:** la tarjeta robada se intenta una sola vez; sin actualizador, la tarjeta vencida agota sus cuatro intentos y la suscripción se pausa; con actualizador, el total pasa de 96,00 a 144,00. Con los reintentos pegados (días 0 a 3), la clienta del saldo justo, que vuelve a tener dinero el 20-12, se queda sin suscripción: el calendario importa tanto como la cantidad.

## La baja fácil: reglas de protección al consumidor sobre suscripciones

Una suscripción que cuesta más cancelar que contratar genera reclamos, contracargos y mala fama. Las leyes de consumo van en esa dirección, aunque cambian por país:

- En **Estados Unidos**, la FTC (*Federal Trade Commission*, Comisión Federal de Comercio) aprobó en 2024 la regla llamada «Click-to-Cancel», que exigía que cancelar fuera tan fácil como contratar. Un tribunal federal de apelaciones la **anuló en julio de 2025**, por un defecto de procedimiento, antes de que se aplicara del todo. La FTC conserva otras herramientas y algunos estados tienen sus propias leyes.
- En la **Unión Europea**, la directiva de derechos de los consumidores (2011/83/UE) da, en las ventas a distancia, un plazo general de 14 días para desistir, con excepciones.

Más allá de la ley, las prácticas que evitan problemas son estas: decir el precio y la frecuencia antes de pagar, mandar recibo de cada cargo, avisar antes de subir el precio o de terminar una prueba, dejar cancelar desde la misma cuenta y sin llamadas, y confirmar la baja por escrito.

### Práctica (en el navegador): Lee cómo marca el mercado un cobro guardado

Sin registro y solo lectura. Abre la documentación pública de Stripe, como ejemplo, sobre [operaciones iniciadas por el cliente y por el comercio](https://docs.stripe.com/payments/cits-and-mits) y sobre [guardar la tarjeta durante el pago](https://docs.stripe.com/payments/save-during-payment).

1. Busca qué parámetro indica que el cobro será «sin el cliente presente».
2. Anota qué texto o casilla pide mostrar al cliente para guardar la tarjeta.
3. Compara con [Visa Account Updater](https://developer.visa.com/capabilities/vau): ¿quiénes participan?

**Qué observar:** el permiso se pide al guardar, no al cobrar; la marca de «sin cliente» cambia cómo trata el emisor la operación; y la actualización de tarjetas involucra a emisores, adquirentes y comercios, no solo a la pasarela.

> **Un caso real.** En julio de 2025 un tribunal federal de apelaciones de Estados Unidos anuló la regla «Click-to-Cancel» de la FTC pocos días antes de su entrada en vigor. La lección para un comercio no es que ya pueda complicar la baja: es que las reglas cambian y conviene diseñar la cancelación fácil por decisión propia.

> **En la práctica.** Ante un cliente que dice «me siguen cobrando», busca la constancia del consentimiento, la fecha de la baja pedida y el identificador de la suscripción. Si atiendes reclamos en un banco, fíjate en la marca MIT: ayuda a saber si fue un cobro pactado. Si eres comercio, revisa cada mes cuántas suscripciones se perdieron por tarjeta vencida.

**Lo que te llevas:** Cobrar todos los meses depende de dos cosas: marcar bien quién inició el pago y mantener viva la tarjeta guardada.

### Pruébate

- **¿Qué diferencia un CIT de un MIT?**
  Respuesta: En el CIT la clienta está y puede autenticarse; en el MIT la tienda cobra según lo acordado y cita la operación original.
- **¿Por qué el cobro de Patricia del 15-1-2028 pasó con la 4417 cancelada?**
  Respuesta: Porque la tienda usa un token de red y la red lo apunta a la tarjeta nueva.
- **¿Qué se reintenta y qué no: `43` o `51`?**
  Respuesta: No se reintenta `43` (robada); `51` (sin fondos) puede reintentarse otro día, con tope.
- **¿Qué se guarda junto con el permiso?**
  Respuesta: Qué se cobra, cuánto, cada cuánto, cómo cancelar, y la fecha y hora en que la clienta aceptó.
- **¿Cuánto es el prorrateo de pasar de 24,00 a 36,00 con 16 días de 31 restantes?**
  Respuesta: 6,19.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **verificación de cuenta** de monto 0,00 y para qué la usan las tiendas?
   Pista: busca «zero amount authorization account verification».
2. ¿Qué son los códigos de consejo al comercio (*merchant advice codes*) que envía una red junto con un rechazo?
   Pista: busca «Mastercard merchant advice code».
3. ¿Qué hace un **planificador de tareas** (*cron*) y por qué un cobrador mensual depende de él?
   Pista: busca «cron job».
4. ¿Cómo tratan las reglas de tu país los cobros automáticos que el cliente no reconoce?
   Pista: busca en la autoridad de consumo de tu país «cargos recurrentes».

### Para saber más

- [Stripe: operaciones iniciadas por el cliente y el comercio (en inglés)](https://docs.stripe.com/payments/cits-and-mits) · referencia
- [Visa Account Updater (en inglés)](https://developer.visa.com/capabilities/vau) · producto
- [Mastercard Automatic Billing Updater (en inglés)](https://developer.mastercard.com/product/automatic-billing-updater-abu) · producto
- [Stripe: reintentos inteligentes (en inglés)](https://docs.stripe.com/billing/revenue-recovery/smart-retries) · referencia
- [Stripe: prorrateos (en inglés)](https://docs.stripe.com/billing/subscriptions/prorations) · referencia
- [Directiva 2011/83/UE de derechos de los consumidores](https://eur-lex.europa.eu/eli/dir/2011/83/oj) · norma

---

# Otros medios de pago: billeteras, transferencias, QR y compra ahora, paga después

*Lunes 8 de noviembre de 2027. Viene diciembre y Jacinta quiere que nadie abandone la compra porque no encontró cómo pagar. Agrega billeteras del teléfono, PagoAhora, efectivo en Farmacias Ejemplo y Paga Luego. Cada uno tiene su costo, su plazo y su riesgo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html.

Lunes 8 de noviembre de 2027. Barro y Telar vendió 64 pedidos en octubre y Jacinta sabe por experiencia que en diciembre vendrá mucho más. Se sienta con la lista de medios que ofrece Pasarela Ejemplo y pregunta: «¿Los pongo todos? ¿Cuánto me cuesta cada uno? ¿Cuándo sé que de verdad me pagaron?».

Desde hoy el *checkout* muestra cinco caminos: tarjeta, billetera del teléfono, PagoAhora, efectivo con referencia y Paga Luego.

> **Imagínalo así.** Una tienda física que solo acepta billetes pierde a quien no lleva efectivo; la que acepta todo necesita una caja con varios compartimientos y alguien que cuadre cada uno. Los medios de pago en línea son esos compartimientos: cada uno llena la venta por un lado distinto y se cuenta aparte.

*Diagrama: **Cinco caminos, un solo informe.** A la izquierda, lo que elige la clienta; al centro, la red que mueve el dinero en cada caso; a la derecha, la pasarela, que los presenta a la tienda con la misma **API** (*Application Programming Interface*, interfaz de programación, la forma en que un programa le pide cosas a otro) y un solo archivo de cuadre.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-diagrama-1))

| Medio | Comisión en Barro y Telar (venta nacional) |
|---|---|
| Tarjeta y billetera del teléfono | 3,40 % + 0,30 |
| PagoAhora | 0,90 % (0,60 % de PagoAhora y 0,30 % de la pasarela) |
| Efectivo con referencia | 1,20 por pago |
| Paga Luego | 5,00 % |

En los cuatro casos el abono a la cuenta de la tienda sigue el calendario de la pasarela: dos días hábiles después.

Antes de ver cómo funciona cada medio, prueba con lo que sabes de la tarjeta: para cada uno, decide cuándo puede despachar la tienda y si el pago se puede revertir con un **contracargo** (*chargeback*, la devolución forzada que el banco de la clienta pide a la tienda).

> **Laboratorio interactivo: Un pago, cinco caminos**
>
> La misma compra de 42,00 por cinco medios. En cada uno, decide en qué momento la tienda puede despachar y si el pago se puede revertir, y luego recorre los pasos.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-lab-2

## Billeteras en la web y en la app: pagar con un toque

Una **billetera digital** (*digital wallet*) guarda la tarjeta en el teléfono o en el navegador y permite pagar con un toque y la huella, sin escribir nada. Apple Pay y Google Pay son ejemplos públicos. En el fondo sigue siendo un pago con tarjeta: viaja por la red de tarjetas y la tienda paga la misma tarifa. La diferencia está en lo que se envía:

- En lugar del número real va un **token del dispositivo** y un código que cambia en cada compra ([cap. 7](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html)).
- La autenticación la hace el propio teléfono (huella, rostro o código), así que casi siempre hay menos pasos.
- En la web, la página pide el botón a través de una interfaz del navegador, como la **Payment Request API** (*API de solicitud de pago*) del consorcio W3C (*World Wide Web Consortium*, el que fija las normas de la web), o de la biblioteca de cada billetera; en una app, del sistema operativo.

Para Barro y Telar, la ganancia es que desaparece el formulario en el teléfono, donde escribir 16 dígitos es incómodo. La billetera en el mostrador, acercando el teléfono al terminal, es otro tema: [Puntos de venta, cap. 9](https://aaramirez.github.io/puntos-de-venta/09-billeteras-y-softpos.html).

## Transferencias y pagos inmediatos desde el *checkout*

**PagoAhora** es el sistema de pagos inmediatos del banco central del país: el dinero pasa de la cuenta del cliente a la del receptor en segundos. Desde el *checkout* hay dos formas:

- En la **computadora**, la página muestra un código **QR** (*Quick Response*, respuesta rápida) que la clienta escanea con la app de su banco.
- En el **teléfono**, la página salta a la app del banco (*app switch*), que ya trae monto y comercio, y vuelve a la tienda al terminar.

*Diagrama: **Un pago con PagoAhora.** La tienda no recibe datos de la cuenta de la clienta: solo la confirmación. El aviso `cobro.capturado` es la señal para despachar.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-diagrama-2))

Una venta de 42,00 por PagoAhora cuesta 0,38 y le llegan 41,62. No existe «autorizar y capturar después»: el dinero ya salió, así que el cobro va directo a `capturado`. Y aunque es barato, **no tiene contracargo** como la tarjeta: si algo sale mal, la devolución la decide la tienda y es un pago nuevo en sentido contrario. La clienta gana velocidad y pierde esa protección.

Los rieles de fondo (quién liquida, el alias por celular, los límites) están en [Switch transaccional, cap. 7](https://aaramirez.github.io/switch-transaccional/07-pagos-inmediatos.html). Por ejemplo, PagoAhora limita a las personas a 5 000 de día y 1 000 entre las 20:00 y las 06:00, lo que casi nunca toca una venta de artesanías.

## Pago con QR y efectivo con referencia en un comercio cercano

El QR es una **forma de mostrar** una orden de pago, no un medio por sí mismo: detrás puede haber una transferencia inmediata, una billetera o una tarjeta. Lo que lo hace útil es que evita copiar números. El formato y los QR de comercios en el país se explican en [Switch transaccional, cap. 8](https://aaramirez.github.io/switch-transaccional/08-pagos-moviles.html).

**Efectivo con referencia** sirve a quien no tiene cuenta, desconfía de la tarjeta o cobra en billetes. La tienda entrega un número y la clienta paga en una caja: en este caso, las de **Farmacias Ejemplo**, corresponsal no bancario del país.

*Diagrama: **Pago en efectivo.** El cobro nace `creado` y sin dinero. Solo cuando Farmacias Ejemplo informa el pago pasa a `capturado`. Si nadie paga en 48 horas, queda `fallido`.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-diagrama-3))

Tres cosas que Jacinta debe saber:

1. La venta **no está hecha** cuando la clienta elige efectivo. No se despacha hasta el aviso de pago.
2. Las piezas reservadas quedan bloqueadas 48 horas. Con pocas unidades, conviene decidir si se reservan.
3. La devolución es incómoda: no hay tarjeta a la que abonar, así que hay que pedir una cuenta o devolver en la farmacia, según el acuerdo.

El número lleva un **dígito de control** (*check digit*), calculado de los demás, para que un error de tecleo en la caja se detecte antes de cobrar.

### Práctica (en la terminal): Una referencia de efectivo con dígito de control

En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda esto como `pp06_referencia.py`:

```
# Una referencia de pago en efectivo: número con dígito de control y plazo de 48 horas.
from datetime import datetime, timedelta
import secrets

def digito(numero):
    """Dígito de control de Luhn para un número dado sin él."""
    total = 0
    for i, c in enumerate(reversed(numero)):
        n = int(c) * (2 if i % 2 == 0 else 1)
        total += n - 9 if n > 9 else n
    return str((10 - total % 10) % 10)

def crear(pedido, centavos, ahora):
    base = "77" + "".join(str(secrets.randbelow(10)) for _ in range(9))
    return {"referencia": base + digito(base), "pedido": pedido, "centavos": centavos,
            "vence": ahora + timedelta(hours=48), "estado": "creado"}

def pagar(cobro, referencia, centavos, cuando):
    if len(referencia) != 12 or digito(referencia[:-1]) != referencia[-1]:
        return "referencia mal escrita"
    if referencia != cobro["referencia"]:
        return "referencia desconocida"
    if cobro["estado"] == "capturado":
        return "ya estaba pagada: no se cobra otra vez"
    if cuando > cobro["vence"]:
        cobro["estado"] = "fallido"
        return "vencida"
    if centavos != cobro["centavos"]:
        return "el monto no coincide"
    cobro["estado"] = "capturado"
    return "pago aceptado"

inicio = datetime(2027, 11, 8, 18, 0)
cobro = crear("BT-1084", 4200, inicio)
r = cobro["referencia"]
print("Referencia:", r, " vence:", cobro["vence"].strftime("%d-%m %H:%M"))
mal = r[:5] + str((int(r[5]) + 1) % 10) + r[6:]
print("Un dígito mal   :", pagar(cobro, mal, 4200, inicio))
print("Paga menos      :", pagar(cobro, r, 4000, inicio + timedelta(hours=5)))
print("Paga a las 20 h :", pagar(cobro, r, 4200, inicio + timedelta(hours=20)))
print("Vuelve a pagar  :", pagar(cobro, r, 4200, inicio + timedelta(hours=21)))
print("Estado final    :", cobro["estado"])
otro = crear("BT-1086", 4200, inicio)
print("Paga a las 50 h :", pagar(otro, otro["referencia"], 4200, inicio + timedelta(hours=50)), "->", otro["estado"])
```

Antes de correrlo, anota qué esperas al pagar a las 50 horas. Luego ejecútalo:

```
python pp06_referencia.py
```

1. Compara con lo que anotaste.
2. Intercambia dos dígitos vecinos en la referencia (modifica la variable `mal`) y vuelve a probar.

**Qué observar:** un dígito mal escrito se rechaza sin consultar ningún cobro; pagar dos veces no duplica; vencido el plazo, el cobro queda `fallido`. El dígito de control detecta los errores de una cifra y la mayoría de los intercambios de vecinas, no todos.

## Compra ahora, paga después (BNPL): quién presta y quién asume el riesgo

**BNPL** (*Buy Now, Pay Later*, compra ahora y paga después) es un préstamo corto en el momento de la compra. En el país ficticio del curso lo ofrece **Paga Luego**: cuatro cuotas quincenales sin interés para la clienta. Para una compra de 42,00, paga 10,50 al comprar y otras tres veces cada quince días (8-11, 22-11, 6-12 y 20-12).

*Diagrama: **Quién presta y quién cobra.** Paga Luego le paga a la tienda una sola vez, con su comisión descontada, y le cobra a la clienta en cuatro partes. Si la clienta deja de pagar, la pérdida no es de la tienda.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-diagrama-4))

La tienda paga 5,00 % (2,10 sobre 42,00) y recibe 39,90 en dos días hábiles. A cambio, Paga Luego **asume el riesgo de impago**. Es más caro que la tarjeta: se justifica si la clienta compra más o compra algo que de otro modo no compraría, y eso hay que medirlo.

Del lado de la clienta, es **crédito**, aunque no lo parezca. Hay que mostrar cuánto y cuándo, qué pasa si se atrasa y quién atiende un reclamo. Las reglas se están endureciendo: en el Reino Unido, la autoridad financiera (FCA, *Financial Conduct Authority*) regula estos créditos desde el 15 de julio de 2026, y en la Unión Europea la directiva de crédito al consumo (2023/2225) se aplica desde el 20 de noviembre de 2026. Las devoluciones también se complican: si la clienta devuelve el collar, hay que avisar a Paga Luego para que ajuste o cancele las cuotas.

## Débito directo y domiciliación

El **débito directo** (*direct debit*), o **domiciliación**, es una autorización para que un tercero retire dinero de la cuenta del cliente en fechas pactadas: típico en servicios públicos, seguros y gimnasios. No usa tarjeta, así que no hay vencimiento que rompa el cobro, pero tiene sus propias reglas de devolución. En la zona **SEPA** (*Single Euro Payments Area*, zona única de pagos en euros) de Europa, como referencia, la directiva de servicios de pago da al pagador **8 semanas** para pedir el reembolso de un débito autorizado y hasta **13 meses** para reclamar uno no autorizado. Eso es un plazo mucho más largo que la inmediatez de una transferencia, y la tienda debe planear para él.

*Diagrama: **Un débito directo, de la firma al reembolso.** ① La clienta firma el **mandato** (*mandate*, su permiso escrito). ② a ④ En la fecha pactada la tienda presenta el cobro y el dinero pasa de un banco al otro. ⑤ y ⑥ Si la clienta pide el reembolso dentro del plazo, su banco le devuelve el dinero y lo recupera del banco de la tienda.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-diagrama-6))

Barro y Telar no lo ofrece: su suscripción va con tarjeta ([cap. 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html)), que se activa en el momento y no exige mandato bancario.

## Medios locales: por qué en cada país gana uno distinto

No hay un medio de pago universal. Gana el que la gente ya usa, que depende de cuántos tienen cuenta o tarjeta, de qué impulsó el banco central y de las costumbres. Ejemplos públicos:

| País | Medio | Qué es |
|---|---|---|
| Brasil | **Pix** (noviembre de 2020) | pago inmediato del banco central; muchos comercios cobran con QR |
| Brasil | **boleto** | comprobante que se paga en banco o comercio |
| India | **UPI** (*Unified Payments Interface*, abril de 2016) | interfaz de pagos inmediatos con alias |
| Países Bajos | **iDEAL** (2005) | pago en línea desde la banca del cliente |
| Kenia | **M-Pesa** (2007) | dinero en el teléfono, sin cuenta bancaria |
| México | **OXXO** | efectivo con referencia en tiendas |

Para vender fuera, la regla práctica es preguntar qué usa el cliente de allí antes de abrir la venta. Pasarelas como dLocal, Adyen, Checkout.com o Mercado Pago, mencionadas solo como ejemplos públicos, ofrecen conectores a medios locales; cada uno llega con su plazo, su moneda y su forma de devolver.

Elige ahora cuáles activar.

> **Laboratorio interactivo: Elige tus medios**
>
> Activa y desactiva medios en el *checkout* de Barro y Telar. Antes de calcular, apuesta cuál es el medio que más aporta. Mira conversión, costo, plazo y riesgo de reversión para mil visitantes simulados.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-lab-1

*Diagrama: **Cuándo sabe la tienda que cobró.** La columna del medio es el momento en que puede contar con la venta; la de la derecha, qué se puede reclamar después.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/06-otros-medios-de-pago.html#06-diagrama-5))

### Práctica (en la terminal): Cuánto cuesta cada medio

En la carpeta `pasarelas-de-pago`, con el entorno activado, guarda esto como `pp06_medios.py`:

```
# Qué le cuesta a la tienda cada medio de pago y cuándo llega el dinero.
from datetime import date, timedelta
from decimal import Decimal, ROUND_HALF_UP

C = Decimal("0.01")

def redondear(x):
    return x.quantize(C, rounding=ROUND_HALF_UP)

MEDIOS = {  # nombre: (porcentaje, fijo por pago, puede haber contracargo)
    "tarjeta": ("3.40", "0.30", True),
    "billetera": ("3.40", "0.30", True),
    "PagoAhora": ("0.90", "0.00", False),
    "efectivo": ("0.00", "1.20", False),
    "Paga Luego": ("5.00", "0.00", False),
}

def dias_habiles(desde, n):
    d = desde
    while n:
        d += timedelta(days=1)
        if d.weekday() < 5:                    # sin feriados en este ejemplo
            n -= 1
    return d

def resumen(monto, fecha):
    print(f"Venta de {monto} el {fecha:%d-%m-%Y}")
    print(f"{'medio':<11}{'comisión':>9}{'neto':>8}  abono       contracargo")
    for nombre, (pct, fijo, contra) in MEDIOS.items():
        com = redondear(monto * Decimal(pct) / 100) + Decimal(fijo)
        abono = dias_habiles(fecha, 2)
        print(f"{nombre:<11}{com:>9}{monto - com:>8}  {abono:%d-%m-%Y}  {'sí' if contra else 'no'}")

resumen(Decimal("42.00"), date(2027, 11, 8))
```

```
python pp06_medios.py
```

1. Cambia la venta a `Decimal("8.00")` y compara los netos.
2. Cambia la fecha a un viernes y mira cuándo llega el dinero.

**Qué observar:** con ventas chicas, el fijo de 1,20 del efectivo pesa más que un porcentaje; con ventas grandes, pesa menos que la tarjeta. El contracargo aparece solo en tarjeta y billetera, y el día de abono salta los fines de semana (el programa no conoce los feriados).

### Práctica (en el navegador): ¿Qué sabe tu navegador de pagos?

Sin registro y solo lectura. Con la documentación de [Payment Request API](https://developer.mozilla.org/en-US/docs/Web/API/Payment_Request_API) abierta en una pestaña, abre la consola del navegador (F12) en esta misma página y escribe, una línea a la vez:

```
window.isSecureContext
typeof window.PaymentRequest
typeof window.ApplePaySession
```

1. Anota el resultado y repítelo en el navegador del teléfono o en otro navegador.
2. No pulses ningún botón de pago ni escribas tarjetas.

**Qué observar:** las billeteras exigen un **contexto seguro** (HTTPS) y no están en todos los navegadores: por eso la pasarela decide qué botón mostrar según quién visita.

> **Un caso real.** Pix, el sistema de pagos inmediatos del banco central de Brasil, se lanzó en noviembre de 2020 y en pocos años pasó a ser uno de los medios más usados del país, también en las compras en línea. Muestra que un medio nuevo gana cuando es barato para el comercio y simple para el cliente.

> **En la práctica.** Antes de activar un medio, pregunta cuánto cuesta, cuándo llega el dinero, cómo se devuelve y cómo aparece en el reporte. Si atiendes reclamos, pregunta primero con qué medio se pagó: de eso depende qué puede hacer el cliente y quién responde.

**Lo que te llevas:** Cada medio de pago trae su propio riesgo, costo y plazo: ofrecer los que usa el cliente sube la venta, pero cada uno se cuadra distinto.

### Pruébate

- **¿Cuándo puede despachar la tienda una venta en efectivo con referencia?**
  Respuesta: Cuando llega el aviso de pago (estado `capturado`), no cuando la clienta elige efectivo.
- **¿Cuánto recibe Barro y Telar de una venta de 42,00 con Paga Luego y quién pierde si no paga?**
  Respuesta: 39,90; la pérdida es de Paga Luego.
- **¿Por qué PagoAhora no tiene «anulación»?**
  Respuesta: Porque el dinero ya se movió; para devolver se ordena un pago nuevo.
- **¿Qué diferencia una billetera de una tarjeta escrita a mano?**
  Respuesta: Viaja un token del dispositivo y la autenticación la hace el teléfono.
- **¿Por qué conviene mostrar solo los medios que sirven al visitante?**
  Respuesta: Para no alargar el formulario ni ofrecer opciones que no puede usar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **alias** en un sistema de pagos inmediatos y qué datos esconde?
   Pista: busca «alias pagos instantáneos».
2. ¿Qué es un **mandato** de débito directo y cómo se cancela?
   Pista: busca «SEPA mandate».
3. ¿Cómo calcula una entidad de BNPL si presta o no en un segundo?
   Pista: busca «scoring buy now pay later».
4. ¿Qué es un código **EMV QR** y qué campos lleva?
   Pista: busca «EMV QR code specification».
5. ¿Qué moneda y tipo de cambio aplican a una venta hecha con un medio local de otro país?
   Pista: busca «local payment methods settlement currency».

### Para saber más

- [W3C: Payment Request API (en inglés)](https://www.w3.org/TR/payment-request/) · norma
- [Google Pay API (en inglés)](https://developers.google.com/pay/api) · referencia
- [Apple Pay para desarrolladores (en inglés)](https://developer.apple.com/apple-pay/) · referencia
- [Stripe: medios de pago (en inglés)](https://docs.stripe.com/payments/payment-methods/overview) · referencia
- [FCA: regulación de compra ahora, paga después (en inglés)](https://www.fca.org.uk/firms/regulating-buy-now-pay-later) · norma
- [Directiva (UE) 2023/2225 de crédito al consumo](https://eur-lex.europa.eu/eli/dir/2023/2225/oj) · norma
- [Pix (en inglés, Wikipedia)](https://en.wikipedia.org/wiki/Pix_(payment_system)) · introducción

---

# Tokenización: el número que no sirve si te lo roban

*Jueves 2 de diciembre. Los noticieros hablan de una tienda en línea robada y Jacinta pregunta qué guarda la suya. La respuesta es una lista de números que, fuera de su sitio, no sirven para nada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html.

Jueves 2 de diciembre de 2027. Los noticieros cuentan que a una tienda en línea le robaron la base de datos con las tarjetas de sus clientes. **Jacinta Albornoz** lee la nota dos veces y le escribe a **Leandro Ugueto**: «Si nos pasa a nosotros, ¿qué se llevan?». Barro y Telar acaba de entrar en la temporada de navidad y guarda la tarjeta de quien pagó con la opción «recordarla» y la de las clientas suscritas a la «Caja del mes».

Leandro abre la base de datos de la tienda y se la muestra. En la fila de Patricia hay un texto raro, la marca, los cuatro últimos dígitos y la fecha de vencimiento. **No está el número de su tarjeta.** Este capítulo explica qué es ese texto raro, qué otros números sustitutos existen y por qué un ladrón que se los lleva se queda casi con las manos vacías.

## La analogía de la ficha del guardarropa: sirve para recuperar el abrigo, no para abrir la casa

> **Imagínalo así.** En el guardarropa de un teatro entregas tu abrigo y te dan una ficha con el número 58. Con ella recuperas tu abrigo ahí, esa noche. Si alguien la encuentra en la calle, no puede abrir tu casa ni sacar abrigos de otro teatro: la ficha no tiene tus llaves ni tu dirección. Solo significa algo para quien guarda la lista que une el 58 con tu abrigo.

La **tokenización** (*tokenization*) hace lo mismo con la tarjeta. Cambia el **PAN** (*Primary Account Number*, número principal de la cuenta, los 16 dígitos) por un **token** (*token*, ficha), un valor sustituto. Quien guarda la lista que une el token con el número real se llama **bóveda** (*token vault*). Un token bien hecho cumple tres cosas:

- no se puede calcular el PAN a partir de él (no es un cifrado del número que se «abre» con una clave);
- sirve solo en un contexto concreto: un comercio, una tienda en línea, un teléfono;
- se puede desactivar sin cambiar la tarjeta.

La diferencia con **cifrar** (*encryption*) es importante: un dato cifrado se puede recuperar con la clave, y si el ladrón se lleva también la clave, recupera el número. Un token no tiene clave que robar: la correspondencia está en otra parte.

Hay tres clases de token que Patricia usa sin darse cuenta:

| Token | Quién lo crea | Qué tiene Patricia | Sirve en |
|---|---|---|---|
| **De la pasarela** | Pasarela Ejemplo, en su bóveda | `tok_pe_7QM2XA9K4D` (ficticio) | Barro y Telar, a través de esa pasarela |
| **De la red** | la red de tarjetas, como proveedora de tokens | `4555 0198 2264 3715` | compras en internet de este comercio |
| **Del dispositivo** | la red, al cargar la tarjeta en la billetera | `4555 0199 4071 6633` | el teléfono de Patricia |

El resumen de estos tres tokens está en [Cómo funciona un banco, cap. 16](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html). Aquí se abren uno por uno.

## El token de la pasarela: la bóveda que guarda el número por la tienda

Cuando Patricia escribe su tarjeta en el *checkout* de Barro y Telar, la casilla no es de la tienda: es un marco de Pasarela Ejemplo ([cap. 3](https://aaramirez.github.io/pasarelas-de-pago/03-el-checkout.html)). El número viaja del navegador a la pasarela sin pasar por el servidor de Jacinta. La pasarela lo guarda cifrado en su **bóveda** y le devuelve a la tienda un token.

*Diagrama: **La bóveda de la pasarela.** ① El número, el vencimiento y el **CVV2** (*Card Verification Value 2*, el código de seguridad de tres dígitos, que la pasarela no conserva después de autorizar) van del navegador a la bóveda sin tocar la tienda. ② La tienda recibe un token y los cuatro últimos dígitos. ③ Para cobrar de nuevo, manda el token. ④ Solo dentro de la pasarela el token se convierte otra vez en el número, que sigue el camino normal al adquirente. ⑤ y ⑥ La respuesta vuelve.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html#07-diagrama-1))

Lo que queda en la base de la tienda, para Patricia:

```
cliente:   Patricia Rojas
token:     tok_pe_7QM2XA9K4D
marca:     Visa            (como ejemplo de red)
ultimos4:  4417
vence:     04/32
```

Con esos cuatro últimos dígitos Jacinta puede decirle a una clienta «la que termina en 4417». El número completo no lo tiene, y por eso no lo puede perder.

## El token de la red y el proveedor de servicios de tokens (TSP): un token por comercio y un criptograma por compra

El token de la pasarela protege la base de la tienda, pero el número real sigue viajando hasta el adquirente, la red y el emisor. El **token de red** (*network token*) va más allá: la propia **red de tarjetas** emite un sustituto que viaja en lugar del PAN casi todo el recorrido.

Lo define la especificación **EMV de tokenización de pagos** (*EMV Payment Tokenisation*; **EMV** viene de *Europay, Mastercard, Visa*, las tres marcas que iniciaron la norma), publicada desde 2014 por **EMVCo** (la organización de las redes que mantiene las normas EMV). Sus papeles principales:

| Papel | En inglés | Qué hace | En el caso |
|---|---|---|---|
| **Proveedor de servicios de tokens** | *Token Service Provider*, **TSP** | genera los tokens y guarda la correspondencia con el PAN | la red de tarjetas |
| **Solicitante de tokens** | *Token Requestor* | pide tokens en nombre de un uso concreto y tiene un identificador propio | Pasarela Ejemplo, para Barro y Telar |
| **Emisor** | *issuer* | autoriza que su tarjeta se convierta en token y verifica al titular si hace falta | Banco Ejemplo |

En el mercado, Visa lo ofrece como Visa Token Service y Mastercard como Mastercard Digital Enablement Service (ejemplos públicos).

Un token de red **parece un número de tarjeta**: tiene 16 dígitos, pasa la comprobación de **Luhn** (*Luhn algorithm*, una cuenta con los dígitos que detecta errores de tecleo) y sale de un rango reservado del emisor (en Banco Ejemplo, el `45550198` es el de tokens de comercio electrónico). Así los sistemas que ya entienden tarjetas lo aceptan sin cambios. Pero trae tres límites propios:

- **Vencimiento propio**, que no tiene por qué coincidir con el de la tarjeta.
- **Controles de dominio** (*Token Domain Restriction Controls*): se define dónde vale. El de Patricia solo sirve en compras por internet de Barro y Telar. En otra tienda, o en una caja física, la red lo rechaza.
- **Criptograma** (*token cryptogram*): un dato calculado con una clave que solo tiene quien recibió el token, distinto en cada compra y ligado a sus datos. Si alguien copia el mensaje y lo repite, no sirve.

La especificación agrega el **PAR** (*Payment Account Reference*, referencia de la cuenta de pago), un identificador de 29 caracteres ligado a la cuenta que hay detrás del PAN y de sus tokens. Sirve para que el comercio reconozca que dos pagos vienen de la misma cuenta, por ejemplo para programas de puntos, sin ver el número. No permite cobrar.

### Cómo nace el token de Patricia

El 15 de octubre Patricia se suscribió a la «Caja del mes» ([cap. 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html)). En ese momento Pasarela Ejemplo pidió el token de red:

*Diagrama: **La emisión de un token de red.** El solicitante no lo crea: lo pide. La red pregunta al emisor, que puede aprobar, rechazar o pedir que la titular pruebe quién es (línea punteada). El resultado es un token con su propio vencimiento.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html#07-diagrama-2))

### Cómo se usa en un cobro

*Diagrama: **El token viaja en lugar del número.** El ejemplo es un cobro que inicia la clienta, por eso lleva criptograma. El proveedor de tokens revisa dos cosas antes de cambiar el token por el PAN: que el comercio y el canal estén permitidos y que el criptograma corresponda. El emisor ve el número real y decide como siempre. La respuesta vuelve con el token, así que la pasarela nunca ve el PAN de este cobro.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html#07-diagrama-3))

Ese paso ③ se llama **destokenización** (*detokenization*) y ocurre del lado de la red. Cada cobro lleva, además del token, el dato de seguridad que corresponde a quién lo inicia: si paga la clienta, un criptograma nuevo de un solo uso; si cobra la tienda sola (**MIT**, *Merchant-Initiated Transaction*, operación iniciada por el comercio, como la suscripción de diciembre), lo que fije cada red, junto con la referencia al primer cobro. El mensaje de autorización es el de siempre, ISO 8583 ([Cómo funciona un banco, cap. 13](https://aaramirez.github.io/banca/13-iso-8583.html)), con campos para el token y el criptograma.

Para probar qué se lleva un ladrón, roba tú mismo la base.

> **Laboratorio interactivo: Roba la base**
>
> Elige qué guarda la tienda de la tarjeta de Patricia, roba la base de datos y, antes de ver cada resultado, predice si el ladrón lo logra. Prueba también el caso en que se lleva la clave secreta de la tienda, la que permite a su programa llamar a la **API** (*Application Programming Interface*, interfaz de programación) de la pasarela.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html#07-lab-1

Con el laboratorio hecho, volvamos a dos detalles del token de la pasarela:

- **El token es de la pasarela, no de la tienda.** Si Barro y Telar cambia de pasarela, los tokens no le sirven a la nueva. Las pasarelas suelen ofrecer una **migración de la bóveda** (*vault migration*) entre proveedores certificados, que se pide por escrito y tarda.
- **La clave secreta vale oro.** Quien tenga la clave `pe_live_…` de la tienda puede llamar a la API y crear cobros con los tokens guardados. No obtiene el número, y el dinero cae en la cuenta de Barro y Telar, pero puede cobrar de más o devolver dinero. Si se filtra, se **rota** (*rotate*, se cambia por una nueva) de inmediato.

La pasarela, por su parte, está obligada a proteger esa bóveda como la joya del sistema: ahí sí están los números.

### Práctica (en la terminal): Construye una bóveda y un token de red de juguete

En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda este programa como `tok07_boveda.py`. Usa solo la biblioteca estándar y números ficticios; no se conecta a nada. El criptograma simulado es un **HMAC** (*Hash-based Message Authentication Code*, código de autenticación de mensajes basado en hash: un sello que solo calcula quien tiene la clave).

```
# Bóveda de pasarela y token de red, simulados. Todos los números son ficticios.
# Simplificación: aquí todo cobro lleva criptograma; en la realidad, en los que inicia
# la tienda sola (MIT) cada red fija qué acompaña al token.
import hashlib, hmac, secrets

PAN = "4555011356984417"          # la crédito de Patricia
NUEVO_PAN = "4555011355260181"    # la que recibe tras el fraude
TOKEN_RED = "4555019822643715"    # token de red para Barro y Telar

def luhn(numero):
    suma = 0
    for i, d in enumerate(reversed(numero)):
        n = int(d)
        if i % 2:
            n = n * 2 - 9 if n > 4 else n * 2
        suma += n
    return suma % 10 == 0

boveda = {}                                 # en la pasarela: token -> número

def token_de_pasarela(pan):
    token = "tok_pe_" + secrets.token_hex(5)
    boveda[token] = pan
    return token

red = {TOKEN_RED: {"pan": PAN, "comercio": "PEJ-SUB-004127",
                   "clave": secrets.token_bytes(32), "contador": 0, "activo": True}}
usados = set()

def criptograma(token, centavos, comercio, contador):
    dato = f"{token}|{centavos}|{comercio}|{contador}".encode()
    return hmac.new(red[token]["clave"], dato, hashlib.sha256).hexdigest()[:16]

def pedir_criptograma(token, centavos, comercio):
    red[token]["contador"] += 1
    n = red[token]["contador"]
    return n, criptograma(token, centavos, comercio, n)

def autorizar(token, centavos, comercio, contador, sello):
    t = red[token]
    if not t["activo"]:
        return "rechazado: token suspendido"
    if comercio != t["comercio"]:
        return "rechazado: el token no vale en este comercio"
    if not hmac.compare_digest(sello, criptograma(token, centavos, comercio, contador)):
        return "rechazado: criptograma no corresponde"
    if (token, contador) in usados:
        return "rechazado: criptograma ya usado"
    usados.add((token, contador))
    return f"aprobado (el emisor ve el PAN ····{t['pan'][-4:]})"

print("Luhn:", luhn(PAN), luhn(NUEVO_PAN), luhn(TOKEN_RED))
tok = token_de_pasarela(PAN)
print("La tienda guarda:", tok, "····" + PAN[-4:])
n, c = pedir_criptograma(TOKEN_RED, 2400, "PEJ-SUB-004127")
print("1. Cobro legítimo:        ", autorizar(TOKEN_RED, 2400, "PEJ-SUB-004127", n, c))
print("2. El mismo, repetido:    ", autorizar(TOKEN_RED, 2400, "PEJ-SUB-004127", n, c))
print("3. Monto cambiado:        ", autorizar(TOKEN_RED, 99900, "PEJ-SUB-004127", n, c))
print("4. En otro comercio:      ", autorizar(TOKEN_RED, 2400, "OTRA-TIENDA", n, c))

print("-- El banco reemplaza la tarjeta --")
red[TOKEN_RED]["pan"] = NUEVO_PAN
n, c = pedir_criptograma(TOKEN_RED, 2400, "PEJ-SUB-004127")
print("5. Mismo token, otro PAN: ", autorizar(TOKEN_RED, 2400, "PEJ-SUB-004127", n, c))
print("La bóveda de la pasarela sigue en ····" + boveda[tok][-4:])

red[TOKEN_RED]["activo"] = False
n, c = pedir_criptograma(TOKEN_RED, 2400, "PEJ-SUB-004127")
print("6. Token suspendido:      ", autorizar(TOKEN_RED, 2400, "PEJ-SUB-004127", n, c))
```

Antes de correrlo, predice cuáles de los seis intentos aprobará el emisor. Luego ejecútalo:

```
python tok07_boveda.py
```

Después, cambia el último dígito de `TOKEN_RED` y mira qué dice Luhn.

**Qué observar:** aprueban el 1 y el 5. El 2 falla porque el criptograma ya se usó, el 3 porque el sello no corresponde al monto y el 4 porque el token no vale fuera de su comercio. Fíjate también en qué número queda en la bóveda y en la red después del reemplazo: lo usarás en el laboratorio de la tarjeta reemplazada, más abajo. Es un modelo simplificado: el juguete pone criptograma a todo cobro (en un MIT real cada red fija qué acompaña al token) y un criptograma real lo calculan normas de las redes con claves protegidas en hardware.

## El token del dispositivo: la tarjeta que se carga en la billetera del teléfono y quién la aprueba

Patricia tiene además su tarjeta en la billetera del teléfono. Al agregarla, la billetera no guarda el plástico: pide a la red un token para **ese aparato**, que [Cómo funciona un banco, cap. 16](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html) llama **DPAN** (*Device Primary Account Number*, número de cuenta del dispositivo). En el caso es `4555 0199 4071 6633` ([cómo se usa en la tienda física](https://aaramirez.github.io/puntos-de-venta/09-billeteras-y-softpos.html)).

*Diagrama: **El alta en la billetera.** La billetera pide, la red pregunta al emisor y el emisor manda: puede aprobar directo, pedir una verificación (un código o la app del banco) o rechazar. Sin ese paso, a un ladrón le bastaría fotografiar una tarjeta ajena para cargarla en su teléfono.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html#07-diagrama-4))

El token del teléfono se diferencia de los anteriores por dónde vive: en un **elemento seguro** (*secure element*, un chip protegido) o en un entorno protegido del sistema, y cada pago lleva un código generado allí. La documentación pública de Apple, por ejemplo, explica que el número de cuenta del dispositivo se guarda en ese chip, no en sus servidores, y que ni Apple ni el teléfono envían el número real de la tarjeta al comercio.

Lo que aprueba el emisor al dar de alta pesa: si verifica mal, un estafador que consiguió los datos de una tarjeta por engaño puede cargarla en su propio teléfono. La autenticación del titular en la app del banco se ve en [Banca digital, cap. 4](https://aaramirez.github.io/banca-digital/04-autenticacion-fuerte.html).

En las compras en línea, cuando Patricia paga con la billetera en el *checkout*, la tienda recibe un token y un criptograma de una sola compra; guardarlos no permite volver a cobrar.

### Práctica (en el navegador): Lee qué queda y qué no queda en el teléfono

Abre el artículo público de Apple sobre [seguridad y privacidad de Apple Pay](https://support.apple.com/en-us/101554) (en inglés; Apple es un ejemplo del mercado, no necesitas cuenta).

1. Busca dónde se guarda el *Device Account Number*.
2. Busca qué recibe el comercio en una tienda y en una app o sitio web.
3. Busca qué se puede hacer si se pierde el aparato.

**Qué observar:** el número sustituto vive en el chip seguro del aparato y no en los servidores de Apple; el comercio recibe ese número y un código de seguridad por transacción, nunca el número real; y al perder el teléfono se puede suspender o borrar sin anular la tarjeta física.

## El ciclo de vida del token: se suspende, se renueva y sobrevive al cambio de tarjeta

Un token no es para siempre. La especificación habla de su **ciclo de vida** (*lifecycle management*): se activa, se suspende, se actualizan sus datos y se elimina. Lo puede disparar el emisor, el solicitante o la red.

Antes de ver los casos, prueba con el más común: la tarjeta cambia o desaparece y llega el siguiente cobro.

> **Laboratorio interactivo: La tarjeta reemplazada**
>
> Elige qué guardó la tienda, qué le pasa a la tarjeta y si hay actualizador de tarjetas. Predice si el siguiente cobro de 24,00 pasa antes de verlo.
>
> Predice: ¿pasa el siguiente cobro de 24,00 de la «Caja del mes»?
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html#07-lab-2

*Diagrama: **La vida de un token de red.** Se solicita, queda activo, se puede suspender y reactivar, y termina eliminado. La flecha que vuelve sobre «Activo» es la más útil: cuando el banco cambia la tarjeta, lo que cambia es lo que hay detrás del token, no el token.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/07-tokenizacion.html#07-diagrama-5))

Casos que le pueden pasar a Barro y Telar:

| Qué ocurre | Quién avisa | Efecto en el token |
|---|---|---|
| Patricia pierde el teléfono | ella, al banco o a la billetera | se suspende o elimina el token del dispositivo; la tarjeta sigue |
| El banco sospecha fraude | el emisor | suspende el token mientras investiga |
| Se reemplaza la tarjeta | el emisor | el token sigue; la red lo apunta al número nuevo |
| Se cierra la cuenta | el emisor | el token se elimina |
| Patricia borra su tarjeta guardada en la tienda | la tienda, a la pasarela | se borra el token de la pasarela y se pide eliminar el de red |

El 11 de enero de 2028, cuando Banco Ejemplo bloquee la 4417, y el 12, cuando le dé a Patricia la tarjeta terminada en 0181, el token `4555 0198 2264 3715` seguirá siendo el mismo y la suscripción pasará, como cuenta el [cap. 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html). En cambio, quien guardó el número, o una bóveda que no recibió aviso del cambio, se quedará con una tarjeta muerta.

Ojo: el token de dispositivo no siempre sobrevive solo; según el emisor, el teléfono puede pedir que la titular vuelva a verificar la tarjeta nueva.

## Cifrado punto a punto, en una línea (a fondo en Cómo funciona un banco, cap. 21)

En una caja física, el **cifrado punto a punto** (**P2PE**, *point-to-point encryption*) cifra los datos de la tarjeta en el terminal hasta el lugar donde se descifran; la tokenización reemplaza el dato guardado y son complementarios ([Criptografía bancaria](https://aaramirez.github.io/banca/21-criptografia-bancaria.html)).

## Lo que reduce del alcance de PCI DSS, en una línea (a fondo en el cap. 22)

**PCI DSS** (*Payment Card Industry Data Security Standard*, estándar de seguridad de datos de la industria de tarjetas) se aplica a quien guarda, procesa o transmite el PAN: un sistema que solo tiene tokens y no puede convertirlos de vuelta puede quedar fuera de buena parte del **alcance** (*scope*), pero la bóveda y la destokenización siguen dentro, y la página de pago todavía puede tener obligaciones ([Estándares de seguridad](https://aaramirez.github.io/banca/22-estandares-de-seguridad.html)).

> **En la práctica.** Si tu comercio dice «no guardamos tarjetas», pregunta qué guarda exactamente: ¿un token de la pasarela, de red, o el número «por si acaso» en un correo, una hoja de cálculo o un registro de errores? Los números completos aparecen donde nadie los busca, y ahí es donde se roban.

> **Un caso real.** Una tienda en línea de la región guardaba el número completo de las tarjetas en una columna «para que el cliente no tuviera que escribirlo» y, de paso, dejaba copias en los registros de errores del servidor. Al migrar a tokens de su pasarela descubrió que la limpieza difícil no era la tabla de clientes, sino las copias antiguas en registros y respaldos. La regla de diseño que quedó: el número nunca entra al sistema de la tienda.

**Lo que te llevas:** Un token sirve en un solo lugar para una sola cosa: si se lo roban de ahí, no sirve en ningún otro.

### Pruébate

- **¿Qué diferencia hay entre un número cifrado y un token?**
  Respuesta: El cifrado se revierte con la clave; el token no se calcula a partir del número, y la correspondencia vive en una bóveda aparte.
- **¿Qué se lleva un ladrón que roba la base de una tienda que guarda tokens de pasarela?**
  Respuesta: Tokens, marca y últimos cuatro dígitos. Fuera de esa pasarela y de ese comercio no sirven; el peligro mayor es que se lleve además la clave secreta.
- **¿Quién genera un token de red y quién lo pide?**
  Respuesta: Lo genera el proveedor de servicios de tokens (la red); lo pide un solicitante registrado, como la pasarela en nombre de la tienda, con la aprobación del emisor.
- **¿Para qué sirve el criptograma de cada compra?**
  Respuesta: Para que copiar el mensaje no permita repetirlo: el sello está ligado a esa compra y solo lo calcula quien tiene la clave del token.
- **¿Qué pasa con el token de red si el banco reemplaza la tarjeta?**
  Respuesta: El token sigue igual y la red lo apunta al número nuevo.
- **¿Por qué el emisor interviene al cargar una tarjeta en la billetera?**
  Respuesta: Para verificar que quien la carga es el titular; si no, los datos robados bastarían para usarla desde otro teléfono.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **elemento seguro** (*secure element*) y en qué se diferencia de guardar claves en la memoria normal del teléfono?
   Pista: busca «secure element smartphone».
2. ¿Cómo funciona una **bóveda** de tokens para que ni los administradores puedan leer los números?
   Pista: busca «HSM key management tokenization vault».
3. ¿Qué es un **rango de tokens** y quién reparte esos rangos?
   Pista: mira cómo se asignan los números IIN según ISO/IEC 7812.
4. ¿Qué otras cosas además de las tarjetas se tokenizan (cuentas bancarias, datos personales)?
   Pista: busca «tokenization of bank account numbers» y «data masking».
5. ¿Qué pide hoy tu pasarela para migrar tus tarjetas guardadas a otra?
   Pista: busca «vault migration» en su documentación pública.

### Para saber más

- [EMVCo: tokenización de pagos (inglés)](https://www.emvco.com/emv-technologies/payment-tokenisation/) · norma
- [EMVCo: guía de casos de uso de la tokenización de pagos (inglés, PDF)](https://www.emvco.com/wp-content/uploads/2023/03/EMVCo-Payment-Tokenisation-A-Guide-To-Use-Cases-v2.2.1.pdf) · referencia
- [PCI SSC: guía sobre tokenización y alcance de PCI DSS (inglés, PDF)](https://www.pcisecuritystandards.org/documents/Tokenization_Guidelines_Info_Supplement.pdf) · guía
- [Apple: seguridad y privacidad de Apple Pay (inglés)](https://support.apple.com/en-us/101554) · documentación de ejemplo
- [PCI SSC: cifrado punto a punto (inglés)](https://www.pcisecuritystandards.org/standards/p2pe/) · norma

---

# 3-D Secure: probar que quien paga es el dueño

*Domingo, 02:14. Un programa empieza a probar mil tarjetas robadas con pagos de 1,00 en Barro y Telar. Para frenarlo, y para vender con tranquilidad al resto, hay que saber preguntarle al banco quién está al otro lado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html.

Domingo 12 de diciembre de 2027, 02:14. Nadie mira la tienda. Barro y Telar tiene entre sus productos una «donación» de **1,00** para el taller. Un **robot** (*bot*, un programa que actúa como si fuera un cliente) la encontró y empieza a comprarla una y otra vez, cada vez con una tarjeta distinta. No quiere donar: quiere saber **qué tarjetas robadas todavía sirven**. A las 02:31, después de 41 pagos aprobados, las reglas de Pasarela Ejemplo lo cortan.

**Casilda Ochoa**, gerenta de riesgo y afiliación de Pasarela Ejemplo, lo explica el lunes a Jacinta: «La defensa más fuerte es preguntarle al banco de la tarjeta si conoce a quien está pagando. Se llama 3-D Secure». Este capítulo abre ese protocolo con una compra normal, la primera venta de la tienda, y al final vuelve al ataque.

## La analogía del portero que llama al dueño del apartamento antes de dejar pasar

> **Imagínalo así.** Llega un visitante a un edificio. El portero reconoce a la vecina del tercero y la deja pasar sin más. A un desconocido, llama al apartamento: «¿Lo esperas?». Si la dueña dice que sí, entra; si dice que no, no. Y si el dueño del apartamento no contesta, el portero decide qué hacer y asume las consecuencias.

El portero es la tienda con su pasarela; el dueño del apartamento es el **emisor** (*issuer*), el banco que entregó la tarjeta. **3-D Secure** (**3DS**) es el protocolo con el que el comercio le pregunta al emisor, antes de cobrar, si quien compra es el titular. Lo publica **EMVCo** (la organización de las redes que mantiene las especificaciones EMV) y cada red lo ofrece con su nombre comercial.

Un poco de historia, verificable en los anuncios de EMVCo:

| Versión | Publicada | Qué trajo |
|---|---|---|
| 3-D Secure 1 | antes de 2016 | una página del banco con contraseña, casi siempre olvidada; las grandes redes la apagaron en octubre de 2022 |
| EMV 3DS 2.0 | octubre de 2016 | datos del dispositivo, pensada también para aplicaciones móviles |
| EMV 3DS 2.1.0 | 31 de octubre de 2017 | las redes dejaron de admitirla en septiembre de 2024 |
| EMV 3DS 2.2.0 | 14 de diciembre de 2018 | exenciones de la norma europea, autenticación iniciada por el comercio y desacoplada |
| EMV 3DS 2.3.1 | 29 de septiembre de 2022 | más datos, verificación fuera de banda y confirmación segura de pago |

[Cómo funciona un banco, cap. 16](https://aaramirez.github.io/banca/16-pasarelas-de-pago.html) resume las piezas y los estados; aquí se ven los mensajes, los datos y las decisiones por dentro.

## Los tres dominios: comercio y adquirente, red, y emisor

El «3-D» son **tres dominios** (*three domains*): tres territorios con responsable y reglas propios, que se hablan solo por mensajes definidos.

*Diagrama: **Quién vive en cada dominio.** El comercio y su pasarela (dominio del adquirente), el directorio de la red (dominio de interoperabilidad) y el emisor con su titular (dominio del emisor). Ninguno necesita ver los sistemas del otro: solo intercambian mensajes.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-diagrama-1))

Esta separación importa por una razón práctica: la tienda no decide si la clienta es quien dice ser y el emisor no ve las páginas de la tienda. Cada uno responde por lo suyo, y eso permite decir quién paga cuando algo falla.

## Las piezas: servidor 3DS, servidor de directorio y servidor de control de acceso (ACS) del emisor

| Pieza | En inglés | Quién la opera | Qué hace |
|---|---|---|---|
| **Servidor 3DS** | *3DS Server* | la pasarela o el comercio | arma la petición, la envía y entrega el resultado a la tienda |
| **Servidor de directorio** | *Directory Server*, DS | la red de tarjetas | sabe qué emisor y qué ACS atienden cada rango de números |
| **Servidor de control de acceso** | *Access Control Server*, ACS | el emisor o su procesador | puntúa el riesgo, decide y, si hace falta, muestra el desafío |

En el caso, Procesadora Ejemplo opera el ACS de Banco Ejemplo, y el servidor 3DS es de Pasarela Ejemplo. El servidor 3DS pregunta de antemano al directorio qué rangos participan y qué versión admiten, con mensajes de **preparación** (**PReq** y **PRes**, *Preparation Request* y *Response*), para no preguntar en cada compra.

## Sin fricción y con desafío: los datos del dispositivo y la decisión del emisor

El mensaje central es la **AReq** (*Authentication Request*, petición de autenticación). La idea de 3DS 2 es enviar mucho contexto para que el emisor decida sin molestar. Un primer paso es el **método 3DS** (*3DS Method*): antes de la AReq, el ACS carga una página en un marco oculto que lee datos del equipo.

Parte de lo que viaja en la AReq de la primera venta, la de Patricia el 1 de octubre (formato simplificado, identificadores ficticios):

```
{
  "messageType": "AReq",  "messageVersion": "2.2.0",
  "threeDSServerTransID": "8f3c2a10-5b7e-4d91-a6c4-2e9d0b17c5a8",
  "deviceChannel": "02",                        (02 = navegador)
  "purchaseAmount": "4200", "purchaseCurrency": "840", "purchaseExponent": "2",
  "purchaseDate": "20271002014000",             (UTC: 21:40 local del día 1)
  "merchantName": "Barro y Telar", "mcc": "5970",
  "browserLanguage": "es", "browserScreenWidth": "393", "browserScreenHeight": "852",
  "browserColorDepth": "24", "browserTZ": "240",
  "browserUserAgent": "Mozilla/5.0 (…)", "browserIP": "203.0.113.45",
  "shipIndicator": "01"                         (envío a la dirección del titular)
}
```

El **MCC** (*Merchant Category Code*, código de categoría del comercio) 5970 es el de las tiendas de arte y artesanías. La respuesta es la **ARes** (*Authentication Response*, respuesta de autenticación), con el campo `transStatus`:

| `transStatus` | Significa | Qué pasa |
|---|---|---|
| `Y` | autenticado | se autoriza |
| `N` | no autenticado | no se autoriza |
| `U` | no se pudo (por ejemplo, el ACS no responde) | decide el comercio: la pasarela puede pedir la autorización sin autenticar |
| `A` | intento: hubo prueba de que se intentó, sin participación del emisor | se puede autorizar |
| `C` | se requiere desafío | se abre la ventana del ACS |
| `D` | desafío por un canal aparte (**desacoplado**, *decoupled*), desde la versión 2.2 | se espera el resultado |
| `R` | rechazado por el emisor | no autorizar ni reintentar |
| `I` | solo informativo: el emisor acepta la preferencia pedida por el comercio, desde la 2.2 | se sigue sin desafío |

*Diagrama: **Sin fricción.** El emisor contesta `Y` de inmediato con un código de prueba. La titular no escribe nada: solo ve una rueda girando un instante. ① corre oculto, ③ y ④ son la misma pregunta que atraviesa la red, y ⑦ va por el camino normal de la autorización.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-diagrama-2))

Mientras dura esta consulta, el cobro aparece en la **API** (*Application Programming Interface*, interfaz de programación) de Pasarela Ejemplo como `requiere_autenticacion` ([cap. 4](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html)), aunque después resulte sin fricción. Si el ACS no responde (`U`), la pasarela puede pedir la autorización sin autenticar: la venta sigue, pero el fraude queda del lado del comercio.

Cuando hay éxito, la ARes trae dos pruebas que viajan en la autorización:

- el **valor de autenticación** (*authentication value*), 28 caracteres que ligan la prueba a esa compra; Visa lo llama **CAVV** (*Cardholder Authentication Verification Value*, valor de verificación de la autenticación del titular) y Mastercard, AAV (*Accountholder Authentication Value*);
- el **ECI** (*Electronic Commerce Indicator*, indicador de comercio electrónico), dos dígitos que resumen el resultado: en Visa `05` autenticado, `06` intento y `07` sin autenticar; en Mastercard `02`, `01` y `00`.

La primera venta: Patricia ya era clienta conocida del ACS de su banco y el monto es bajo, así que la respuesta fue `Y` con ECI `05`. El cobro `PE-9C2D10` se autorizó con la prueba adjunta (autorización `615093`). El 15-10, al guardar la tarjeta para la suscripción, el mismo banco sí pidió el desafío ([cap. 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html)).

La tienda también puede **opinar**. En la AReq va un indicador de preferencia (`threeDSRequestorChallengeInd`): sin preferencia, sin desafío, pido desafío o el desafío es obligatorio. El emisor la escucha, pero **decide él**.

Juega a ser el emisor: cambia el equipo, la dirección o la hora y mira cuándo deja pasar y cuándo pregunta.

> **Laboratorio interactivo: El flujo 3DS**
>
> Configura la compra y el dispositivo, predice si habrá desafío y sigue cada mensaje entre servidor 3DS, directorio y ACS. Cuando haya desafío, decides también qué hace quien está al otro lado.
>
> Predice qué decidirá el emisor antes de avanzar.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-lab-1

### Práctica (en la terminal): Un ACS de juguete

En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda como `acs08.py`. Las reglas y los pesos son inventados; un emisor real usa modelos mucho más ricos, con historial de la tarjeta y del equipo.

```
# Un ACS de juguete: puntúa el riesgo y contesta un estado de 3-D Secure.

def puntaje(compra):
    p = 0
    if compra["monto"] >= 640:
        p += 30
    elif compra["monto"] >= 185:
        p += 15
    p += 35 * compra["equipo_nuevo"]
    p += 20 * compra["direccion_nueva"]
    p += 25 * compra["hora_o_pais_raro"]
    p += 15 * compra["cuenta_nueva"]
    return p

def decidir(compra, emisor="responde"):
    if emisor == "no participa":
        return "A", "06", "intento: la tienda puede autorizar"
    if emisor == "no responde":
        return "U", "07", "no se pudo: decide el comercio"
    p = puntaje(compra)
    if p >= 90:
        return "R", "-", "rechazada: no autorizar ni reintentar"
    if p >= 30:
        return "C", "-", "desafío"
    return "Y", "05", "sin fricción"

def compra(monto, equipo=0, direccion=0, hora=0, cuenta=0):
    return {"monto": monto, "equipo_nuevo": equipo, "direccion_nueva": direccion,
            "hora_o_pais_raro": hora, "cuenta_nueva": cuenta}

casos = [("Patricia, 1-10, collar", compra(42)),
         ("Equipo nuevo, 185", compra(185, equipo=1)),
         ("Dirección nueva y cuenta de hoy", compra(42, direccion=1, cuenta=1)),
         ("Todo raro, 640", compra(640, 1, 1, 1, 1))]

for nombre, c in casos:
    estado, eci, texto = decidir(c)
    print(f"{nombre:32} puntos={puntaje(c):3}  transStatus={estado}  ECI={eci:2}  {texto}")

for emisor in ("no participa", "no responde"):
    estado, eci, texto = decidir(compra(42), emisor)
    print(f"Emisor que {emisor:21} transStatus={estado}  ECI={eci}  {texto}")
```

Ejecútalo:

```
python acs08.py
```

1. Sube el umbral del desafío de 30 a 40 (en `decidir`) y predice qué casos cambian.
2. Agrega una regla para una compra de 1,00 repetida y decide cuántos puntos vale.

**Qué observar:** salen `Y` para Patricia, `C` para el equipo nuevo y para la dirección nueva con cuenta del día, y `R` cuando todo es raro. Con el umbral en 40, la dirección nueva con cuenta del día (35 puntos) pasa a `Y`. Cambiar un umbral mueve dinero: desafiar más frena fraude y también ventas.

## El desafío: clave de un solo uso, aprobación en la app o biometría

Si la ARes dice `C`, la pasarela recibe la dirección del ACS y el navegador abre una ventana (un marco) contra él. La petición es la **CReq** (*Challenge Request*) y la respuesta final, la **CRes** (*Challenge Response*). El emisor comunica el resultado al servidor 3DS por el directorio con la **RReq** (*Results Request*), que se contesta con la **RRes** (*Results Response*).

*Diagrama: **Con desafío.** ④ y ⑨ van directo entre el teléfono y el ACS; la tienda no ve qué escribe la titular. El resultado oficial no es el que dice el navegador, sino la RReq que llega por el directorio (⑥ y ⑦).* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-diagrama-3))

Lo que el emisor puede pedir:

| Prueba | Qué es | Punto débil |
|---|---|---|
| **Clave de un solo uso** (*one-time password*, **OTP**) por mensaje de texto | un código que se escribe en la ventana | se puede pedir por engaño o desviar con un cambio de SIM (*Subscriber Identity Module*, el chip de la línea del teléfono) |
| **Aprobación en la app** del banco (fuera de banda, *out-of-band*) | una notificación muestra monto y comercio y se aprueba | cansancio: aprobar sin leer |
| **Biometría** del teléfono | huella o rostro que desbloquea la aprobación | el banco no recibe tu cara; confía en el equipo |
| **Llave de acceso** (*passkey*) y confirmación segura de pago (*Secure Payment Confirmation*, desde 2.3.1) | el navegador confirma con una clave ligada al sitio | requiere equipo y emisor que la admitan |

Cómo se compara cada prueba, con sus engaños, está en [Banca digital, cap. 4](https://aaramirez.github.io/banca-digital/04-autenticacion-fuerte.html). El desafío debe mostrar **cuánto** y **a quién** se paga, para que la titular sepa qué aprueba.

Si la titular cierra la ventana, el estado no llega a `Y`: la compra se pierde. Cada desafío cuesta algunas ventas, y ahí está el equilibrio que se juega abajo.

## Exenciones y autenticación reforzada (SCA) de PSD2 como referencia pública

El país del caso no está en la Unión Europea, pero su norma es la referencia más citada. La **PSD2** (*Second Payment Services Directive*, segunda directiva de servicios de pago, Directiva (UE) 2015/2366) exige la **autenticación reforzada del cliente** (*Strong Customer Authentication*, **SCA**), es decir, dos factores de familias distintas, en los pagos electrónicos que inicia el pagador. El detalle está en el **Reglamento Delegado (UE) 2018/389**, aplicable desde el 14 de septiembre de 2019. Sus exenciones más usadas en línea:

| Exención (artículo) | Condición, resumida |
|---|---|
| Beneficiario de confianza (13) | la titular añadió al comercio a su lista, con autenticación al hacerlo |
| Pagos recurrentes (14) | serie del mismo monto y mismo beneficiario; se autentica al crearla |
| Monto bajo (16) | hasta 30 euros, mientras la suma desde la última autenticación no pase de 100 euros o no haya más de cinco seguidas |
| Pagos corporativos (17) | procesos dedicados solo a empresas, aceptados por el supervisor |
| Análisis de riesgo (18) | hasta 100, 250 o 500 euros si la tasa de fraude del proveedor no supera 0,13 %, 0,06 % o 0,01 % en tarjetas, y el análisis en tiempo real no ve señales raras |

Además, algunos pagos quedan **fuera del ámbito**: los que inicia el comercio sin la titular presente (**MIT**, *Merchant-Initiated Transaction*, operación iniciada por el comercio; [cap. 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html)) y los de correo o teléfono. Una exención la puede **pedir** el proveedor de pagos del comercio; el emisor puede no concederla y desafiar igual. Las exenciones reducen fricción y también trasladan riesgo, como se ve a continuación.

## El cambio de responsabilidad: quién paga el fraude después de autenticar

**Cambio de responsabilidad** (*liability shift*) significa que, si la compra se autenticó y luego resulta fraudulenta, la pérdida pasa del comercio al emisor. En la PSD2, por ejemplo, si el comercio o su proveedor no aceptan la autenticación reforzada, deben resarcir el daño (artículo 74). En el resto del mundo lo fijan las reglas de cada red.

*Diagrama: **El patrón habitual.** Las dos primeras filas trasladan el fraude al emisor; las tres últimas lo dejan del lado del comercio. Las reglas cambian por red, país y tipo de tarjeta.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-diagrama-5))

Lo que **no** cubre: un reclamo porque el producto no llegó, llegó dañado o el cargo se duplicó. La autenticación prueba quién pagó, no que la tienda cumplió. Las disputas y sus plazos están en [Procesadores de tarjetas, cap. 12](https://aaramirez.github.io/procesadores-de-tarjetas/12-contracargos.html).

*Diagrama: **Qué hace la tienda con cada estado.** `Y` y `A` siguen a la autorización; `C` y `D` esperan la respuesta del desafío; `N` y `R` la detienen; con `U` el comercio decide y asume el riesgo.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-diagrama-4))

Mueve ahora la palanca que más discuten los comercios: cuántas compras desafiar.

> **Laboratorio interactivo: Fricción contra fraude**
>
> Mil compras de 45,00. Elige qué fracción se desafía, cuántos intentos son fraudulentos y cuántos clientes abandonan; apuesta primero cuántos se pierden si desafías todo y compara quién paga cada fraude.
>
> Son 1 000 compras de 45,00. Antes de simular, apuesta: ¿cuántos clientes legítimos se pierden si desafías las 1 000?
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-lab-2

## Ataques de prueba de tarjetas (*card testing*): bots, límites y cuándo exigir 3-D Secure (los motores antifraude están en Motores antifraude)

Un **ataque de prueba de tarjetas** (*card testing*) usa una tienda como banco de pruebas: el atacante tiene miles de tarjetas robadas y quiere saber cuáles viven. Prefiere montos pequeños, que pasan sin llamar la atención. OWASP, una fundación de seguridad de aplicaciones, lo cataloga como la amenaza automatizada **OAT-001** (*carding*).

La noche del 12 de diciembre en Barro y Telar:

*Diagrama: **El ataque en el reloj.** Entre las 02:14 y las 02:31 el robot hizo 460 intentos y 41 se aprobaron. Desde las 02:31 siguió con otros 540 y no pasó ninguno. Las 41 autorizaciones se anularon el lunes a las 09:00; nunca se capturaron.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-diagrama-6))

Las señales que había: muchos pagos de 1,00 seguidos, una tasa de rechazo muy por encima de lo normal (41 aprobados de 460), compradores sin historia y una hora rara. Las reglas que Pasarela Ejemplo activó a las 02:31 fueron tres:

1. **Cerrar el producto** de 1,00 (desde entonces Barro y Telar no tiene productos de menos de 10,00).
2. **Limitar a 5 intentos por dispositivo por hora.**
3. **Exigir 3-D Secure** en todo pago: el robot no puede aprobar en la app de la titular.

Ninguna sola es perfecta. El límite por dispositivo se esquiva simulando más dispositivos; el producto cerrado, cambiando de producto; y algún emisor puede aprobar sin desafiar. Las defensas se suman, y por eso la documentación pública de pasarelas recomienda combinarlas con pruebas de que hay una persona (**CAPTCHA**, *Completely Automated Public Turing test to tell Computers and Humans Apart*, prueba automática para distinguir personas de programas), límites de velocidad y monitoreo. Los modelos que puntúan cada intento son otro tema: [Motores antifraude](https://aaramirez.github.io/antifraude/temario.html). La defensa de la página contra programas y scripts está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/07-inyeccion-y-web.html).

> **Laboratorio interactivo: Ataque de prueba de tarjetas**
>
> Un robot lanza mil pagos de 1,00. Activa límites, desafíos y bloqueos, mueve el minuto en que reaccionas y el número de dispositivos del robot, predice cuántas tarjetas pasan y lanza el ataque.
>
> El robot lanza 1 000 pagos de 1,00 entre las 02:14 y las 02:51. Activa defensas, predice cuántas tarjetas robadas pasarán y lanza el ataque.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html#08-lab-3

### Práctica (en la terminal): Reconstruye el ataque y prueba defensas

Con la misma carpeta y el entorno activado del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), guarda como `ataque08.py`. Todo es simulado; no envía nada a la red.

```
# Reconstruye el ataque del 12-12-2027 y prueba defensas.
from collections import defaultdict
from datetime import datetime, timedelta

INICIO = datetime(2027, 12, 12, 2, 14)
CORTE = datetime(2027, 12, 12, 2, 31)

def generar_intentos(dispositivos=12):
    intentos = []
    for i in range(1000):
        if i < 460:                      # 460 intentos de 02:14 a 02:31
            cuando = INICIO + timedelta(seconds=i * 1020 / 460)
        else:                            # 540 intentos de 02:31 a 02:51
            cuando = CORTE + timedelta(seconds=(i - 460) * 1200 / 540)
        # una tarjeta robada viva cada ~11 pruebas: 41 en las primeras 460
        viva = (i * 41) // 460 != ((i + 1) * 41) // 460
        intentos.append({"hora": cuando, "equipo": f"disp-{i % dispositivos:02d}",
                         "monto": 1.00, "viva": viva})
    return intentos

def correr(intentos, limite=None, cerrar_producto=False, exigir_3ds=False, desde=INICIO):
    cuenta = defaultdict(int)            # (equipo, hora del reloj) -> intentos
    aprobados = frenados = 0
    for it in intentos:
        activa = it["hora"] >= desde
        if activa and cerrar_producto and it["monto"] < 10:
            frenados += 1
            continue
        if activa and limite:
            clave = (it["equipo"], it["hora"].hour)
            cuenta[clave] += 1
            if cuenta[clave] > limite:
                frenados += 1
                continue
        if activa and exigir_3ds:
            continue                     # el robot no puede resolver el desafío
        aprobados += it["viva"]
    return aprobados, frenados

intentos = generar_intentos()
antes = sum(1 for i in intentos if i["hora"] < CORTE)
print(f"Intentos: {len(intentos)}  antes de 02:31: {antes}  después: {len(intentos) - antes}")
for nombre, kw in [("Sin defensas", {}),
                   ("Lo que pasó (reglas desde 02:31)",
                    {"limite": 5, "cerrar_producto": True, "exigir_3ds": True, "desde": CORTE}),
                   ("Solo límite de 5 por equipo y hora, desde el inicio", {"limite": 5}),
                   ("Solo 3-D Secure desde el inicio", {"exigir_3ds": True})]:
    ok, frenados = correr(intentos, **kw)
    print(f"{nombre:52} aprobados={ok:3}  frenados={frenados}")
```

Antes de correrlo, predice cuántos pagos aprueba el límite de 5 por sí solo. Luego ejecútalo:

```
python ataque08.py
```

1. Compara con tu predicción.
2. Cambia `generar_intentos()` por `generar_intentos(dispositivos=200)` y compara.

**Qué observar:** sin defensas pasan 89 tarjetas; con las reglas desde las 02:31, las 41 de la historia; con solo el límite desde el inicio, 5 (12 dispositivos por 5 intentos son 60 pruebas). Con 200 dispositivos ese límite deja de servir. El 3-D Secure de la simulación es perfecto a propósito: en la realidad algún emisor podría aprobar sin desafiar.

### Práctica (en el navegador): Decide exenciones leyendo la norma

Abre el [Reglamento Delegado (UE) 2018/389](https://eur-lex.europa.eu/eli/reg_del/2018/389/oj) en EUR-Lex (público y sin registro) y busca los artículos 16 y 18 y el anexo.

Para cada caso, escribe si la exención podría aplicar y por qué:

1. Una compra de 25 euros, la cuarta desde la última autenticación, que suma 80 euros.
2. Una compra de 25 euros que suma 120 euros desde la última autenticación y es la séptima.
3. Una compra de 200 euros de un proveedor con tasa de fraude de 0,05 % en tarjetas.

**Qué observar:** el caso 1 cumple el monto y la suma; el 2 falla la condición acumulada y la de cantidad; el 3 queda por debajo del umbral de 250 euros, que exige no superar 0,06 %, así que podría aplicar si además el análisis en tiempo real no ve señales raras. En todos, el emisor puede pedir el desafío igualmente.

> **En la práctica.** Un comercio pregunta «¿por qué rechazan mis ventas?». Antes de culpar al banco, mira el `transStatus`, el ECI y el código de respuesta: un `N` o `R` de autenticación no es lo mismo que un `05` de autorización. Para pruebas usa las tarjetas del [cap. 4](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html): `4444 3333 2222 1111` se aprueba y `4444 3333 2222 3224` pide desafío.

> **Un caso real.** Una pasarela del mercado, como ejemplo, documenta en público cómo reconocer un ataque de prueba: un pico de pagos fallidos o bloqueados, muchas peticiones con errores y cobros de montos bajos con datos sin sentido. Su consejo es combinar defensas, porque una sola regla por dirección de red no alcanza. La lección para un comercio pequeño: un producto muy barato con pago abierto es una puerta que conviene vigilar.

**Lo que te llevas:** 3-D Secure le pregunta al emisor si conoce al cliente: autenticar traslada el fraude al emisor, desafiar de más espanta la venta.

### Pruébate

- **¿Qué tres dominios dan nombre a 3-D Secure?**
  Respuesta: El del comercio y adquirente, el de la red (interoperabilidad) y el del emisor.
- **¿Qué mensaje lleva la pregunta del comercio al emisor y cuál trae la respuesta?**
  Respuesta: AReq lleva el contexto de la compra y ARes trae el estado, con el valor de autenticación y el ECI si hubo éxito.
- **¿Qué significa `transStatus` `A`?**
  Respuesta: Que se intentó autenticar pero el emisor no participó; queda prueba del intento y la compra puede autorizarse.
- **¿Quién recibe lo que escribe la titular en el desafío?**
  Respuesta: El ACS del emisor, directamente; la tienda no lo ve.
- **¿Por qué el comercio no debe confiar solo en lo que dice el navegador tras el desafío?**
  Respuesta: El resultado oficial es la RReq que el ACS envía por el directorio.
- **¿Protege 3-D Secure contra «no recibí el producto»?**
  Respuesta: No: prueba quién pagó, no que el comercio entregó.
- **¿Por qué un atacante elige pagos de 1,00?**
  Respuesta: Para saber si la tarjeta vive sin levantar sospechas ni gastar el límite.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué algunos CAPTCHA son invisibles para las personas?
   Pista: busca «risk-based invisible captcha».
2. ¿Cómo se identifica un **dispositivo** (su huella digital) y qué límites tiene por privacidad?
   Pista: busca «browser fingerprinting privacy».
3. ¿Qué es un **cambio de SIM** (*SIM swap*) y por qué debilita las claves por mensaje de texto?
   Pista: busca «SIM swap fraud».
4. ¿Cuánto tarda el emisor en contestar la AReq y qué pasa si se cumple el plazo?
   Pista: busca los tiempos límite en la especificación EMV 3DS.
5. ¿Qué productos de 3DS aprueba EMVCo y cómo se certifica un ACS?
   Pista: mira la sección de productos aprobados de EMVCo.

### Para saber más

- [EMVCo: 3-D Secure (inglés)](https://www.emvco.com/emv-technologies/3-d-secure/) · norma
- [EMVCo: anuncio de la versión 2.3.1 (inglés, PDF)](https://emvco.com/wp-content/uploads/2022/11/EMV-3DS-2.3.1-press-release.pdf) · lectura
- [Adyen: estados y datos de 3-D Secure (inglés)](https://docs.adyen.com/online-payments/3d-secure/api-reference/) · documentación de ejemplo
- [Stripe: cómo protegerse de las pruebas de tarjetas (inglés)](https://docs.stripe.com/disputes/prevention/card-testing) · guía de ejemplo
- [OWASP: OAT-001 Carding (inglés)](https://owasp.org/www-project-automated-threats-to-web-applications/assets/oats/EN/OAT-001_Carding.html) · referencia
- [Directiva (UE) 2015/2366, PSD2](https://eur-lex.europa.eu/eli/dir/2015/2366/oj) · norma
- [Reglamento Delegado (UE) 2018/389, autenticación reforzada](https://eur-lex.europa.eu/eli/reg_del/2018/389/oj) · norma

---

# Conciliación: lo que vendí, lo que me autorizaron y lo que me llegó

*Lunes 3 de enero de 2028. Jacinta vendió 18 540,00 en diciembre y a la cuenta del negocio llegaron, por las ventas de ese mes, 16 268,89. Con Rebeca Salom, su contadora, va a seguir cada peso hasta que no quede ninguno sin explicar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html.

Lunes 3 de enero de 2028. **Jacinta Albornoz** abre su laptop con **Rebeca Salom**, la contadora independiente que lleva los libros de **Barro y Telar**. Diciembre fue el mejor mes: **412 pedidos por 18 540,00**. Pero por las ventas de diciembre, Pasarela Ejemplo depositó **16 268,89** en la cuenta `11-0061229-7` de Banco Ejemplo. «Me faltan más de dos mil», dice Jacinta. Rebeca no se asusta: «No te faltan. Todavía no sabemos dónde están, y eso es distinto».

Conciliar es responder esa pregunta. No es desconfiar de la pasarela ni del banco: es comprobar que las tres historias que se cuentan sobre la misma venta coinciden y, donde no, saber por qué.

## La analogía de la libreta del almacén que se compara con el extracto del banco

> **Imagínalo así.** Un almacenero anota en una libreta todo lo que vende. A fin de mes compara esa libreta con el extracto del banco. Los números nunca salen iguales a la primera: el banco cobra comisiones, un cliente devolvió un paquete, un cheque se depositó el último día y todavía no entró. El almacenero no rompe la libreta: va línea por línea y anota al lado por qué cada diferencia es como es. Cuando ya no queda nada sin explicar, el mes está cuadrado.

En el comercio en línea la libreta es el sistema de pedidos, hay un intermediario en medio (la pasarela) y son miles de líneas. La palabra es **conciliación** (*reconciliation*), y lo que queda sin explicar se llama **partida** (*item*) pendiente. El [capítulo 10 de Switch transaccional](https://aaramirez.github.io/switch-transaccional/10-conciliacion-y-excepciones.html) cuenta cómo cuadra un banco su *switch*; aquí se cuadra una tienda.

## Las tres fuentes: el sistema de pedidos, el reporte de la pasarela y el estado de cuenta

Cada venta deja huella en tres lugares, y ninguno ve lo que ve el otro.

| Fuente | Quién la lleva | Qué sabe | Qué no sabe |
|---|---|---|---|
| **Sistema de pedidos** (*order system*) | La tienda | Qué se compró, cuánto y si se despachó | Qué comisión se cobró y cuándo llega el dinero |
| **Reporte de la pasarela** | Pasarela Ejemplo | Cada cobro, su estado, la comisión y el neto | Si el paquete se envió |
| **Estado de cuenta** (*bank statement*) | Banco Ejemplo | Lo que de verdad entró, con fecha | A qué venta corresponde cada peso |

*Diagrama: **Tres fuentes que deben coincidir.** De izquierda a derecha, lo que la tienda vendió, lo que la pasarela autorizó y capturó, y lo que el banco recibió. Las líneas punteadas marcan las dos referencias que unen las columnas: el número de pedido y el código de la liquidación.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html#09-diagrama-1))

Una diferencia entre las dos primeras columnas suele ser un error o un aviso perdido. Una diferencia entre la segunda y la tercera suele ser de **fechas** o de **descuentos**. Separar los dos cruces ahorra mucho tiempo.

## El archivo de liquidación de la pasarela: ventas, comisiones, impuestos, devoluciones y retenciones

La **liquidación** (*settlement*) es el momento en que el dinero se entrega; la pasarela acompaña cada depósito con un **archivo de liquidación** (*settlement file*) que dice de qué está hecho. Es la pieza central del cuadre: una línea por movimiento, con su **bruto** (*gross*, lo que pagó el cliente), su **comisión** (*fee*) y su **neto** (*net*, lo que llega a la tienda).

Los tipos de línea que puede traer:

- **Venta** (*sale* o *charge*): suma el monto y resta la comisión.
- **Devolución** (*refund*): resta. En Pasarela Ejemplo la comisión de la venta original no se devuelve.
- **Contracargo** (*chargeback*): resta, con un cargo aparte.
- **Impuestos y retenciones** (*taxes* y *withholding*): en muchos países la pasarela descuenta un anticipo de impuestos y entrega un certificado. En el ejemplo de este curso no hay ninguno.
- **Reserva** (*reserve*): una parte retenida por riesgo. Barro y Telar no tiene reserva al inicio; en el [capítulo 10](https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html) aparece.
- **Ajustes**: correcciones de la pasarela, que siempre merecen una explicación.

Un aviso sobre el alcance: los cobros de la «Caja del mes», las suscripciones del [capítulo 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html), salen en un reporte aparte del módulo de suscripciones, con sus propias liquidaciones, y se cuadran por separado. No están en los archivos ni en las cifras de este capítulo.

*Diagrama: **Un archivo de liquidación de muestra, con números inventados.** Cada línea resta o suma; la suma de la columna «neto» es exactamente un depósito. Si el banco muestra otra cifra, hay un problema antes de mirar ningún pedido.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html#09-diagrama-3))

Los comercios que reciben archivos grandes los piden en CSV (*comma-separated values*, valores separados por comas) o en formatos bancarios como **camt.053**, el extracto del estándar ISO 20022 (ISO, *International Organization for Standardization*, es la Organización Internacional de Normalización). Como ejemplo público, las pasarelas del mercado publican un reporte de conciliación de pagos que agrupa las líneas por depósito.

### El calendario también descuadra

El depósito llega el **D+2 hábil** (el segundo día hábil después de la captura) a las 11:00. Los días de fin de semana no cuentan. Vale igual para PagoAhora y el efectivo: Pasarela Ejemplo recibe ese dinero al momento, pero lo abona a la tienda con el mismo plazo. Lo capturado a fin de mes se paga en el mes siguiente: es **dinero en tránsito** (*in transit*), ni perdido ni recibido.

*Diagrama: **El cambio de año.** Lo capturado el miércoles 29 cae el viernes 31 y aparece en el extracto de diciembre; lo del jueves 30 y el viernes 31 cae en enero. Para cuadrar diciembre hay que mirar la fecha de captura, no la del depósito.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html#09-diagrama-4))

El extracto de diciembre también trae, en sus primeros días, depósitos de ventas de fines de noviembre. Esos se apartan: pertenecen al cuadre anterior. El código de liquidación permite reconocerlos.

## Los contracargos que llegan descontados

Cuando un cliente desconoce una compra o reclama que no le llegó, su banco inicia un **contracargo** y la red se lo cobra al adquirente. La pasarela no manda una factura: **descuenta** el monto, más su cargo, del siguiente depósito. Quien no lee las líneas negativas del archivo se entera por la diferencia.

Lo habitual es que el contracargo corresponda a una venta de semanas antes, así que su pedido no está en el mes que se está cuadrando. Hay que buscarlo por su número en el mes anterior. El proceso de la disputa, los códigos de motivo, los plazos y la respuesta del comercio están en [Procesadores de tarjetas, cap. 12](https://aaramirez.github.io/procesadores-de-tarjetas/12-contracargos.html). Para el cuadre basta con esto: una disputa que se gana devuelve el dinero en una liquidación posterior, así que también hay que seguirla. En Pasarela Ejemplo el cargo por contracargo es de **15,00**, se gane o se pierda.

## Ventas en otra moneda y diferencias de cambio

Barro y Telar cobra en dólares. Si alguien paga desde fuera, es **su banco** quien convierte a su moneda; la tienda recibe dólares y solo paga el recargo de tarjeta extranjera (1,50 % sobre la tarifa nacional).

Cuando la tienda muestra precios en otra moneda, el problema cambia de dueño. Imagina (un ejemplo, no una venta de Barro y Telar) que la tienda cobra 50,00 euros a 1,1000 dólares por euro: anota 55,00 dólares. Si la pasarela convierte dos días después a 1,0920, llegan 54,60. Los 0,40 son una **diferencia de cambio** (*foreign exchange difference*): no es un error, pero hay que registrarla con su fecha y su tasa. Por eso el archivo trae la tasa usada.

Otra variante es la **conversión dinámica de moneda** (*Dynamic Currency Conversion*, DCC), en la que el vendedor ofrece cobrar en la moneda del cliente con su propio tipo de cambio. Suele ser más caro para el comprador.

## Automatizar el cuadre: la referencia que viaja de punta a punta

Ahora sí, a cruzar. Antes de ver el método, haz el cuadre de diciembre tú.

> **Laboratorio interactivo: Cuadra el mes**
>
> Cruza los tres archivos de diciembre por referencia, revisa cada caso que no encaje y explícalo con la evidencia que se muestra. Cuando tus explicaciones son correctas, el puente entre lo vendido y lo depositado se cierra hasta cero.
>
> Diciembre de 2027 de Barro y Telar, con los tres archivos del curso. Primero cruza por referencia; después explica cada caso que aparezca.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html#09-lab-1

A mano, 412 pedidos son una tarde perdida. Automatizado es un minuto, **si cada eslabón lleva la referencia del anterior**. El método se llama **emparejamiento** (*matching*) y siempre es el mismo:

1. Cruzar pedidos con cobros por el número de pedido que la tienda envió al crear el cobro (en la **API**, *Application Programming Interface* o interfaz de programación, un campo de datos propios, *metadata*). Como respaldo, la tienda guarda el identificador `PE-…` que le devolvió la pasarela.
2. Cruzar cada línea del archivo con su depósito por el código `LIQ-…`.
3. Lo que no empareja por referencia se intenta por monto y fecha, que es débil: dos pedidos de 45,00 del mismo día son indistinguibles.
4. Lo que queda, lo revisa una persona.

*Diagrama: **El recorrido de la referencia.** ① La tienda manda el número de pedido; ② la pasarela devuelve el `PE-…` y la tienda lo guarda; ③ y ④ la referencia vuelve en los avisos y en el archivo; ⑤ el depósito del banco trae el `LIQ-…`; ⑥ y ⑦ Rebeca cruza extracto, archivo y pedidos. Cada flecha es un lugar donde puede perderse.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html#09-diagrama-2))

> **Laboratorio interactivo: La referencia perdida**
>
> Quita la referencia en distintos puntos de la cadena y mira cuántas partidas dejan de cuadrar solas.
>
> El cuadre de diciembre sigue una cadena de referencias. Marca dónde se pierde y mira cuántas partidas quedan para hacer a mano.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html#09-lab-2

Los dos laboratorios usan los mismos datos que puedes generar en tu computadora.

### Práctica (en la terminal): Genera los tres archivos de diciembre y crúzalos en una hoja de cálculo

Vas a crear los tres CSV del cuadre y abrirlos en una hoja de cálculo, sin registro en ningún servicio. En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda este programa como `pp09_datos.py`:

```
# Los tres archivos de diciembre de 2027 de Barro y Telar (datos simulados del curso).
import csv
from datetime import date, timedelta

# Días hábiles de diciembre de 2027 (no hay feriados en el ejemplo)
HABILES = [date(2027, 12, d) for d in range(1, 32) if date(2027, 12, d).weekday() < 5]

def abono(dia):
    """Segundo día hábil después de la captura (D+2)."""
    n = 0
    while n < 2:
        dia += timedelta(days=1)
        if dia.weekday() < 5:
            n += 1
    return dia

# medio: (pedidos, total en dólares enteros, precios que se repiten)
GRUPOS = {
    "tarjeta":    (250, 11250, [42, 38, 56, 30, 49, 64, 27, 45, 52, 34, 61]),
    "extranjera": (12, 690, [58, 46, 72, 54]),
    "billetera":  (58, 2610, [44, 39, 52, 33, 61, 41]),
    "pagoahora":  (52, 2236, [40, 36, 55, 29, 47]),
    "efectivo":   (22, 858, [36, 31, 49, 34, 45]),
    "pagaluego":  (18, 896, [52, 44, 60, 38]),
}

def montos(n, total, precios):
    m = [precios[i % len(precios)] for i in range(n)]
    i = 0
    while sum(m) != total:
        m[i % n] += 1 if sum(m) < total else -1
        i += 1
    return m

def comision(medio, centavos):
    """Comisión de Pasarela Ejemplo en centavos (redondeo al centavo, hacia arriba en la mitad)."""
    if medio in ("tarjeta", "billetera"):
        return (centavos * 340 + 5000) // 10000 + 30
    if medio == "extranjera":
        return (centavos * 490 + 5000) // 10000 + 30
    if medio == "pagoahora":
        return (centavos * 90 + 5000) // 10000
    if medio == "efectivo":
        return 120
    return (centavos * 500 + 5000) // 10000          # Paga Luego

def generar():
    # 1) los 412 pedidos, repartidos en el mes
    filas = []
    for medio, (n, total, precios) in GRUPOS.items():
        for j, m in enumerate(montos(n, total, precios)):
            filas.append(((j + 0.5) / n, medio, m * 100))
    filas.sort()
    pedidos = []
    numero, pendiente = 1230, None
    for i, (_, medio, c) in enumerate(filas):
        if pendiente is None and HABILES[i * len(HABILES) // len(filas)].day >= 14:
            pendiente, numero = f"BT-{numero}", numero + 1    # un número que quedó «pendiente»
        numero += 1
        pedidos.append({"pedido": f"BT-{numero - 1}", "fecha": HABILES[i * len(HABILES) // len(filas)],
                        "medio": medio, "total": c, "estado": "pagado"})

    def elegir(medio, total, dia):
        """El primer pedido de ese medio desde ese día toma ese monto, sin cambiar la suma."""
        p = next(p for p in pedidos if p["medio"] == medio and p["fecha"].day >= dia and "fijo" not in p)
        sobra = p["total"] - total
        for q in pedidos:
            if sobra == 0:
                break
            if q is not p and q["medio"] == medio and "fijo" not in q:
                paso = 100 if sobra > 0 else -100
                q["total"] += paso
                sobra -= paso
        p["total"], p["fijo"] = total, True
        return p

    sin_cobro = elegir("efectivo", 4900, 9)     # marcado «pagado» sin cobro
    devuelto = elegir("tarjeta", 8200, 16)      # se devolverán 36,00

    # 2) lo que la pasarela cobró: un cobro por pedido pagado, menos el que no se cobró,
    #    más un cobro que la tienda nunca anotó
    cobros = []
    for i, p in enumerate(pedidos):
        if p is sin_cobro:
            continue
        cobros.append({"cobro": f"PE-{0xD10000 + i * 37:06X}", "pedido": p["pedido"], "fecha": p["fecha"],
                       "medio": p["medio"], "tipo": "venta", "bruto": p["total"],
                       "comision": comision(p["medio"], p["total"])})
    cobros.append({"cobro": "PE-D14F9A", "pedido": pendiente, "fecha": date(2027, 12, 14), "medio": "tarjeta",
                   "tipo": "venta", "bruto": 6400, "comision": comision("tarjeta", 6400)})
    cobro_dev = next(c for c in cobros if c["pedido"] == devuelto["pedido"])
    cobros.append({"cobro": cobro_dev["cobro"], "pedido": devuelto["pedido"], "fecha": date(2027, 12, 17),
                   "medio": "tarjeta", "tipo": "devolucion", "bruto": -3600, "comision": 0})
    cobros.append({"cobro": "PE-C41B07", "pedido": "BT-1188", "fecha": date(2027, 12, 21), "medio": "tarjeta",
                   "tipo": "contracargo", "bruto": -7200, "comision": 1500})
    cobros.sort(key=lambda c: c["fecha"])
    for c in cobros:
        c["neto"] = c["bruto"] - c["comision"]
        c["abono"] = abono(c["fecha"])
        c["liquidacion"] = f"LIQ-{c['abono']:%Y%m%d}"
    # 3) las 41 autorizaciones del ataque del 12-12, anuladas el 13 sin captura
    anuladas = [{"cobro": f"PE-AT{n:04d}", "pedido": "", "fecha": date(2027, 12, 13), "medio": "tarjeta",
                 "tipo": "anulada", "bruto": 100, "comision": 0, "neto": 0, "abono": None,
                 "liquidacion": ""} for n in range(1, 42)]

    # 4) el extracto del banco: un depósito por liquidación, hasta el 31-12
    banco = {}
    for c in cobros:
        if c["abono"] <= date(2027, 12, 31):
            banco[c["liquidacion"]] = banco.get(c["liquidacion"], 0) + c["neto"]
    depositos = [{"fecha": date(int(k[4:8]), int(k[8:10]), int(k[10:12])), "glosa": f"PASARELA EJEMPLO {k}",
                  "monto": v} for k, v in sorted(banco.items())]
    pedidos.append({"pedido": pendiente, "fecha": date(2027, 12, 14), "medio": "tarjeta", "total": 6400,
                    "estado": "pendiente"})
    pedidos.sort(key=lambda p: p["pedido"])
    return pedidos, cobros + anuladas, depositos

def dinero(centavos):
    return f"{centavos / 100:.2f}"

def escribir(nombre, columnas, filas):
    with open(nombre, "w", newline="", encoding="utf-8") as f:
        w = csv.writer(f)
        w.writerow(columnas)
        w.writerows(filas)

if __name__ == "__main__":
    pedidos, pasarela, banco = generar()
    escribir("pedidos.csv", ["pedido", "fecha", "medio", "total", "estado"],
             [[p["pedido"], p["fecha"], p["medio"], dinero(p["total"]), p["estado"]] for p in pedidos])
    escribir("pasarela.csv", ["fecha", "cobro", "pedido", "tipo", "medio", "bruto", "comision", "neto", "liquidacion"],
             [[c["fecha"], c["cobro"], c["pedido"], c["tipo"], c["medio"], dinero(c["bruto"]),
               dinero(c["comision"]), dinero(c["neto"]), c["liquidacion"]] for c in pasarela])
    escribir("banco.csv", ["fecha", "glosa", "monto"],
             [[d["fecha"], d["glosa"], dinero(d["monto"])] for d in banco])
    pagados = [p for p in pedidos if p["estado"] == "pagado"]
    print(f"pedidos.csv: {len(pedidos)} filas; {len(pagados)} pagados por {sum(p['total'] for p in pagados) / 100:.2f}")
    print(f"pasarela.csv: {len(pasarela)} filas")
    print(f"banco.csv: {len(banco)} depositos por {sum(d['monto'] for d in banco) / 100:.2f}")
```

Ejecútalo:

```
python pp09_datos.py
```

1. Abre `pedidos.csv`, `pasarela.csv` y `banco.csv` en tu hoja de cálculo. Si tu computadora usa la coma como separador decimal, al importar indica que el decimal es el punto.
2. En una columna nueva de `pasarela`, busca cada `pedido` en `pedidos` (función de búsqueda, como `BUSCARV` o `XLOOKUP`).
3. Agrupa el neto de la pasarela por `liquidacion` y compáralo con los depósitos del banco.
4. **Opcional, pide cuenta gratuita:** si quieres ver un archivo real de una pasarela del mercado, usa el modo de prueba de una (por ejemplo, [Stripe](https://docs.stripe.com/reports)): crea una cuenta, haz tres o cuatro pagos con sus tarjetas de prueba y descarga la lista de pagos en CSV desde el panel. Nunca uses tarjetas reales. Crúzalo con una lista de pedidos inventada.

**Qué observar:** la columna que permite emparejar cada pago con su pedido es la referencia que tú enviaste; sin ella solo quedan monto y fecha. Además, cada línea trae la comisión descontada, y las líneas negativas no son errores: son devoluciones y contracargos.

## Las partidas que no cuadran y cómo se investigan

Una partida pendiente no se borra ni se «ajusta» con un número: se investiga con un orden fijo y se le deja fecha de seguimiento.

*Diagrama: **Cómo se investiga una partida.** Cada paso descarta una causa; la mayoría se resuelve en los tres primeros. Solo lo que sobrevive a los cuatro primeros va a reclamo.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/09-conciliacion.html#09-diagrama-5))

Así quedó diciembre cuando Rebeca y Jacinta terminaron. Si hiciste el primer laboratorio, compara:

| Concepto | Monto |
|---|---|
| Pedidos pagados según la tienda (412) | 18 540,00 |
| Pedido `BT-1351` marcado pagado sin cobro (efectivo) | −49,00 |
| Cobro `PE-D14F9A` sin pedido marcado (`BT-1392`) | +64,00 |
| Comisiones de 412 ventas | −693,78 |
| Devolución parcial de `BT-1429` | −36,00 |
| Contracargo de `BT-1188` (72,00) y su cargo (15,00) | −87,00 |
| En tránsito al 31-12 (35 ventas, neto) | −1 469,33 |
| **Depositado en diciembre** | **16 268,89** |

Y esto es lo que descubrieron en cada caso:

- **`BT-1351`** era un pago en efectivo en Farmacias Ejemplo. La referencia se creó el 9 y venció a las 48 horas sin que nadie pagara. Alguien lo marcó como pagado a mano tras recibir la foto de un comprobante, y salió el paquete. Jacinta escribe a la clienta y quita el botón de «marcar pagado» a mano.
- **`BT-1392`**: el cliente pagó, pero el complemento de la tienda contestó `200` al aviso **antes** de guardarlo, falló al escribir y la pasarela no reintentó. Se corrige guardando primero y respondiendo después, como explica [Backend y APIs, cap. 17](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html), y revisando cada día los cobros sin pedido.
- **`BT-1429`**: un jarrón llegó roto y Jacinta devolvió 36,00 desde el panel de la pasarela. La tienda nunca lo supo.
- **`BT-1188`**: venta de noviembre. El cliente dice que no recibió el paquete (motivo de disputa de «no recibido», código Visa 13.1). 3-D Secure **no** protege de esto: se defiende con la guía de envío y la firma de entrega.
- **En tránsito:** las ventas del 30 y 31 caen el 3 y el 4 de enero. No hay nada que arreglar, solo anotarlo.

Los **41** cobros de 1,00 del ataque del 12 de diciembre ([cap. 8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html)) aparecen en el reporte de transacciones como `anulada`: nunca se capturaron, así que no hay comisión ni depósito. Sirven de recordatorio: el reporte de transacciones y el archivo de liquidación no son lo mismo.

Las comisiones merecen su propio control, porque son la partida más grande. Sobre 18 555,00 cobrados en diciembre fueron **693,78**, es decir 3,74 %:

| Medio | Ventas | Cobrado | Comisión |
|---|---|---|---|
| Tarjeta nacional | 251 | 11 314,00 | 460,13 |
| Tarjeta extranjera | 12 | 690,00 | 37,41 |
| Billetera | 58 | 2 610,00 | 106,16 |
| PagoAhora | 52 | 2 236,00 | 20,08 |
| Efectivo con referencia | 21 | 809,00 | 25,20 |
| Paga Luego | 18 | 896,00 | 44,80 |

Con la tarifa de tarjeta nacional para todo, como en la comparación del [capítulo 2](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html), serían 754,63 redondeando venta por venta (el capítulo 2 estimó 753,96 sobre 18 540,00 y sin redondear cada una): PagoAhora y el efectivo bajan el promedio. Rebeca recalcula cada comisión con la tarifa del contrato (3,40 % + 0,30, redondeando **por transacción**) y la compara con la del archivo. Un cobro de 45,00 en tarjeta nacional deja 1,83.

### Práctica (en la terminal): Un conciliador de tres archivos en Python

Con los CSV de la práctica anterior en la misma carpeta, guarda esto como `pp09_conciliar.py`:

```
# Cruza pedidos.csv, pasarela.csv y banco.csv de diciembre y arma el puente.
import csv
from decimal import Decimal

def leer(nombre):
    with open(nombre, encoding="utf-8") as f:
        return list(csv.DictReader(f))

pedidos = leer("pedidos.csv")
pasarela = [f for f in leer("pasarela.csv") if f["tipo"] != "anulada"]   # sin captura no hay dinero
banco = leer("banco.csv")

ventas = {f["pedido"]: f for f in pasarela if f["tipo"] == "venta"}
pagados = {p["pedido"]: p for p in pedidos if p["estado"] == "pagado"}
depositos = {d["glosa"].split()[-1]: Decimal(d["monto"]) for d in banco}

def suma(filas, campo):
    return sum((Decimal(f[campo]) for f in filas), Decimal("0"))

print("1) Pedidos marcados pagados sin ningún cobro")
sin_cobro = [p for n, p in pagados.items() if n not in ventas]
for p in sin_cobro:
    print("  ", p["pedido"], p["medio"], p["total"])

print("2) Cobros sin pedido pagado en la tienda")
sin_pedido = [v for n, v in ventas.items() if n not in pagados]
for v in sin_pedido:
    print("  ", v["pedido"], v["cobro"], v["bruto"])

print("3) Devoluciones y contracargos que descuenta la pasarela")
ajustes = [f for f in pasarela if f["tipo"] in ("devolucion", "contracargo")]
for a in ajustes:
    print("  ", a["tipo"], a["pedido"], "neto", a["neto"])

print("4) Líneas que todavía no llegan al banco")
transito = [f for f in pasarela if f["liquidacion"] not in depositos]
print("  ", len(transito), "líneas por", suma(transito, "neto"))

print("5) Depósitos que no coinciden con su liquidación")
malos = 0
for liq, monto in depositos.items():
    lineas = suma([f for f in pasarela if f["liquidacion"] == liq], "neto")
    if lineas != monto:
        malos += 1
        print("  ", liq, "archivo", lineas, "banco", monto)
print("  ", "ninguno" if not malos else f"{malos} con diferencia")

comisiones = suma([f for f in pasarela if f["tipo"] == "venta"], "comision")
puente = [
    ("Pedidos pagados según la tienda", suma(pagados.values(), "total")),
    ("- pedidos pagados sin cobro", -suma(sin_cobro, "total")),
    ("+ cobros sin pedido pagado", suma(sin_pedido, "bruto")),
    ("- comisiones de las ventas", -comisiones),
    ("+ devoluciones y contracargos (neto)", suma(ajustes, "neto")),
    ("- en tránsito al 31 de diciembre", -suma(transito, "neto")),
]
print()
total = Decimal("0")
for nombre, valor in puente:
    total += valor
    print(f"{nombre:40s}{valor:12.2f}")
real = sum(depositos.values())
print(f"{'= depósito esperado':40s}{total:12.2f}")
print(f"{'depósito real del banco':40s}{real:12.2f}")
print("Diferencia sin explicar:", total - real)
```

```
python pp09_conciliar.py
```

1. Lee las cinco listas en orden y localiza cada caso en los CSV.
2. Cambia en `banco.csv` un depósito en 1,00 y vuelve a ejecutar.
3. Elimina una línea de `pasarela.csv` y mira en qué lista aparece.

**Qué observar:** la última línea dice «Diferencia sin explicar: 0.00». Al tocar un depósito, el paso 5 señala la liquidación exacta: cuadrar primero por liquidación y después por pedido acota el problema.

> **Un caso real.** Un comercio de la región cuadraba sus ventas sumando los depósitos del mes y comparándolos con la suma de pedidos, con una «tolerancia» de unos pocos puntos que atribuía a comisiones. Al cruzar por referencia encontró pedidos despachados sin cobro que la tolerancia escondía desde hacía meses. Una diferencia que entra en el margen no está explicada.

> **En la práctica.** Si trabajas en finanzas, pide el archivo por liquidación y no solo el extracto. Si atiendes comercios, pregunta qué guardan de cada cobro y quién revisa los cobros sin pedido. Si eres de producto o tecnología, la referencia del pedido debe viajar desde el primer día: añadirla después no sirve para lo que ya se vendió.

**Lo que te llevas:** Conciliar es seguir una referencia desde el pedido hasta el banco: si viaja completa, el cuadre se hace solo; si se pierde, alguien lo hace a mano.

### Pruébate

- **¿Por qué no basta con comparar el total vendido con el total depositado?**
  Respuesta: Porque las comisiones, las devoluciones, los contracargos y las fechas se mezclan, y dos errores pueden compensarse sin que se note.
- **¿Qué es dinero en tránsito?**
  Respuesta: Ventas capturadas en un periodo cuyo depósito cae en el siguiente, por el plazo D+2 hábil y los fines de semana.
- **¿Por qué el contracargo de una venta de noviembre aparece en el cuadre de diciembre?**
  Respuesta: Porque la pasarela lo descuenta de una liquidación cuando ocurre, no cuando se vendió.
- **¿Por qué monto y fecha son una referencia débil?**
  Respuesta: Porque varias ventas del mismo día tienen el mismo monto y no se sabe cuál es cuál.
- **¿Deben aparecer en el archivo de liquidación las autorizaciones anuladas?**
  Respuesta: No: nunca se capturó dinero. Sí pueden aparecer en el reporte de transacciones.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un archivo **camt.053** y en qué se parece a un extracto en PDF?
   Pista: busca «ISO 20022 camt.053 bank to customer statement».
2. ¿Qué significa que un sistema contable lleve cuentas por **devengo** (*accrual*) y no por caja?
   Pista: busca «principio de devengo».
3. ¿Qué es una **retención de impuestos** en la fuente y quién la declara?
   Pista: busca «retención en la fuente ventas con tarjeta» en tu país.
4. ¿Qué es el **redondeo bancario** y en qué se diferencia del redondeo «medio hacia arriba»?
   Pista: busca «redondeo al par más cercano».

### Para saber más

- [Stripe: reportes (en inglés)](https://docs.stripe.com/reports) · referencia
- [Stripe: conciliación de pagos a la cuenta (en inglés)](https://docs.stripe.com/reports/payout-reconciliation) · referencia
- [Adyen: reporte de detalle de liquidación (en inglés)](https://docs.adyen.com/reporting/settlement-reconciliation/transaction-level/settlement-details-report/) · referencia
- [Python: el módulo csv](https://docs.python.org/3/library/csv.html) · documentación

---

# Agregadores y marketplaces: cobrar por muchos vendedores

*Miércoles 1 de marzo de 2028. Barro y Telar abre sus puertas a diez talleres. Desde hoy Jacinta ya no vende solo lo suyo: en su tienda se paga dinero que es de otros, ella decide cómo se reparte y responde por ellos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html.

**Miércoles 1 de marzo de 2028.** En la portada de `barroytelar.example` aparece un nombre nuevo: **Barro y Telar Mercado**. Además de la cerámica de **Jacinta Albornoz**, hay diez talleres con su propia vitrina, entre ellos Tejidos de Valle Hondo. El cliente llena un solo carrito y paga una sola vez. Detrás de ese «una sola vez» hay una pregunta que Jacinta no se había hecho nunca: **¿de quién es el dinero que acaba de entrar?**

Un **marketplace** (mercado en línea) reúne a varios vendedores en un mismo sitio. Para cobrar así hacen falta tres cosas que en una tienda simple no existen: dar de alta a cada vendedor, **dividir** cada pago y responder si uno falla. Rebeca Salom resume la parte contable en una frase: «De cada venta de un taller, lo tuyo es la comisión, no el precio».

## La analogía del mercado de pulgas con una sola caja

> **Imagínalo así.** Un mercado de pulgas instala una caja única a la salida y la encarga a una empresa de confianza. El cliente paga todo junto; la caja custodia el dinero, anota qué puesto vendió qué y entrega a cada uno su parte. El organizador del mercado no toca ese dinero, pero fija las reglas: qué comisión se queda por el lugar y cuánto se guarda «por si alguien vuelve a reclamar». Si un vendedor desaparece y aparece un reclamo, el organizador tiene que responder por su puesto y, si no puede, la caja.

La comodidad del cliente es la responsabilidad del organizador. En internet la caja es la empresa que procesa los pagos, el organizador es la plataforma y el puesto del mercado es un **subcomercio** (*sub-merchant*): un vendedor que cobra con tarjeta bajo el contrato de otro.

*Diagrama: **Una sola caja.** El cliente paga una vez en la tienda de la plataforma, y el dinero lo recibe, lo guarda y lo reparte Pasarela Ejemplo. El contrato de adquirencia no lo firma cada taller: Pasarela Ejemplo es el facilitador y Adquirencia Ejemplo responde por todos ante la red. La línea punteada muestra quién trabaja bajo quién.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html#10-diagrama-1))

## El facilitador de pagos: el contrato maestro y los subcomercios

El **facilitador de pagos** (*payment facilitator*, también llamado agregador) firma un **contrato maestro** con un adquirente y afilia bajo él a muchos vendedores pequeños. Las redes lo registran y le exigen controles. En este caso, además, el dinero entra a Pasarela Ejemplo, que lo **salvaguarda** (lo guarda separado del suyo) y paga a cada taller. A cambio, el vendedor empieza a cobrar en días, no en semanas. El [capítulo 2](https://aaramirez.github.io/pasarelas-de-pago/02-pasarela-psp-y-agregador.html) lo comparó con la pasarela pura; [Puntos de venta, cap. 2](https://aaramirez.github.io/puntos-de-venta/02-adquirencia.html) explica la adquirencia tradicional.

En Barro y Telar Mercado hay tres niveles:

| Quién | Qué es | Responde por |
|---|---|---|
| **Pasarela Ejemplo** | Facilitador: contrato maestro con Adquirencia Ejemplo; recibe el dinero, lo salvaguarda y paga a cada taller | Todos sus subcomercios |
| **Barro y Telar** | Plataforma: capta a los vendedores y define el reparto y la reserva; no toca el dinero de ellos | Sus talleres |
| **Cada taller** | Subcomercio con su propio identificador | Sus ventas y sus envíos |

Las redes suelen fijar un tope de volumen anual por subcomercio a partir del cual este debe firmar directamente con un adquirente. La cifra cambia por red y por región, así que se consulta en las reglas vigentes.

## Afiliar subcomercios rápido sin dejar entrar a cualquiera: conocer al vendedor y su riesgo

La velocidad es la ventaja y el peligro. La técnica para no abrir la puerta a cualquiera se llama **conocer al cliente** (*Know Your Customer*, KYC) y, cuando el cliente es un negocio, **conocer al negocio** (*Know Your Business*, KYB): comprobar quién es, de dónde viene su dinero y qué vende.

**Casilda Ochoa**, gerenta de riesgo y afiliación de Pasarela Ejemplo, aprobó el *marketplace* y los diez talleres en la segunda quincena de febrero de 2028. Se le pide a cada uno identidad del responsable, cuenta bancaria a su nombre, rubro y fotos de sus productos; después se cruza contra listas de sanciones (por ejemplo la [lista de la OFAC](https://ofac.treasury.gov/sanctions-list-service), *Office of Foreign Assets Control* u Oficina de Control de Activos Extranjeros de Estados Unidos) y contra bases de comercios cerrados por riesgo (Mastercard mantiene una llamada MATCH, *Member Alert to Control High-risk Merchants* o alerta de comercios de alto riesgo). El [curso de Prevención de lavado](https://aaramirez.github.io/prevencion-de-lavado/temario.html) desarrolla el resto.

*Diagrama: **Alta de un taller.** El taller entrega datos y documentos, la plataforma los envía y Pasarela Ejemplo verifica. Hay tres respuestas posibles, no dos: aprobado, aprobado con límites (por ejemplo un tope por venta) o rechazado.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html#10-diagrama-2))

Los diez talleres de Barro y Telar Mercado, cada uno con su identificador:

| Taller | Subcomercio | Vende |
|---|---|---|
| Tejidos de Valle Hondo | `PEJ-SUB-005201` | Mantas y bolsos |
| Cestería La Quebrada | `PEJ-SUB-005202` | Canastos |
| Taller Fibra Cruda | `PEJ-SUB-005203` | Macramé |
| Cerámica El Horno Viejo | `PEJ-SUB-005204` | Vajilla |
| Cuero y Puntada | `PEJ-SUB-005205` | Cinturones y carteras |
| Madera del Cerro | `PEJ-SUB-005206` | Tablas y cucharas |
| Velas La Colmena | `PEJ-SUB-005207` | Velas de cera de abeja |
| Joyería Semilla Roja | `PEJ-SUB-005208` | Collares y aretes |
| Hilos de la Ladera | `PEJ-SUB-005209` | Bordados |
| Vidrio Aguaclara | `PEJ-SUB-005210` | Vasos soplados |

Aprobar no es el final. La plataforma sigue mirando: un taller que de repente vende diez veces más, cambia de cuenta bancaria o acumula reclamos merece una pausa antes del siguiente pago.

## Pago dividido: la comisión del marketplace y la parte de cada vendedor

El **pago dividido** (*split payment*) reparte el cobro en el mismo momento en que se hace: el cliente paga una vez y la pasarela anota cuánto es de cada quién. La comisión de la plataforma es del **15 %** de cada venta. La tarifa de la pasarela (3,40 % + 0,30) sale de la parte de la plataforma: el taller sabe desde el primer día lo que recibe.

*Diagrama: **Una venta de 45,00.** ① El cliente paga; ② la plataforma pide el cobro con el reparto; ③ la pasarela anota 6,75 para la plataforma y 38,25 para el taller; ④ aparta el 10 % del taller como reserva; ⑤ paga al taller el martes; ⑥ la comisión de la plataforma queda, menos la tarifa; ⑦ a los 60 días libera la reserva.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html#10-diagrama-3))

| Concepto | Monto |
|---|---|
| Venta | 45,00 |
| Comisión de la plataforma (15 %) | 6,75 |
| Tarifa de la pasarela (sale de la comisión) | 1,83 |
| Le queda a la plataforma | 4,92 |
| Parte del taller | 38,25 |
| Reserva (10 % de la parte del taller) | 3,83 |
| Pago del martes al taller | 34,42 |

Cuando un carrito mezcla productos de dos talleres, el reparto se hace por línea, y el envío también se asigna: a quien despacha. Lo que conviene escribir en el contrato antes de la primera venta es quién paga la tarifa en una devolución, cuál es el reparto si se devuelve un solo producto y qué pasa con la comisión.

> **Laboratorio interactivo: La tienda se vuelve marketplace**
>
> Mueve el precio y el día de una venta para ver cómo se reparte y cuándo llega cada parte. Después suma los talleres y mira la semana completa.
>
> Primero una venta: mira cómo se reparte y cuándo llega el dinero. Después suma talleres y mira la semana del 6 al 10 de marzo de 2028 (cifras simuladas).
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html#10-lab-1

## Pagos a vendedores: plazos, retenciones y reservas para contracargos

El dinero no sale en cuanto entra. Pasarela Ejemplo paga a cada taller **los martes** lo capturado de lunes a viernes de la semana anterior, según las reglas que fijó Barro y Telar: para entonces los fondos del viernes ya llegaron (D+2, el segundo día hábil). Pagar con menos frecuencia da tiempo para detectar problemas; pagar más seguido gusta a los talleres.

Además, Pasarela Ejemplo **aparta una reserva** (*reserve*), la que definió la plataforma: el 10 % de la parte del taller durante 60 días. Es dinero del taller, guardado para cubrir devoluciones y contracargos que llegan tarde. Se llama **reserva rotativa** (*rolling reserve*) porque cada semana entra una parte nueva y sale la que cumplió su plazo.

*Diagrama: **El recorrido del dinero de una venta.** Captura el miércoles 8 de marzo, fondos el viernes, pago al taller el martes 14 y, 60 días después de la captura, la reserva: el plazo se cumple el domingo 7 de mayo y se paga el martes 9.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html#10-diagrama-4))

¿Y si un taller desaparece? La escena que ningún contrato quiere llegó con **Madera del Cerro** en mayo de 2028: desde el lunes 15 dejó de contestar (el último pago que recibió fue el del martes 9) y empezaron a llegar reclamos de pedidos cobrados y nunca enviados. Barro y Telar pidió frenar el pago del martes 16 y las reservas que faltaban por liberar, y Pasarela Ejemplo los retuvo. Los reclamos de mayo se convirtieron en **11 contracargos** que llegaron en junio y julio. La pregunta es quién pone la diferencia.

> **Laboratorio interactivo: La reserva**
>
> Mueve el porcentaje retenido y los días de retención y mira cuánto cubre el taller y cuánto pone la plataforma, y lo que cuesta esa protección a todos los demás.
>
> Madera del Cerro deja de responder el lunes 15 de mayo de 2028. La plataforma pide frenar el pago del martes 16 y las reservas pendientes, y Pasarela Ejemplo los retiene. En junio y julio llegan 11 contracargos por pedidos que nunca envió: **825,00** (660,00 de ventas y 165,00 de cargos).
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html#10-lab-2

*Diagrama: **La pérdida sube por la cadena.** La red cobra al adquirente; el adquirente, al facilitador; el facilitador, a la plataforma. Cada nivel responde por el de abajo, y por eso cada nivel tiene reservas y controles sobre el siguiente.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/10-agregadores-y-marketplaces.html#10-diagrama-5))

Con la regla de Barro y Telar (10 % y 60 días), el taller tenía 602,65 entre reserva y pago retenido, y los contracargos sumaron 825,00: **la plataforma puso 222,35**. Un porcentaje más alto o un plazo más largo reducen ese hueco, pero cada punto de reserva es dinero que los talleres cumplidores ya ganaron y no pueden usar. No hay un número correcto: depende de cuánto tarda el vendedor en entregar y de cuánto tardan los reclamos.

### Práctica (en la terminal): Reparte una semana de ventas y arma el calendario

En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda este programa como `pp10_reparto.py`:

```
# Pago dividido, reserva y calendario de un marketplace (cifras simuladas).
from datetime import date, timedelta
from decimal import Decimal, ROUND_HALF_UP

COMISION, RESERVA, DIAS = Decimal("0.15"), Decimal("0.10"), 60

def centavos(x):
    return x.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)

def siguiente_martes(dia):
    """Martes de la semana siguiente a la captura."""
    return dia + timedelta(days=7 - dia.weekday() + 1)

ventas = [("Tejidos de Valle Hondo", date(2028, 3, 8), Decimal("45.00")),
          ("Cerámica El Horno Viejo", date(2028, 3, 8), Decimal("96.00")),
          ("Madera del Cerro", date(2028, 3, 9), Decimal("60.00")),
          ("Tejidos de Valle Hondo", date(2028, 3, 10), Decimal("30.00"))]

pagos, reservas, plataforma = {}, [], Decimal("0")
for taller, dia, precio in ventas:
    comision = centavos(precio * COMISION)
    parte = precio - comision
    reserva = centavos(parte * RESERVA)
    tarifa = centavos(precio * Decimal("0.034") + Decimal("0.30"))
    plataforma += comision - tarifa
    martes = siguiente_martes(dia)
    pagos[(martes, taller)] = pagos.get((martes, taller), Decimal("0")) + parte - reserva
    reservas.append((dia + timedelta(days=DIAS), taller, reserva))
    print(f"{taller:26s}{precio:>8}  plataforma {comision:>6}  taller {parte:>6}  reserva {reserva}")

print("\nPagos de los martes")
for (martes, taller), monto in sorted(pagos.items()):
    print(f"  {martes}  {taller:26s}{monto:>8}")
print("Reservas que cumplen el plazo (se pagan el martes siguiente)")
for dia, taller, monto in sorted(reservas):
    print(f"  {dia}  {taller:26s}{monto:>8}")
print("Margen de la plataforma:", plataforma)
```

```
python pp10_reparto.py
```

1. Cambia `COMISION` a `0.10` y mira cuánto queda después de la tarifa.
2. Agrega una venta de 10,00 y compara la comisión con la tarifa de la pasarela.
3. Cambia `DIAS` a `120` y mira cómo se corre el calendario.

**Qué observar:** los cuatro repartos suman exactamente cada venta. Con ventas muy chicas, la parte fija de 0,30 se come buena parte de la comisión, y por eso las plataformas fijan un mínimo por pedido o una comisión fija.

## La regulación: dinero de terceros, dinero electrónico y las licencias en cada país

Cuando una empresa recibe dinero que es de otro y lo entrega después, ya no vende solo: **maneja fondos ajenos**. Los reguladores de muchos países lo tratan como actividad de pagos y piden licencia, capital y que ese dinero se guarde **separado** del propio (*safeguarding*, salvaguarda), para que no se pierda si la empresa quiebra.

Dos referencias públicas de Europa sirven para entender la idea:

- La **PSD2** (*Second Payment Services Directive*, segunda directiva de servicios de pago: Directiva (UE) 2015/2366) regula los servicios de pago. Deja fuera a ciertos agentes comerciales que negocian una compra por cuenta de **una sola** de las partes, así que una plataforma que actúa por comprador y vendedor a la vez no queda cubierta por esa excepción.
- La **EMD2** (*Second Electronic Money Directive*, segunda directiva de dinero electrónico: Directiva 2009/110/CE) define el **dinero electrónico** (*e-money*): un saldo guardado que representa dinero y puede usarse para pagar a otros. Un *marketplace* que deja saldo a sus vendedores para gastarlo dentro puede caer en esta figura, salvo que encaje en la excepción de **red limitada** (*limited network*: un saldo que solo sirve dentro de un círculo acotado de comercios o de productos).

En otros países las reglas y los nombres cambian (en Estados Unidos, por ejemplo, hay licencias de transmisión de dinero por estado). La regla práctica es la misma: **antes de construir un saldo o un reparto propio, pregunta a un abogado del país**. Muchas plataformas evitan la licencia dejando que el facilitador reciba, guarde y pague el dinero. Así está armado el caso del curso: Pasarela Ejemplo recibe el dinero, lo salvaguarda y paga a cada taller; Barro y Telar define el reparto y la reserva y puede pedir que se frene el pago de un taller, pero no toca el dinero de otros. El tratamiento de datos de los vendedores es tema de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).

### Práctica (en el navegador): Cómo lo documenta una pasarela pública

Lee, como ejemplo del mercado, cómo describe [Stripe Connect](https://docs.stripe.com/connect/separate-charges-and-transfers) los cobros separados de las transferencias y cómo presenta [Adyen for Platforms](https://docs.adyen.com/platforms/) su oferta. No hace falta registrarse.

1. Busca qué entidad figura ante el cliente en el estado de cuenta.
2. Busca quién asume los contracargos en cada modo.
3. Anota cómo llaman a la retención de saldo y al calendario de pagos.

**Qué observar:** los nombres cambian, pero siempre están las mismas piezas: un cobro, un reparto, un saldo por vendedor, un calendario de pagos y una regla sobre quién responde.

> **Un caso real.** Una plataforma de la región permitía a cualquier vendedor cobrar el día de la venta. Un grupo abrió varias cuentas, publicó productos que no existían, cobró y retiró el dinero antes de que llegara el primer reclamo. La plataforma tuvo que devolver los cargos de su bolsillo. Cambió tres cosas: verificación antes del primer pago, plazo de espera para vendedores nuevos y alertas cuando el volumen se dispara.

> **En la práctica.** Si atiendes a vendedores, explica la reserva **antes** de la primera venta, con un ejemplo en números: es la fuente de más reclamos de «me falta plata». Si trabajas en finanzas, lleva un saldo por vendedor separado del dinero propio. Si eres de riesgo, mira primero los vendedores que cambiaron de ritmo, no los que venden más.

**Lo que te llevas:** Un agregador vende acceso rápido a los pagos y a cambio responde por cada vendedor: su negocio es tan bueno como su control de riesgo.

### Pruébate

- **¿Cuál es la diferencia entre el facilitador y la plataforma en este caso?**
  Respuesta: Pasarela Ejemplo es el facilitador, con el contrato maestro; Pasarela Ejemplo recibe, guarda y paga el dinero. Barro y Telar es la plataforma que capta a los talleres, define el reparto y la reserva, y responde por ellos.
- **En una venta de 45,00, ¿cuánto recibe el taller el martes?**
  Respuesta: 34,42: la parte del 85 % (38,25) menos 3,83 de reserva.
- **¿Para qué sirve la reserva rotativa?**
  Respuesta: Para cubrir devoluciones y contracargos que llegan después de haber pagado al vendedor.
- **¿Quién paga si el taller desaparece y la reserva no alcanza?**
  Respuesta: Primero la plataforma; si no puede, el facilitador, y por último el adquirente ante la red.
- **¿Por qué no basta con aprobar a un vendedor una vez?**
  Respuesta: Porque el riesgo cambia: un salto de volumen o un cambio de cuenta merece revisión antes de pagar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Quién puede inscribir o sacar a un comercio de **MATCH**?
   Pista: busca «MATCH terminated merchant file».
2. ¿Qué es un **beneficiario final** (*ultimate beneficial owner*) y por qué se pide al afiliar un negocio?
   Pista: busca «FATF beneficial ownership».
3. ¿En qué tipos de cuenta se salvaguarda el dinero?
   Pista: busca «safeguarding de fondos PSD2 artículo 10».
4. ¿Cómo se emiten las facturas e impuestos cuando vende un *marketplace*?
   Pista: busca «marketplace facilitator sales tax».

### Para saber más

- [Stripe Connect (en inglés)](https://docs.stripe.com/connect) · documentación
- [Adyen: marketplaces (en inglés)](https://docs.adyen.com/marketplaces/) · documentación
- [Directiva (UE) 2015/2366 (PSD2)](https://eur-lex.europa.eu/eli/dir/2015/2366/oj) · norma
- [Directiva 2009/110/CE, dinero electrónico](https://eur-lex.europa.eu/eli/dir/2009/110/oj) · norma

---

# Orquestación y tasa de aprobación: no perder ventas por rechazos

*Jueves 15 de junio de 2028. Desde Madrid, Agustín Rojas compra un juego de tazas de 96,00 en Barro y Telar Mercado. Una semana antes su banco había rechazado el mismo pago. Lo único que cambió fue el camino.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/pasarelas-de-pago/11-orquestacion-y-aprobacion.html.

**Jueves 15 de junio de 2028.** **Agustín Rojas**, el hermano de Patricia que vive en Madrid, compra un juego de tazas por **96,00** en `barroytelar.example`. El pago pasa. El **jueves 8**, una semana antes, había intentado lo mismo y su banco español contestó `05`, «no aprobar». No tenía menos saldo ni había escrito mal un número. Era una compra hecha desde España a un comercio de otro país, y al emisor le pareció arriesgada.

**Jacinta** lo había visto venir en las cifras de mayo: las tarjetas extranjeras eran el **9 %** de los intentos y se aprobaban **71 %**, mientras las nacionales se aprobaban **94 %**. «No me interesa bajar la comisión medio punto», le dijo a Leandro. «Me interesa no perder a los que ya querían comprar». De eso trata este capítulo.

## La tasa de aprobación: cuántas compras buenas se pierden y por qué

> **Imagínalo así.** Un portero que rechaza a la mitad de los invitados legítimos es tan malo como uno que deja entrar a todos. Los dos fallan, pero el segundo se nota en las noticias y el primero solo en la caja: nadie reclama una fiesta a la que no entró.

La **tasa de aprobación** (*approval rate* o *authorization rate*) es la proporción de intentos de cobro que el emisor aprueba. No mide el fraude ni la satisfacción: mide cuántas veces la respuesta fue «sí».

*Diagrama: **Mayo de 2028 en Barro y Telar.** 800 intentos con tarjeta, 735 aprobados. El contorno de cada barra es el total de intentos y el relleno, los aprobados. Las extranjeras son pocas, pero pierden mucho más.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/11-orquestacion-y-aprobacion.html#11-diagrama-1))

Un rechazo puede ser **bueno** (la tarjeta era robada) o **malo** (el cliente era legítimo): los rechazos malos se llaman **falsos positivos** (*false declines*) y solo se ven comparando lo que pasó después: ¿el cliente volvió a intentarlo? ¿Pagó con otro medio? Para medir bien hay que contar también cuántas veces se reintentó la misma compra: tres intentos fallidos de una persona no son tres ventas perdidas.

## Los códigos de rechazo agrupados: del emisor, de fraude, técnicos y de datos

Cuando un cobro falla, la respuesta trae un **código** (*response code*). La pasarela lo traduce a un motivo legible. Los códigos que usa este curso son los del [Procesadores de tarjetas](https://aaramirez.github.io/procesadores-de-tarjetas/07-la-autorizacion-paso-a-paso.html), los que viajan en **ISO 8583** (la norma de la *International Organization for Standardization*, Organización Internacional de Normalización, para los mensajes de tarjetas). Conviene agruparlos por quién dijo que no.

*Diagrama: **Cinco familias.** Del emisor (fondos, límites, una decisión sin explicación), de fraude (tarjeta perdida `41` o robada `43`, sospecha `59` o el filtro antifraude de la pasarela), de datos (la tarjeta que se escribió, su **CVC**, *Card Verification Code* o código de verificación, o que ya venció), técnicos (alguien no contestó) y de autenticación (3-D Secure no terminó bien).* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/11-orquestacion-y-aprobacion.html#11-diagrama-2))

Tres advertencias antes de actuar:

- El código `05` («no aprobar») es de los más frecuentes y el que menos dice: el emisor no explica su razón.
- Las redes prohíben o limitan el reintento de ciertos códigos (una tarjeta perdida o robada, por ejemplo) y cobran a quien insiste. Las reglas de reintento se ven en [el capítulo 5](https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html).
- El mismo código puede venir de causas distintas: un `05` en una tarjeta nacional y en una extranjera pueden pedir remedios distintos.

> **Laboratorio interactivo: Lee los rechazos**
>
> Mira los 65 rechazos de mayo agrupados por código. Para cada grupo decide qué harías y comprueba cuántas ventas recuperarías.
>
> Mayo de 2028 en Barro y Telar: **65 rechazos** de 800 intentos con tarjeta (datos simulados). Para cada grupo elige qué harías. Luego comprueba.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/11-orquestacion-y-aprobacion.html#11-lab-2

En general, se recupera cuando se ataca **la causa**: un dato malo se corrige, una tarjeta que cambió se actualiza, una falla se reintenta por otro lado. Se pierde cuando se repite la misma petición esperando otra respuesta.

## Varios adquirentes: enrutamiento por costo, por país y por tasa de aprobación

Hasta aquí había un solo camino: la pasarela mandaba cada cobro a Adquirencia Ejemplo. Un **orquestador** (*payment orchestrator*) o un enrutador dentro de la pasarela elige, para cada cobro, a qué adquirente mandarlo. Barro y Telar no escribe las reglas: Pasarela Ejemplo las aplica por sus comercios (como ejemplo del mercado, hay orquestadores como Spreedly o Primer).

*Diagrama: **El enrutador.** Tres adquirentes: **Adquirencia Ejemplo** (local, el de siempre), **Adquirencia Cordillera** (local, de respaldo) y **Adquirencia Atlántica** (en España, socia de Pasarela Ejemplo). Cada cobro entra con sus datos y sale por un solo camino.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/11-orquestacion-y-aprobacion.html#11-diagrama-3))

Las reglas suelen mirar tres cosas:

- **País de la tarjeta.** El **BIN** (*Bank Identification Number*, los primeros dígitos que identifican al emisor) dice dónde se emitió.
- **Monto.** En compras grandes pesa el porcentaje; en las chicas, el cargo fijo.
- **Aprobación y disponibilidad recientes.** Si un adquirente viene rechazando más de lo normal, se le manda menos tráfico.

> **Laboratorio interactivo: Enrutador**
>
> Reparte mil compras entre tres adquirentes, mira la tasa de aprobación y el costo total; luego apaga uno y observa qué pasa con y sin conmutación por falla.
>
> Mil compras simuladas: 910 con tarjeta nacional (700 de menos de 100 y 210 de 100 o más), 50 emitidas en España y 40 de otros países. Elige a qué adquirente va cada grupo, apaga uno y compara. Las tasas y costos son inventados; el costo es el de la pasarela, no la tarifa de la tienda.
>
> Se usa en la página: https://aaramirez.github.io/pasarelas-de-pago/11-orquestacion-y-aprobacion.html#11-lab-1

El **enrutamiento por costo** elige el más barato; el **enrutamiento por aprobación**, el que más dice que sí. No siempre coinciden: si un adquirente cuesta 0,3 puntos menos pero aprueba 2 puntos menos, hay que comparar cuánto se ahorra con cuánta venta se pierde.

## Conmutación por falla: si un adquirente se cae, el siguiente

La **conmutación por falla** (*failover*) manda el cobro a otro adquirente cuando el primero no responde. Parece simple y tiene una trampa: **«no respondió» no es «no aprobó»**. Puede que la autorización sí haya ocurrido y solo se haya perdido la respuesta.

*Diagrama: **Cambiar de adquirente sin cobrar dos veces.** ① La tienda pide cobrar; ② la pasarela autoriza por A; ③ no llega respuesta; ④ manda la **reversa** a A para anular lo que pudo haber pasado; ⑤ y ⑥ repite por B; ⑦ la tienda ve un solo cobro.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/11-orquestacion-y-aprobacion.html#11-diagrama-4))

Las reglas que evitan problemas:

1. Se conmuta solo ante **fallas técnicas** (sin respuesta, `91`, `96`), nunca ante una decisión del emisor como `51` o `05`: insistir por otro camino ante una decisión del emisor cuenta como reintento, y las redes lo limitan y lo cobran; no es conmutación por falla.
2. Siempre una **reversa** (*reversal*) del intento que quedó en duda, y un reintento de la reversa hasta que se confirme. Los tiempos y reversos de un *switch* se ven en [Switch transaccional, cap. 3](https://aaramirez.github.io/switch-transaccional/03-tiempos-y-reversos.html).
3. La tienda sigue con su **clave de idempotencia**: repetir la petición no crea dos cobros ([capítulo 4](https://aaramirez.github.io/pasarelas-de-pago/04-la-api-de-pagos.html)).
4. El adquirente de respaldo debe estar **probado con tráfico** antes de necesitarlo.

## Ventas al exterior: adquirencia local frente a transfronteriza

Una venta es **transfronteriza** (*cross-border*) cuando el adquirente y el emisor están en países distintos. El emisor la mira con más sospecha, suele haber cargos extra y a veces pide más autenticación. La **adquirencia local** (*local acquiring*) procesa la tarjeta con un adquirente del país del emisor, y para él es una compra de casa.

*Diagrama: **El mismo pago, dos caminos.** Arriba, una tarjeta española procesada desde el país ZZ. Abajo, procesada en España. El cliente, el precio y la tienda son los mismos.* ([ver el diagrama](https://aaramirez.github.io/pasarelas-de-pago/11-orquestacion-y-aprobacion.html#11-diagrama-5))

Desde el **lunes 12 de junio de 2028**, Pasarela Ejemplo manda las tarjetas emitidas en España a **Adquirencia Atlántica**. En las semanas siguientes su aprobación subió a **88 %**. En mayo se habían aprobado 28 de 40 intentos españoles (70 %); con 88 % serían unos 35, siete ventas más al mes, sin traer un cliente nuevo.

Una advertencia: las reglas de las redes exigen que el vendedor tenga presencia en el país o la región del adquirente, así que no se «apunta» a un adquirente extranjero sin más. Las pasarelas lo resuelven con una entidad propia o con un socio que figura como **vendedor registrado** (*merchant of record*, la empresa que consta legalmente como la que vende). Aquí **Adquirencia Atlántica** es solo el adquirente, y el vendedor registrado de las ventas con tarjetas españolas es una filial de Pasarela Ejemplo registrada en España: su nombre figura en el estado de cuenta de Agustín, responde por los contracargos e impuestos de esas ventas y le paga a Barro y Telar. Es una simplificación del caso. Además, al quedar el emisor y el adquirente en el Espacio Económico Europeo, se aplica la autenticación reforzada de la **PSD2** (*Second Payment Services Directive*, segunda directiva de servicios de pago de la Unión Europea; [capítulo 8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html)): Agustín aprobó en la app de su banco.

El **jueves 15** el pago de Agustín pasó: 96,00 dólares, que su banco convierte a euros (a 1,1000 dólares por euro, unos 87,27, más lo que cobre su banco).

## El tablero del comercio: aprobación, costo por venta, contracargos y tiempo de respuesta

Lo que no se mide no se mejora. Un tablero mínimo tiene cuatro indicadores, siempre **por separado** por país, medio de pago y adquirente. Las cifras de mayo son simuladas:

| Indicador | Cómo se calcula | Mayo 2028 |
|---|---|---|
| **Aprobación** (*approval rate*) | Aprobados / intentos | 91,9 % |
| **Costo por venta** (*cost per sale*) | Comisiones / monto aprobado | 3,7 % |
| **Contracargos** (*chargeback ratio*) | Contracargos / ventas | 0,4 % |
| **Tiempo de respuesta** (*latency*), percentil 95 | 95 de cada 100 cobros responden antes de | 2,1 s |

Un promedio esconde problemas: 91,9 % global puede ocultar un 71 % en un grupo pequeño. Las redes tienen programas que vigilan la proporción de contracargos y de fraude de cada comercio: conviene mirarlos antes de que lo hagan ellas. El análisis de fraude en tiempo real es de [Motores antifraude](https://aaramirez.github.io/antifraude/temario.html).

### Práctica (en la terminal): Un enrutador con conmutación por falla

En la carpeta `pasarelas-de-pago` del [cap. 1](https://aaramirez.github.io/pasarelas-de-pago/01-el-mapa-del-pago-en-linea.html), activa el entorno:

```
# Windows (PowerShell)
cd $HOME\pasarelas-de-pago
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/pasarelas-de-pago
source .venv/bin/activate
```

Guarda este programa como `pp11_enrutador.py`:

```
# Enrutador con conmutación por falla (adquirentes simulados).
from collections import Counter
import random

APRUEBA = {"Ejemplo": 0.94, "Cordillera": 0.92, "Atlantica": 0.88}

def autorizar(adquirente, caido):
    if adquirente == caido:
        return None                      # sin respuesta
    return "00" if azar.random() < APRUEBA[adquirente] else "05"

def cobrar(pais, caido=None, respaldo=True):
    principal = "Atlantica" if pais == "ES" else "Ejemplo"
    codigo = autorizar(principal, caido)
    if codigo is None:
        reversas.append(principal)       # anular lo que pudo haber pasado
        if not respaldo:
            return "sin respuesta"
        codigo = autorizar("Cordillera", caido)
    return codigo                        # un 05 NO se reintenta

def simular(caido, respaldo):
    global azar, reversas
    azar, reversas = random.Random(2028), []
    resultados = Counter(cobrar("ES" if i % 20 == 0 else "ZZ", caido, respaldo) for i in range(2000))
    print(f"caido={caido!s:9} respaldo={respaldo!s:5} aprobadas={resultados['00']:4}  "
          f"sin respuesta={resultados['sin respuesta']:4}  reversas={len(reversas)}")

simular(None, True)
simular("Ejemplo", True)
simular("Ejemplo", False)
```

```
python pp11_enrutador.py
```

1. Agrega un cuarto escenario con la Atlántica caída.
2. Cambia el código para que un `05` también se reintente por Cordillera y mira cuánto «sube» la aprobación.
3. Explica por qué el paso 2 no se hace en la vida real.

**Qué observar:** con el adquirente principal caído y sin respaldo se pierde casi toda la venta; con respaldo baja poco. Cada intento sin respuesta deja una reversa anotada. Reintentar un `05` mejora el número, pero las redes lo restringen y cobran por hacerlo.

### Práctica (en el navegador): Lee un catálogo de códigos de rechazo

Abre como ejemplos del mercado la lista de [códigos de rechazo de Stripe](https://docs.stripe.com/declines/codes) y la de [motivos de rechazo de Adyen](https://docs.adyen.com/development-resources/refusal-reasons). No necesitas cuenta.

1. Busca cómo llaman a «fondos insuficientes» y a «tarjeta vencida».
2. Elige tres motivos genéricos (parecidos al `05`) y mira qué recomienda cada documentación al comercio.
3. Anota cuáles dicen explícitamente que no se reintente.

**Qué observar:** dos pasarelas describen los mismos códigos de red con palabras distintas; un tablero necesita traducirlos a una sola lista propia antes de compararlos.

> **Un caso real.** Una tienda de la región vendía a clientes de varios países y creía que sus rechazos eran «fraude». Al separar por país del emisor descubrió que casi todo se concentraba en uno solo, donde los bancos desconfiaban de comercios extranjeros. Sumó un adquirente local y recuperó una parte importante de esas ventas sin cambiar ni el precio ni la página.

> **En la práctica.** Si atiendes comercios, pide el rechazo **con código y país**, no «me rechazan mucho». Si eres de producto, separa en el tablero los rechazos del emisor de las fallas técnicas. Si eres de finanzas, compara el costo de un adquirente con la venta que recupera, no solo su comisión.

**Lo que te llevas:** Cada compra rechazada sin motivo es una venta perdida: medir la aprobación y enrutar bien gana más que bajar la comisión.

### Pruébate

- **¿Qué diferencia hay entre un rechazo y un falso positivo?**
  Respuesta: Un falso positivo es el rechazo de un cliente legítimo; el rechazo, en general, también incluye los que sí eran fraude.
- **¿Ante qué respuestas se puede conmutar a otro adquirente?**
  Respuesta: Ante fallas técnicas como sin respuesta, 91 o 96; no ante una decisión del emisor.
- **¿Por qué hace falta una reversa al conmutar por falla?**
  Respuesta: Porque la primera autorización pudo ocurrir y perderse la respuesta: sin reversa el cliente podría tener dos reservas.
- **¿Qué gana el comercio con adquirencia local?**
  Respuesta: El emisor ve una compra de su país y aprueba más.
- **¿Cuánto subió la aprobación de las tarjetas españolas?**
  Respuesta: De alrededor de 70 % a 88 % en las semanas siguientes al 12 de junio de 2028.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre el percentil 95 (p95) y el 99 (p99) y cuándo importa?
   Pista: busca «latency percentiles p95».
2. ¿Qué es el **intercambio** transfronterizo y en qué se diferencia del nacional?
   Pista: busca «interregional interchange fee».
3. ¿Qué programas de las redes vigilan la proporción de contracargos de un comercio?
   Pista: busca «card network chargeback monitoring program».
4. ¿Qué es un **cortacircuitos** (*circuit breaker*) en una arquitectura de servicios?
   Pista: busca «circuit breaker pattern».

### Para saber más

- [Stripe: rechazos de pagos (en inglés)](https://docs.stripe.com/declines) · documentación
- [Adyen: motivos de rechazo (en inglés)](https://docs.adyen.com/development-resources/refusal-reasons) · documentación
- [Directiva (UE) 2015/2366 (PSD2)](https://eur-lex.europa.eu/eli/dir/2015/2366/oj) · norma
- [Reglamento Delegado (UE) 2018/389, autenticación reforzada](https://eur-lex.europa.eu/eli/reg_del/2018/389/oj) · norma
