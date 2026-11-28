# Control de mercadería

Análisis del 27 y 28 de noviembre de 2026, a pedido de Jhony. Todavía no hay nada programado y **no está en `v1-real.md`**: es alcance nuevo, aceptado como dirección. Antes de programar cada parte se presenta su plan de entregas.

## La idea

Para un negocio pequeño, el inventario completo (cada producto, cada venta) es lo que más se pide y lo que más rápido se abandona. Una bodega tiene entre 500 y 2,000 productos, vende por unidad y no escanea nada. Moca promete «anota la venta del día» en una sola cifra, y un inventario que descuenta solo obligaría a anotar cada venta producto por producto.

Por eso: **las entradas las lee Moca y las salidas se deducen de un conteo**, sobre una **lista corta** de productos que no pueden faltar (10 a 30), no sobre todo el catálogo.

Lo que le duele al dueño, en orden:

1. No quedarse sin lo que más vende.
2. Saber si de verdad gana (hoy Moca muestra flujo de caja, no ganancia, porque no sabe cuánta mercadería queda; decisiones.md, 29-10-2026).
3. Saber cuánta plata tiene parada en mercadería.
4. Notar cuando el proveedor le sube el precio.
5. Detectar lo que se pierde: merma, vencidos, robo hormiga.

## Niveles

Los tiempos son estimaciones de Claude Code; el impacto es un juicio, no una medición.

| Nivel | Qué hace | A quién sirve | Estado |
|---|---|---|---|
| **A. Mercadería que queda, en soles** | Al cierre de mes, Moca pregunta cuánta mercadería queda. Con eso vuelve «ganaste / perdiste» y aparece la plata parada. 1 a 2 entregas | Todo el que vende mercadería | Aceptado; va primero |
| **B. Productos que no pueden faltar** | Lista corta con stock: entra al comprar, sale por conteo; aviso de lo que falta y lista «Qué comprar». 3 a 4 entregas | Bodega, ferretería, farmacia, librería, ropa | Aceptado |
| **C. Precio de compra por producto** | Último costo, aviso de subida, margen. 2 entregas | Los mismos de B | Aceptado, después de B |
| **D. Merma y diferencias** | El conteo no cuadra con lo esperado. 1 a 2 entregas | Negocios con ayudantes | Aceptado, después de B |
| **E. Inventario completo** | Todos los productos, venta por producto, código de barras, kardex | Pocos | **No se hace**: convierte a Moca en una caja registradora |
| **F. Vencimientos y lotes** | Aviso de lo que vence | Farmacia, agroveterinaria | Para cuando lo pidan |

Restaurantes y comida al paso solo usan el nivel A (su inventario son insumos y recetas). Los servicios, ninguno.

**La ganancia sale del nivel A, no de la lista corta.** La venta del día incluye todos los productos y la lista solo unos cuantos: la lista sirve para saber qué falta, no cuánto se gana.

## Orden de construcción (aprobado el 28-11-2026)

1. **Nivel A:** la mercadería que queda, en soles, y con ella la ganancia. Para todos los planes.
2. **Lista y conteo:** productos, conteo, mínimo y «Qué comprar». Sirve sola, sin tocar las compras, y muestra si el dueño de verdad cuenta.
3. **Compras con productos:** «Escribirlo» y voz primero, la foto con sus líneas después.
4. Costos y margen, merma y diferencias, venta con producto.

Con todas las mejoras son unas 10 a 12 entregas. Los pasos 2 en adelante son del plan **Full**.

## Nivel A: plan aprobado, sin programar (28-11-2026)

Jhony aprobó el plan y pidió dejarlo anotado: **no se programa hasta que él lo pida.**

**Qué verá el dueño**

- **La pregunta.** Al terminar el mes, en Informes (vista Mes) sale una tarjeta: «¿Cuánta mercadería te quedó al cierre de noviembre? Pon lo que te costó, aunque sea aproximado». Un solo monto; se puede corregir después.
- **La ganancia.** Cuando hay respuesta, el informe del mes suma un bloque: «En noviembre ganaste S/ 1,840» (o «perdiste»), con su desglose.
- **La plata parada.** «Tienes S/ 6,200 en mercadería».
- **El flujo de caja no se toca**: sigue siendo lo principal y cuadra con el saldo. La ganancia es un bloque aparte, solo para quien respondió; quien no responde ve lo de hoy, con la advertencia actual.

**Cómo se calcula**

Ganancia = lo vendido − lo que costó la mercadería que salió − los gastos del negocio.

- Lo vendido: por el día de la venta, incluido lo fiado.
- Lo que costó la mercadería que salió: la que había al empezar, más la comprada en el mes (incluida la que se debe), menos la que quedó.
- Gastos del negocio: lo que no es mercadería (luz, alquiler, sueldos).
- No entran lo que el dueño retiró para sí, lo que puso de su bolsillo ni los ajustes del arqueo.

Lo calculan la app y el servidor con la misma regla, con su prueba de paridad.

**Entregas** (una semana entre las dos; los números se confirman al empezar)

| Entrega | Qué trae |
|---|---|
| 103 | La pregunta y su respuesta: se guarda en el teléfono, sube al servidor (migración nueva), se puede corregir y queda en la bitácora |
| 104 | La ganancia y la plata parada en el informe del mes, el PDF, el Excel y «Pregúntale a Moca»; la Demo con un mes respondido y el informe de uso con quién responde. Hay que publicar el servidor |

**Decisiones**

1. La mercadería se pone **al costo** (lo que le costó al dueño), no a precio de venta.
2. **El primer mes**, una segunda pregunta opcional: «¿Y cuánto tenías al empezar el mes?». Sin ella, la ganancia aparece desde el mes siguiente.
3. **Responde el dueño**; la ven el dueño y el contador. El encargado y el ayudante, no.
4. Se llama **«Ganancia aproximada»**.
5. Se pregunta a **todos los rubros menos Servicios y Transporte**, que no tienen mercadería: a ellos la ganancia les sale directo, sin pregunta. Esto cambia en parte lo del 29-10-2026 («Moca muestra flujo de caja, no ganancia»): el flujo de caja se queda y la ganancia se suma.

## La lista de productos

- Es del dueño y con sus palabras («Cerveza Pilsen, caja»). Los nombres de las facturas no crean productos solos.
- Cada producto tiene una unidad de control y cuánto trae la caja o el saco; se pregunta una vez. Las cantidades aceptan decimales (arroz por kilo, queso por peso).
- Cada producto puede tener un mínimo («avísame cuando queden 2 cajas») y un precio de venta.
- El día que se activa un producto se pone cuánto hay: es el punto de partida.
- **Al crear un producto solo se pide el nombre y cuánto hay.** Lo demás se pregunta cuando hace falta: la caja al leer la primera factura, el precio de venta cuando se quiera ver el margen.
- **El mínimo lo propone Moca** después de dos o tres conteos, con el ritmo ya conocido: «De cerveza se te van unas 6 cajas por semana. ¿Te aviso cuando queden 2?».
- Dos productos repetidos se pueden unir, y uno se puede dejar de controlar sin perder su historia.
- Moca propone una lista inicial según el rubro y lo que más se compró.
- Apagado por defecto: lo activa el dueño, y solo se ofrece a los rubros con mercadería.

## Lo que entra: la compra

La compra se anota igual que hoy (un monto, una cuenta). Los productos son un paso opcional encima.

| Forma | Cómo quedan los productos |
|---|---|
| **Decirlo** | «Compré 10 cajas de cerveza a 45 y 5 sacos de arroz a 120»: Moca arma las líneas, calcula el total y lo muestra para confirmar. Sirve para 1 a 4 productos. Si se dice solo el total, se guarda sin productos. Si la suma no cuadra con el total dicho, Moca pregunta |
| **Foto** | La lectura devuelve cada línea (hoy solo cuenta cuántas hay): descripción, cantidad, unidad, precio y subtotal. Una pantalla de revisión permite corregir o quitar líneas; la suma se compara con el total |
| **QR** | El QR de SUNAT no trae los productos. Da la cabecera exacta y Moca ofrece «Tómale foto para leer los productos»; sin foto, la compra queda como hoy y los productos se pueden agregar después |
| **Escribirlo** | Al elegir «Mercadería» salen las pastillas de sus productos para tocar y poner cantidad, y una sección plegada «Agregar productos (opcional)». El monto se llena con la suma; si ya había otro monto, Moca avisa la diferencia |

**El mismo producto escrito distinto en cada factura.** Moca propone y el dueño confirma: «¿Esto es tu "Cerveza Pilsen, caja"?» (sí, es otro, es nuevo, no lo controlo). La respuesta se recuerda por proveedor, así la siguiente factura se empareja sola. Moca nunca une dos productos por parecido sin confirmación.

**El costo.** Costo por unidad = total de la línea, con IGV, dividido entre todas las unidades recibidas (cubre las facturas con precio sin IGV y las bonificaciones «12 + 1»). Se valoriza al último precio de compra.

Una compra puede mezclar productos controlados, no controlados y un flete: solo las líneas emparejadas mueven el stock, y el total no cambia. Corregir o deshacer una compra devuelve el stock.

## Lo que sale

El dueño elige por producto. Al inicio, todos por conteo.

**1. El conteo (camino principal).** El dueño cuenta lo que queda y Moca deduce lo que salió: lo que había, más lo que entró, menos lo que queda. Una pantalla con sus productos y la cantidad esperada; solo se tocan los que cambiaron. También por voz («me quedan 3 cajas de cerveza»). Una vez por semana o antes de hacer el pedido. El conteo dice cuánto salió, no cuánto se vendió.

**2. La venta con producto (opcional, después).** «Vendí 2 bolsas de cemento a 32»: la venta se guarda una sola vez, con su línea de producto. Para productos caros o de poca rotación. En ellos el conteo sí detecta pérdidas.

**3. Lo que sale sin venderse.** Merma (se rompió, venció), lo que el dueño se lleva, lo regalado, y la devolución al proveedor (la única que mueve la plata).

## Reglas

- **Entre conteo y conteo, el stock es una proyección.** Nunca se muestra un número estimado como si fuera contado: «Según tu ritmo, la cerveza se te acaba el jueves». Cada producto dice hace cuánto se contó.
- **Si hay más de lo esperado**, Moca no lo toma como salida negativa: pregunta «¿compraste?».
- **El conteo es la verdad desde su fecha.** Corregir algo anterior al último conteo no cambia el stock de hoy.
- **Un conteo se guarda como «el día tal había 14»**, no como una resta: así dos teléfonos sin señal no se pisan.
- **Stock negativo:** Moca no bloquea la venta; guarda y pregunta después.
- **Roles:** el ayudante puede contar y anotar mermas, pero no ve costos, ganancia ni las diferencias del conteo. Las diferencias solo las ve el dueño.
- **El conteo pendiente se ve en el Inicio**, como una ficha junto a «Te deben» y «Debes»: no depende de la notificación.
- **En «solo anotar»** se puede seguir contando, pero sin avisos.
- La Demo trae mercadería de ejemplo, y el informe de uso (`npm run uso-pilotos`) cuenta cuántos negocios cuentan y cada cuánto.
- **Moca nunca calcula:** el stock, el ritmo y los avisos salen de la capa de datos; los avisos los disparan reglas.

## Lo que recibe el dueño

- Aviso de lo que falta o está por acabarse.
- Lista «Qué comprar», lista para mandar por WhatsApp al proveedor.
- Aviso de que un producto subió de costo, y el margen contra su precio de venta.
- «Pregúntale a Moca» sobre mercadería («¿Cuánta cerveza me queda?», «¿Qué me falta comprar?»).
- La mercadería en el Excel y a la vista del contador.

## Fuera a propósito

- Envases retornables (cajas y botellas con garantía).
- Productos que se preparan (pan, menú, jugos).
- Varios almacenes o locales.

## Falta decidir

Ver `pendientes.md`.
