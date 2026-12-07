# Gastos

App web mínima para anotar qué gasté hoy y con qué pagué. Un solo archivo, sin servidor, los datos quedan en el teléfono.

## Cómo se usa

1. Escribe el valor.
2. Toca el método con el que vas a pagar (Bancolombia, Nequi, Efectivo, o una tarjeta de Apple Wallet).
3. Si no escribiste en qué fue, la app te lo pregunta en una cajita (es obligatorio, para que después sepas en qué se fue la plata).
4. La app guarda el gasto, **copia el valor al portapapeles** y abre la app correspondiente. Pegas el número y listo.

Si te equivocaste, el aviso de abajo tiene **Deshacer** por unos segundos. También puedes borrar cualquier gasto del día con la ×.

## Subirla a GitHub Pages

1. Crea un repo en GitHub (por ejemplo `gastos`).
2. Sube `index.html`, `manifest.json`, los `icon*.png` y este `README.md` a la rama `main`.
3. En el repo: **Settings → Pages → Source: Deploy from a branch → main / (root)** → Save.
4. En un minuto queda en `https://TU_USUARIO.github.io/gastos/`.

## Ponerla como app en el iPhone

Abre la URL en Safari → botón Compartir → **Agregar a pantalla de inicio**. Abre a pantalla completa y conserva los datos aunque cierres Safari.

## Presupuesto diario con arrastre

Los días se calculan en hora de Colombia, sin importar la zona horaria del teléfono. Arriba siempre ves **Hoy · jueves, 12 de nov**, lo gastado, el presupuesto del día y cuánto te queda (o cuánto te pasaste), con una barra.

La regla es la misma del Excel: **presupuesto de hoy = base del día + saldo de ayer**, positivo o negativo. La base es 40.000 de lunes a viernes y 96.000 sábado y domingo (se cambia en ⚙︎ → Presupuesto base). Si ayer sobraron 10.600, hoy arrancas con 50.600; si faltaron 20.000, hoy arrancas con 20.000.

El botón **Cuadre** cierra el día: muestra gastado, saldo y lo que salió del ahorro, deja fijar a mano el presupuesto de hoy o el de mañana (si no lo tocas, es automático), y copia el gasto real para pegarlo en el Excel.

Dentro del cuadre, **➕ Añadir al presupuesto diario** sirve cuando entra plata extra (una devolución, una venta, un regalo): pones cuánto y de dónde, y se suma al presupuesto de hoy sin tener que calcularlo a mano. No cuenta como gasto ni toca el ahorro; si sobra, pasa a mañana como siempre. En la home el presupuesto muestra "(+ $50.000 que entró)".

También en el cuadre está **¿Cuadra la plata?**: lo que deberías tener en tu poder del presupuesto normal = saldo de hoy + la base de los días que faltan de la quincena + lo gastado con tarjeta que aún no has pagado (sigue en tu cuenta) − lo que prestaste del presupuesto. Compáralo con lo que tienes en Bancolombia + Nequi + efectivo, sin el ahorro. Escribe ese valor en **Tengo** y la app te dice la diferencia; con **Cuadrar**, si falta plata crea un gasto de hoy "ajuste de cuadre" (en Efectivo) por la diferencia, y si sobra la suma al presupuesto de hoy como ingreso "ajuste de cuadre".

En "Últimos 7 días" cada día muestra gastado, presupuesto y saldo (verde si sobró, rojo si faltó). Con "ver la quincena completa" la lista se despliega ahí mismo desde el día de pago.

## Del ahorro

El botón **Del ahorro** junto a la nota marca el próximo gasto como sacado del ahorro: no descuenta del presupuesto del día y queda en la lista **Por reponer del ahorro** hasta que lo marques con el check (o en el detalle, "Ya lo repuse"). También puedes cambiar un gasto a "del ahorro" después, desde su detalle.

## Quincena

Las quincenas van del día que te pagan hasta el día antes del siguiente pago: por defecto el 15 y el 30 (en ⚙︎ → Quincena se cambian los días). Si un mes te pagan otro día (por ejemplo el 13 porque el 15 cae domingo), en ⚙︎ pones "la quincena actual empezó el" y esa quincena se ajusta sola. Desde el día antes del pago aparece arriba "Nueva quincena: ¿sigues con 40.000 / 96.000?" con botones para seguir igual o cambiar la base.

El botón **📊 Informes** (junto a Cuadre) abre el informe con dos pestañas, **Quincena** y **Mes** (y los periodos anteriores con ‹ ›): base vs gastado hasta hoy con la cuenta explicada (cuántos días entre semana y de fin de semana van, y cuánto suma el periodo completo), promedio diario, proyección al cierre si sigues a ese ritmo, saldo que arrastras a mañana, días que te pasaste, días en cero, día más caro, ahorro y por reponer, tarjetas de crédito por separado, gastado por método con porcentaje, y el día a día con una barra de gastado vs presupuesto. **Copiar tabla para el Excel** copia filas con Fecha · Día · Presupuesto · Gasto real · Saldo · Ahorro, listas para pegar en la hoja.

## Tarjetas de crédito

En ⚙︎ cada método tiene un check **TC** (tarjeta de crédito); vienen marcadas Bancolombia TC, Rappi Crédito y Nu. El gasto con tarjeta entra al presupuesto del día como cualquier otro, pero además se suma aparte, **cada tarjeta por separado** y **sin contar lo marcado "del ahorro"** (eso no se paga del presupuesto): en la pantalla principal ("Tarjetas quincena: Rappi Crédito $75.000 · Nu $120.000") y en el informe de quincena, con un botón Copiar por tarjeta para pasar ese valor al bolsillo con el que la pagas.

En la home, la línea **Tarjetas por pagar** muestra lo que llevas con cada tarjeta desde el último pago (o desde que empezó la quincena si nunca la has marcado). Toca una tarjeta para ver el valor, copiarlo, ver los gastos día por día y, cuando ya la pagaste, darle **✓ Ya la pagué · reiniciar conteo**: el conteo arranca en cero desde ese momento aunque la quincena no haya terminado. Los pagos quedan registrados y en Informes cada tarjeta muestra "✓ pagada el …" con el valor.

## Ahorro

Sección **Ahorro** en la pantalla principal (y en la barra inferior): cuánto tienes ahorrado y en qué cuenta (Bancolombia, Nu, Rappi, Efectivo; "+ otra cuenta" para agregar más). Con **+ agregar** y **− quitar** registras movimientos con nota; tocar una cuenta muestra su historial (se puede borrar un movimiento, cambiar el nombre o quitar la cuenta). Arriba sale **Ahorrado** (lo que tienes), **+ me deben** y **− debo** (solo las deudas marcadas "del ahorro") y **Total con deudas** = ahorrado + me deben − debo. Es independiente del presupuesto diario y de "Del ahorro" en los gastos.

Cada movimiento del ahorro pide el motivo ("¿De dónde viene?" al agregar, "¿Para qué lo sacas?" al quitar) y no se guarda sin él. En el historial de cada cuenta el motivo es el título de cada fila, con "Entró" o "Salió" y la fecha debajo.

## Deudas y préstamos

Sección **Deudas** en la pantalla principal, aparte del presupuesto diario: quién, cuánto, si me deben o debo, y una nota. Cada deuda tiene la pregunta "¿Te lo deben del ahorro?" o "¿Lo vas a sacar del ahorro?": si la marcas, cuenta en los totales de Ahorro y, al marcarla pagada, se abre la ventana de ahorro ya llena para elegir en qué cuenta entra o de cuál sale. Arriba sale el total "me deben $X · debo $Y". El check marca pagada; "ver pagadas" muestra el historial. Tocar una la edita.

Cuando prestas, además de "del ahorro" puedes marcar **💵 ¿Lo prestaste del presupuesto diario?**: no cuenta como gasto (no baja el presupuesto del día), solo se resta en "¿Cuadra la plata?" hasta que te paguen. Las dos opciones son excluyentes.

Antes de quedar pagada, toda deuda pregunta de dónde sale o a dónde entra la plata. Si **debes**: "Del ahorro" abre la ventana para elegir de qué cuenta sale, o "Del presupuesto diario" te pide el método y lo anota como gasto de hoy. Si **te deben**: "Al ahorro" elige a qué cuenta entra, o "A la cuenta normal" lo suma al presupuesto de hoy como ingreso (si lo habías prestado del presupuesto, solo vuelve y no suma nada). La deuda se marca pagada únicamente cuando respondes; si cierras la ventana sigue pendiente.

## Barra inferior

Abajo hay una barra fija con **Inicio** (vuelve arriba), **Informes**, **Ahorro**, **Deudas** (bajan a la sección) y **Ajustes**. Cierra cualquier ventana abierta antes de ir.

## Detalle por método

En el informe, toca cualquier tarjeta o método para ver sus gastos del periodo agrupados **día por día**, con el subtotal de cada día, el total del presupuesto, el promedio por gasto y lo del ahorro aparte. Cada gasto abre su detalle.

## Detalle de un gasto

Toca cualquier gasto de la lista de hoy para ver y editar la nota completa, la hora y la ubicación donde pagaste (con enlace a Mapas). Se puede borrar desde ahí. Para días anteriores, toca el día en "Últimos 7 días" o en el día a día del informe de quincena: abre la lista de gastos de esa fecha y desde ahí cada gasto.

## Ubicación (GPS)

Activada por defecto en ⚙︎. Al registrar un gasto la app pide la ubicación en segundo plano y la guarda con el gasto. La primera vez iOS pregunta si permites la ubicación. El nombre del lugar se consulta a OpenStreetMap solo cuando abres el detalle.

## Enlaces de las apps

Se editan en ⚙︎ (ajustes). Los que vienen por defecto:

| App | Enlace |
|---|---|
| Nequi | `nequi://` |
| Bancolombia | `shortcuts://run-shortcut?name=Bancolombia` |
| Tarjetas (Apple Wallet) | (vacío) |
| Efectivo | (vacío, no abre nada) |

Bancolombia no tiene un enlace público que abra su app, así que se usa un **Atajo de iOS**. Hay que crearlo una vez:

1. Abre la app **Atajos** → **+** → busca la acción **Abrir app** → elige **Mi Bancolombia**.
2. Nómbralo exactamente **Bancolombia** y guarda.

Las tarjetas de Apple Wallet no abren nada: la pantalla de pago (Face ID + acercar al lector) solo se abre con doble clic al botón lateral, y ninguna app puede dispararla. El botón de la tarjeta guarda el gasto y te avisa que ya puedes hacer el doble clic.

## Copia de seguridad

Los datos viven solo en este dispositivo. En ⚙︎ hay **Exportar copia (JSON)** e **Importar copia**. Hazlo cada tanto.

En Ajustes, la fecha de inicio de la quincena puede ser futura: la quincena actual se alarga hasta el día anterior y la nueva arranca ese día; los días entre el día de pago y esa fecha no traen base nueva, solo lo que arrastras.

## Gastos "del ahorro"

Un gasto marcado **Del ahorro** lo pagas con la cuenta normal y no cuenta en el presupuesto del día; queda en **Por reponer del ahorro** hasta que te repongas esa plata sacándola del ahorro. Al marcarlo repuesto (en la lista o en el detalle) se abre la ventana de ahorro ya llena para elegir de qué cuenta sale. Mientras no lo repongas, "¿Cuadra la plata?" lo resta, salvo que esté en una tarjeta de crédito que aún no has pagado.
