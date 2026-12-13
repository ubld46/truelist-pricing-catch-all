# Truelist precios: ¿cuánto cuesta validar 10.000, 100.000 o 1.000.000 de correos, cuándo conviene Unlimited y qué límite esconde el plan "ilimitado"? (tabla de planes y coste real de los catch-all)

Validar 10.000 correos en Truelist cuesta $14. Cien mil salen por $90 y un millón por $700, en packs de créditos de pago único que no caducan. La otra vía es Unlimited, una suscripción de $799 a $999 al mes con validación estándar sin tope, que solo empieza a compensar cuando pasas de 1,1 millones de validaciones mensuales.

Aquí tienes los tramos completos, por qué una lista cargada de dominios catch-all puede triplicar la factura, el tope de 10.000 resoluciones que va dentro de Unlimited y los extras que se cobran aparte. Los importes son los que figuran en la página de precios oficial en el momento de esta revisión (diciembre de 2026).

> **La respuesta corta según tu caso**
> - Limpieza puntual por debajo de ~35.000 direcciones: pack de créditos, 10.000 por $14.
> - Lista con mucho catch-all: reserva el triple de créditos para esa parte.
> - Más de 1,1–1,4 millones de validaciones estándar al mes, todos los meses: Unlimited a 12 meses, $799/mes.
> - Necesitas SLA, SSO o informe SOC 2: Enterprise, desde $2.000/mes.

👉 [Ver los precios actuales de Truelist: tramos de créditos y planes](https://truelist.io/pricing?via=li-wen)

## Todos los planes de Truelist en una tabla

| Plan | Qué incluye | Precio | Facturación | Contratar |
| --- | --- | --- | --- | --- |
| **Free** | 100 validaciones, resolución catch-all estándar y mejorada, comprobaciones de sintaxis, DNS y SMTP, 1 usuario | $0 para siempre | Sin tarjeta | [Empezar gratis](https://truelist.io/pricing?via=li-wen) |
| **Pay as you go (créditos)** | 1 crédito por validación estándar con veredicto; 3 por catch-all resuelto; sirve para listas masivas y para la API | Desde $1,40 por 1.000 (10.000 = $14; 1.000.000 = $700) | Pago único, sin suscripción | [Comprar créditos](https://truelist.io/pricing?via=li-wen) |
| **Unlimited** | Validación estándar ilimitada, 10.000 resoluciones catch-all al mes, monitorización de entregabilidad (25 dominios + 50 IP), API, usuarios ilimitados | $999/mes a 3 meses · $899/mes a 6 · $799/mes a 12 | Prepago del plazo completo ($2.997 / $5.394 / $9.588) | [Ver plazos de Unlimited](https://truelist.io/pricing?via=li-wen) |
| **Enterprise** | Todo lo de Unlimited más SLA con garantía de uptime, informe SOC 2 Type II, SAML/SSO, soporte dedicado, white label y throughput a medida | Desde $2.000/mes | Contrato, presupuesto con ventas | [Solicitar precio de Enterprise](https://truelist.io/pricing?via=li-wen) |

Los complementos van aparte del plan principal:

| Producto | Qué es | Precio | Facturación |
| --- | --- | --- | --- |
| Deliverability monitoring | DMARC, SPF y DKIM a diario en hasta 5 dominios, más 10 IP de envío vigiladas en listas negras | $49/mes | Mensual |
| Email finder | Buscar el correo de trabajo de una persona a partir de su nombre y dominio | 25 créditos por búsqueda | Consume tu saldo |
| Phone validation | Validación de teléfonos, mismo saldo que el correo | Próximamente | — |
| Outbound Foundation | Infraestructura de envío gestionada, 3 dominios, 5.000 créditos de validación al mes acumulables | $149/mes | Prepago de 6 meses: $894 |
| Outbound Dedicated | Igual, con 6 dominios | $299/mes | Prepago de 6 meses: $1.794 |
| Outbound Agency | Igual, para gestionar envíos de varios clientes | $999/mes | Prepago de 6 meses |

## Créditos: cómo se calcula el precio real por correo

El descuento por volumen se aplica solo, sin negociar nada. El tramo lo marca la cantidad que compras en ese momento.

| Créditos | Precio | Por 1.000 |
| --- | --- | --- |
| 1.000 | $1,40 | $1,40 |
| 5.000 | $7 | $1,40 |
| 10.000 | $14 | $1,40 |
| 25.000 | $27,50 | $1,10 |
| 50.000 | $55 | $1,10 |
| 100.000 | $90 | $0,90 |
| 250.000 | $225 | $0,90 |
| 500.000 | $350 | $0,70 |
| 1.000.000 | $700 | $0,70 |

Por encima del millón, Truelist remite a su equipo de ventas. Los créditos no caducan y funcionan igual en la carga de listas que en la API, así que un saldo comprado hoy sigue disponible dentro de ocho meses. El pago se hace con tarjeta a través de Stripe.

Un detalle que decide compras: un crédito equivale a un correo con veredicto definitivo. Los correos que quedan en "unknown" no se cobran a ese precio, se cobran a otro.

## El catch-all: la partida que puede triplicar tu factura

Si la comprobación estándar devuelve "unknown" porque el dominio es catch-all, Truelist lanza automáticamente una resolución mejorada que cuesta 3 créditos por dirección resuelta. Ese recargo se aplica solo en ese tramo de la lista, nunca a los correos que ya venían con veredicto claro.

Haz la cuenta con 100.000 direcciones. Si todas volvieran como unknown, necesitarías 300.000 créditos, que a $0,90 por 1.000 son $270 en lugar de los $90 del precio de escaparate. Con un 30% de catch-all, la cifra baja a 160.000 créditos ($144), un 60% más de lo que pensabas gastar.

Antes de comprar el pack grande, valida una muestra de 1.000 o 5.000 direcciones y mira qué porcentaje vuelve como unknown. Con ese dato el presupuesto deja de ser una estimación.

👉 [Calcular créditos según el tamaño de tu lista](https://truelist.io/pricing?via=li-wen)

## Unlimited: cuándo se justifican los $799 al mes

Tres plazos, mismo producto: $999/mes con compromiso de 3 meses ($2.997 por adelantado), $899/mes con 6 ($5.394) o $799/mes con 12 ($9.588). Se cobra el plazo entero al inicio y no existe una mensualidad suelta que puedas cancelar cuando quieras.

La palabra "ilimitado" cubre la validación estándar, sin tope de volumen ni coste por correo. La resolución mejorada de catch-all tiene su propia cuota: 10.000 al mes dentro del plan.

Con la tarifa publicada de $0,70 por 1.000, $799 al mes equivalen a unas 1.141.000 validaciones estándar; $999 equivalen a unas 1.427.000. Es un cálculo propio sobre la lista de precios, no una cifra oficial. Por debajo de ese volumen los créditos salen más baratos, aunque el plan se llame ilimitado.

Lo que sí añade Unlimited frente a comprar créditos: monitorización de entregabilidad para 25 dominios y 50 IP de envío, acceso a la API, usuarios de equipo sin límite y una factura plana que no depende de cuántas veces revalides la misma lista. Los cambios de plazo se aplican en la renovación; si necesitas moverlo a mitad de compromiso, hay que hablar con soporte.

👉 [Comparar los tres plazos de Unlimited y el prepago de cada uno](https://truelist.io/pricing?via=li-wen)

## Extras y letra pequeña que conviene leer antes de pagar

**Monitorización de entregabilidad, $49/mes.** Cubre 5 dominios y 10 IP, frente a los 25 dominios y 50 IP que ya vienen dentro de Unlimited. Son cuotas distintas y no se suman por el hecho de contratar el add-on; si ya tienes Unlimited, este extra sirve para otra cuenta o para ampliar, no para duplicar la cobertura del plan.

**Email finder, 25 créditos por búsqueda.** Una búsqueda sin resultado también cuesta 25 créditos. Los dominios catch-all y los que no tienen servidor de correo salen gratis. A las tarifas publicadas, cada búsqueda cuesta entre $0,018 y $0,035, y 100 búsquedas (2.500 créditos) salen como máximo por $3,50. Puedes subir un CSV y fijar un tope de créditos por ejecución.

**Outbound es otra línea de producto.** Se factura en plazos de 6 meses por adelantado, con renovación automática del plazo completo ($894 en Foundation, $1.794 en Dedicated) y sin botón de cancelación autoservicio: hay que escribir a soporte y el plan sigue hasta el final del periodo pagado. Cada plan incluye 5.000 créditos de validación al mes que se acumulan si no los usas. No mezcles estos precios con los créditos de validación, son cosas separadas.

**Enterprise desde $2.000/mes.** Añade SLA con garantía de uptime, informe SOC 2 Type II, SAML/SSO, soporte dedicado, white label y capacidad a medida. El precio final se negocia con ventas.

## Comparación con otras herramientas, solo con datos

Para el millón de direcciones en una sola limpieza, una comparativa publicada por SimpleVerifier (competidor directo de Truelist, con interés comercial en el resultado) sitúa a Truelist en $700, MillionVerifier en torno a $449, DeBounce en $750 y Bouncer en $2.000, todos en pago único. Esa misma comparativa reconoce que no ha medido la precisión de ninguna de las herramientas. Sus cuentas también ponen el punto de equilibrio frente a un plan plano de $39/mes alrededor de las 35.000 direcciones: por debajo, los créditos de Truelist ganan; por encima, la suscripción mensual sale mejor si revalidas a menudo.

## Preguntas frecuentes

**¿Caducan los créditos?** No. Sirven tanto para listas masivas como para la API y no tienen fecha de expiración.

**¿Hay prueba gratuita?** Hay plan Free con 100 validaciones y sin tarjeta. Una prueba de pago con plazo limitado no aparece publicada.

**¿Puedo pasar de créditos a Unlimited?** Sí, en cualquier momento. Lo que no se puede es cambiar el plazo de un compromiso ya firmado antes de la renovación sin hablar con soporte.

**¿Qué pasa si supero las 10.000 resoluciones catch-all mensuales de Unlimited?** La página de precios no detalla cómo se factura por encima de esa cuota. Si tu lista es mayoritariamente catch-all y vas a firmar 12 meses, pregunta antes por escrito.

## Qué plan elegir según tu caso

- **Limpieza puntual de menos de 10.000 direcciones.** El pack de 10.000 créditos por $14 sobra y te deja margen para revalidar.
- **Entre 10.000 y 50.000.** Los packs de 25.000 ($27,50) y 50.000 ($55) bajan la tarifa a $1,10 por 1.000.
- **100.000 o más de una vez.** Compra $90 para las 100.000 y añade créditos si la muestra revela un peso alto de catch-all.
- **Millón puntual.** $700. Repetirlo cada mes cambia la decisión hacia Unlimited.
- **Millones al mes de forma continua.** Unlimited a 12 meses, $799/mes, y calcula si el volumen supera el umbral de 1,14 millones.
- **SLA, SSO o SOC 2 para el equipo.** Enterprise desde $2.000/mes, sin vuelta de hoja.

Dos comprobaciones antes de pagar: la política de reembolso no aparece detallada en la página de precios, así que confírmala con soporte, y aclara por escrito qué ocurre con las resoluciones catch-all que pasen de las 10.000 mensuales si vas a firmar un plazo largo.

👉 [Ver precios, comprar créditos o contratar Unlimited en Truelist](https://truelist.io/pricing?via=li-wen)
