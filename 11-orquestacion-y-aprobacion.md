---
titulo: "Orquestación y tasa de aprobación: no perder ventas por rechazos"
curso: "Pasarelas de pago"
posicion: "Capítulo 11 de 11"
url: https://aaramirez.github.io/pasarelas-de-pago/11-orquestacion-y-aprobacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
