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
