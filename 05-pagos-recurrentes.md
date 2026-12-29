---
titulo: "Pagos recurrentes y tarjeta guardada"
curso: "Pasarelas de pago"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/pasarelas-de-pago/05-pagos-recurrentes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
