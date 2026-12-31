# CLAUDE.md — Proyecto Skadii (SKADIICELL S.A.S.)

> Este archivo lo lee Claude Code automáticamente al iniciar.
> Contiene el contexto y las reglas de trabajo del proyecto. Mantenerlo actualizado.

---

## Qué es este proyecto

PWA (Progressive Web App) de un solo archivo para la operación de **SKADIICELL S.A.S.**
(venta y servicio de equipos iPhone). Toda la aplicación vive en **`index.html`**
(~13.900 líneas): HTML + CSS + JavaScript puro, sin framework ni build step.

- **Sin frameworks**: JavaScript vanilla. No hay React, Vue, ni bundlers.
- **Sin compilación**: el archivo se sirve tal cual. No hay `npm build`, no hay `dist/`.
- **Backend = Google Drive + Google Sheets** vía OAuth (Google API JS + GIS).
  Cada documento se guarda como JSON en su carpeta de Drive y se registra en un spreadsheet.
- **Repositorio**: `davidpar146/Skadii`. Se publica como página estática desde `main`
  en **Netlify** (`netlify.toml`) y en **GitHub Pages** (`.github/workflows/jekyll-gh-pages.yml`).

Otros archivos:
- **`panel-admin.html`**: panel administrativo aparte. Trabaja con datos **importados** que
  quedan en el `localStorage` de ese navegador (no lee Drive). La contraseña NO está en el
  código: se crea en el primer ingreso de cada equipo (≥ 10 caracteres) y solo se guarda su
  hash PBKDF2 con sal (`admin-pass-hash` en `localStorage`).
- **`netlify.toml`**: la entrada `/` abre `index.html`, permite la cámara solo en la app y
  agrega encabezados de seguridad. Solo lo lee Netlify (GitHub Pages lo ignora).
- **App instalable**: `manifest.json` (nombre "Skadii", `display: standalone`, rutas relativas para que
  sirva en Netlify y en GitHub Pages), `icons/` (192, 512, maskable y apple-touch, hechos del logo) y
  `sw.js`. El service worker **no usa caché a propósito** (cada apertura carga la versión publicada);
  no agregarle caché sin una estrategia de actualización. Botón "📲 Instalar app" (`inst…`) en la
  pantalla de ingreso y en el menú: usa `beforeinstallprompt` (Android/Chrome) o muestra los pasos
  (iPhone); se oculta si la app ya está instalada.
- **Imagen de marca**: barra superior negra (`.header`, `theme-color` y `theme_color` en `#000000`)
  con `img/logo-blanco.png`; marca de agua `img/marca-agua.png` (logo en diagonal, a 2x) como capa
  `body::after` sobre el contenido, muy tenue, `pointer-events: none` y `z-index: 50` (debajo de la
  barra y de los modales). Ambas imágenes se generan del logo original; no subir su opacidad sin
  revisar la lectura de los formularios.
- **Barra superior**: en el celular es una sola fila (logo, nombre del módulo, estado y "☰ Módulos", ≤ 64 px). El nombre
  lo pone `navTitulo(modulo)` al final de `mostrarModulo` (`#nav-titulo`, mapa `NAV_TITULOS`) y también la pestaña
  (`document.title`). Por debajo de 400 px el estado queda en el punto (🟢/⚪); "📴 Sin internet" se lee completo.
  La pantalla de ingreso es negra con `img/logo-blanco.png` (`.login-logo`); no tocar la lógica de `google-signin-button`.
- **Colores y controles**: `--success` #15803d y `--warning` #c2410c (contraste ≥ 4,5:1 con blanco); `.btn-danger` (rojo,
  "Anular Remisión") y `.btn-whatsapp` (verde de WhatsApp con texto oscuro). `<meta name="color-scheme" content="only
  light">` y `color-scheme: only light` en `:root` (el modo oscuro forzado invertía la marca). Campos, selects, textarea y
  botones heredan la letra del cuerpo (no bajar de 16 px: iPhone hace zoom). ✕ de los modales, editar/borrar ítem y quitar
  accesorio tienen 44 px de área de toque con `::after` (el dibujo casi no cambia).
- **Franja del documento** (`rem-doc-franja`, Remisiones): número (`doc-number-display`), fecha sin segundos
  (`fecha-display`, un `<span>`, cada 15 s) y `rem-sync-estado`. `.doc-number-display` la siguen usando otros módulos.

---

## Regla de oro

**NO romper lo que ya funciona.** Este es un sistema en producción real.

- Hacer **cambios quirúrgicos y aislados**, no reescrituras.
- Un cambio a la vez; explicar qué se tocó y por qué.
- Preferir **funciones e IDs nuevos con prefijo propio** antes que modificar lógica existente.
- Cuando se reutilice lógica existente (p. ej. la lista de prestadores), **reutilizar los
  helpers compartidos** en lugar de duplicar datos.
- Ante la duda, preguntar antes de editar.

---

## Arquitectura de módulos

La app se organiza por módulos, cada uno con su prefijo de funciones e IDs.
Respetar SIEMPRE el prefijo del módulo al añadir código:

| Módulo               | Prefijo JS / IDs | Qué hace |
|----------------------|------------------|----------|
| Remisiones           | (base) `item-`, `payment-`, `estado-`, `success-` | Venta: consecutivo, dispositivos propios/prestados, pagos, fotos, OCR IMEI, código de barras |
| Accesorios           | `acc…`           | Catálogo por código dentro de Remisiones, precio u obsequio, populares |
| Recargos             | `rec…`           | Recargo por medio de pago (tarjeta, Gora, ADDI, crédito BdB, E-Credit); no afecta el cuadre |
| Cuota inicial        | `cuo…`           | Cuota inicial de un crédito (hoy E-Credit) en efectivo, transferencia, Bancolombia Jairo / Alex (con la foto del soporte, como siempre en esos medios) o retoma; luego el formulario vuelve al crédito por el saldo. Solo **antes** del crédito: con el crédito ya agregado no se ofrece (`cuoCreditoAgregado`) |
| Retoma estandarizada | `rtm…`           | En la retoma, modelo (del iPhone 11 al 18 Pro Max, SE y "Otro equipo") y capacidad salen de listas; el color, de botones con lista compartida en Drive ("Otro color" queda guardado); la batería se escribe con el teclado numérico; ver abajo |
| Datos personales     | `tdp…`           | Antes de guardar la remisión, el cliente responde si autoriza el tratamiento de sus datos con fines contables (Sí / No); ver abajo |
| Borrador             | `borrador…`      | Guarda la remisión en curso en el celular (IndexedDB) y ofrece recuperarla; tras subir el JSON pasa a ser la marca "ya guardada" (`borrador-guardada`) |
| Pendientes de guardado | `rem…`, `success-pendientes` | Muestra, con su motivo, los pasos que fallaron tras guardar una remisión; "Intentar ahora" los fuerza |
| Cola automática      | `cola…`          | Lo que falló tras guardar una remisión o una garantía queda en el celular (IndexedDB `skadii-cola`) y la app lo sube sola, sin duplicar |
| Mantenimientos       | `mant…`          | **Oculto** (`modulosOcultos`, ver abajo). Origen (tienda o cliente), diagrama de daños sobre SVG del iPhone, firma, estados; lista agrupada con detalle |
| Garantías / Cambios  | `gar…`           | Cambio de equipo, diferencia de precios, autorización por clave; pestaña 📋 Lista con 🔎 Detalle |
| Pagar Prestadores    | `prest…`, `prestadores…` | Agrupa equipos prestados pendientes y registra pagos. **Con clave** (ver Asesores) |
| Ingresos Pendientes  | `ing…`           | Cobros a empresas financieras. **Con clave** (ver Asesores) |
| Inventario / Gastos  | `inv…`, `gas…`   | Menú "📦 Inventario y Gastos": pestañas 💸 Nuevo gasto, 📋 Gastos (con clave, totales por categoría) y 📦 Bajas (solicitudes y aprobación) |
| Buscar Remisión      | `bus…`           | Busca por número, cliente, NIT, teléfono o IMEI; detalle y reenvío del comprobante en imagen (`busComprobanteDe`; la anulada lleva la marca ANULADA) o "💬 Abrir chat". Sin internet (o si Drive falla) busca en el índice del celular (`busDatosLocales`, anuladas en `skadii-bus-anuladas`) y lo dice; el detalle pide internet. Una anulada se abre con `busVerDetalle(id, true)`: título "· ANULADA", franja roja y confirmación antes de reenviarla |
| Comprobante en imagen | `img…`, `prestImagen…` | Arma el comprobante como imagen PNG en el celular (canvas, sin librerías) y lo comparte por WhatsApp con el menú del celular; ver abajo |
| Índice de remisiones | `idx…`           | Resumen de cada remisión en IndexedDB del celular; solo lee de Drive lo nuevo o modificado, 16 a la vez y guardando cada tanda de 100 (si se sale a mitad no se pierde lo leído). Lleva `v: IDX_VERSION` (hoy 2: costo de cada ítem y retoma de cada pago). Solo el Resumen exige la versión, y solo en sus fechas: `idxActualizar(alAvanzar, { desde, hasta })` lee únicamente las remisiones creadas en ese rango (± `IDX_MARGEN_DIAS`, por `createdTime`); 🔎 Buscar (sin fechas) no relee las de versión vieja |
| Resumen del día      | `res…`           | Ventas de un día o de un rango (sin anuladas): totales, por día, por medio de pago y por asesor; utilidad bruta y ganancia potencial solo para administradores; compartir por WhatsApp. **Con clave** (ver Asesores) |
| Sesión de Google     | `ses…`, `menu-cerrar-sesion` | Recuerda la cuenta y el permiso vigente en este celular para no pedir la cuenta en cada ingreso; "Cerrar sesión de Google" en el menú. El chip del encabezado dice "📴 Sin internet" sin red (`sesEstadoRed`, eventos `online`/`offline`) |
| Configuración del negocio | `CONFIG_NEGOCIO`, `neg…` | Lo que cambia entre negocios (Skadii, IMAX): nombre, teléfono, logo del comprobante, títulos de hojas, carpetas, medios de pago con recargos y cobros, asesores de transición, prestadores iniciales, accesorios |
| Asesores             | `ase…`           | Lista de asesores desde `CLAVES-ASESORES-V2` (activos, `solo_remisiones`), respaldo en el celular y lectura tolerante del archivo |
| Equipos              | `eq…`            | Inventario de iPhones por IMEI en la hoja `INVENTARIO-EQUIPOS-SKADII` (Equipos / Movimientos / Precios), en dos bodegas (Skadii y Sirley); se mueve solo con Remisiones, Anulación y Garantías |

### Configuración del negocio (`CONFIG_NEGOCIO`, al inicio del script)
- Todo valor propio del negocio vive ahí y el resto del código lo lee de ese objeto (meta del plan de
  combinación con IMAX: pasar módulos entre las dos apps cambiando solo esta configuración).
- `mediosPago[]`: `codigo` (se guarda en la remisión: no cambiarlo), `nombre`, `etiqueta`, `icono`,
  `recargoPct` o `recargoOpciones`, y `cobro: { plazoDias }` si deja un `Cobro-…` pendiente.
  `descontable: true` habilita en el recargo "➖ Descontado del cupo (cupo completo)" (`recEsDescontado`): lo digitado
  es el cupo, el pago guarda `cupoUsado` y `amount` = cupo − recargo (el abono real, que es lo que cobra el `Cobro-…`).
  En ADDI está en `false` hasta que el administrador confirme. `soloFoto: true` = el medio solo pide la foto del
  comprobante. `recargoInterno: true` (E-Credit, 12 %): el adicional es un registro contable interno que **no** sale en el
  comprobante del cliente (`recInterno`); siempre va sumado al crédito y el pago guarda `recargoInterno` y
  `creditoSolicitado` (valor del equipo + adicional); `amount` sigue siendo el valor del equipo. `cuotaInicial: [...]` =
  medios con que se puede dar la cuota inicial de ese crédito (botón "💵 Registrar cuota inicial", `cuo…`): la cuota es un
  pago más marcado `cuotaInicial: <código del crédito>` y el crédito guarda `cuotaInicialMonto`; el `Cobro-…` de E-Credit
  espera el crédito solicitado (lo que consigna E-Credit: valor financiado + adicional, sin la cuota inicial, que ya la
  recibió la tienda) y guarda `valor_equipo`, `credito_solicitado`, `adicional` y `cuota_inicial`. Por eso la cuota se
  registra **antes** del crédito: si el crédito ya está agregado, `cuoRender` no ofrece el botón y pide quitarlo, registrar
  la cuota y volver a agregarlo por el saldo (`cuoCreditoAgregado`; también lo revisa `cuoCon`). Bancolombia y Datáfono quedan **comentados** en la lista, listos para dejar cobro a 7 días: no
  activarlos sin confirmar. **Bancolombia Jairo** (`bancolombia_jairo`) y **Bancolombia Alex** (`bancolombia_alex`), después de
  Transferencia (decisión del usuario, dic. 2026): transferencias a esas dos cuentas, con `soloFoto: true` (piden solo la foto
  del soporte, sin banco ni referencia) y sin cobro pendiente.
  `RECARGOS`, `EMPRESAS_FINANCIERAS`, `ING_DIAS_PLAZO` y `REM_NOMBRES_MEDIOS` se derivan de aquí;
  la lista `#payment-method` la llena `negAplicar()`. Un medio que ya no esté muestra su código.
- `bancos` (decisión del usuario, dic. 2026: **solo Banco de Bogotá y Bancolombia**):
  botones de un toque (`rem-bancos`, `remBancosRender` / `remBancoElegir`) bajo "Banco al que ingresó" en Transferencia y
  Coordinadora, que escriben en `payment-reference` el mismo texto que antes se tecleaba (el campo sigue para otro banco);
  `negAplicar` llena con ellos (más "Otro") la "Cuenta receptora" de Ingresos (`ing-pago-cuenta`). Lo guardado no cambia.
- `carpetas` = `FOLDER_IDS` y `archivos` = `CONFIG_FILES` (mismos IDs de producción).

### Retoma estandarizada (`rtm…`)
- Decisión del usuario (dic. 2026): las retomas se eligen de listas, desde el iPhone 11. `CONFIG_NEGOCIO.retomaModelos`
  (`{ grupo, modelos: [{ modelo, capacidades }] }`, grupos del 18 al 11 y SE; el `modelo` va sin "iPhone", como en
  📱 Equipos: `13 Pro`, `Air`, `SE 2022`) llena `rtm-modelo` (`rtmLlenarListas`, desde `negAplicar`); al elegirlo,
  `rtmModeloCambio` llena la capacidad de ese modelo. "Otro equipo" muestra el campo de texto de siempre
  (`retoma-descripcion`, p. ej. otra marca) y oculta capacidad y color.
- **Color con botones** (decisión del usuario, dic. 2026: no en lista; se empezó con Negro y Azul,
  `CONFIG_NEGOCIO.retomaColores`), los mismos para todos los modelos: `rtm-colores` (`rtmColoresRender`, `rtmColorElegir`, el
  elegido queda en el campo oculto `rtm-color`) y "✏️ Otro color", que pide `rtm-color-otro`. Lo escrito se guarda con la
  primera letra en mayúscula y, si ya está en la lista (sin mirar mayúsculas ni tildes), como está allá (`rtmColorDeTexto`).
  **Como los prestadores**: al agregar la retoma, un color nuevo entra a la lista (`rtmColorAgregar`) y sale como botón en
  todos los celulares. La lista vive en **`RETOMA-COLORES.json`** (carpeta principal, `{ colores: [...] }`), se lee al entrar
  (`rtmColoresCargar`, se lee aunque tenga comas de más o de menos) y se crea con el primer color nuevo. Antes de escribir se
  relee y se une (`rtmColoresUnir`: se conserva lo que agregó otro celular y no se revive lo que se quitó a mano); si la
  relectura falla no se escribe y el color va en la próxima. Una escritura a la vez (`rtmColoresGuardando`). Si al entrar no
  se pudo leer, se usa la última del celular (`skadii-retoma-colores`) y no se escribe en Drive (`rtmColoresCargaOk`).
  Quitar un color (p. ej. mal escrito) = editar el archivo en Drive; las remisiones guardadas no cambian.
- **Batería** (`rtm-bateria`,
  "Capacidad máxima de la batería"; decisión del usuario, dic. 2026: **no** en lista): campo con teclado numérico
  (`inputmode="numeric"`, 1 a 100, solo dígitos, `rtmBateriaInput`) o el botón "No muestra el %" (`rtm-bat-sin`,
  `rtmBateriaSinPct`, bloquea el campo). Por debajo de `retomaBateriaMinima` (70) solo avisa (`rtm-bat-aviso`). Se guarda igual
  que antes: `"87%"` o `"No muestra el porcentaje"`. Todo es obligatorio (`rtmLeer` dice qué falta y lo marca); `rtm-vista`
  muestra cómo queda.
- `retomaItem` guarda como siempre `descripcion` (= "iPhone 13 Pro 128 GB Azul", o lo escrito en "Otro equipo"),
  `cantidad`, `valor`, `imei` y `estado`, más `bateria` y, si salió de la lista, `modelo`, `capacidad` y `color`. Las remisiones
  viejas solo tienen `descripcion`. Agregar un modelo = agregarlo a la lista; quitarlo no cambia lo guardado.
- A 📱 Equipos pasan modelo, capacidad, color y batería tal como se eligieron (`eqRegistrarDesdeRemision`); sin `modelo`
  (Otro equipo o la cola de antes) se sigue leyendo del texto con `eqParsearEquipo`. Un equipo que ya estaba actualiza su batería.
  La lista de pagos y el detalle de 🔎 Buscar muestran la batería. Equipos acepta también 2 TB (`EQ_CAPACIDADES`, `eq-f-capacidad`).

### Autorización de tratamiento de datos personales (`tdp…`)
- Decisión del usuario (dic. 2026): tarjeta `tdp-card` encima de "Guardar remisión", con el texto (`tdp-texto`, `tdpTexto()`
  desde `CONFIG_NEGOCIO.tratamientoDatos`: `responsable`, `contacto` (correo o dirección; vacío = solo nombre y teléfono, que bastan: decisión del usuario, dic. 2026) y
  `texto` con `{responsable}` / `{contacto}`) y los botones "✅ Sí autoriza" / "✋ No autoriza" (`tdpElegir`, `role="radio"`).
- Responder es obligatorio: sin respuesta `guardarDocumento` no guarda y marca `tdp-opciones`. Con **No** la remisión se guarda
  igual (decisión del usuario) y lo dice `tdp-nota`. El JSON lleva `autorizacionDatos: { autoriza, texto, fecha }` (el texto
  exacto que se leyó: prueba de la autorización). 🔎 Buscar lo muestra; el comprobante del cliente y la hoja no cambian.
  `limpiarTodo` lo deja sin responder (`tdpReset`); el borrador guarda y recupera la respuesta (`tdp`).

### Resumen: rango de fechas, utilidad bruta y ganancia potencial (`res…`)
- **Rango** (decisión del usuario, dic. 2026): botones Hoy, Ayer, Esta semana (lunes a hoy), Este mes y Mes pasado
  (`resRango`, `resRangoFechas`, marcado con `resMarcarRango`) y campos Desde (`res-fecha`, el de siempre) / Hasta
  (`res-hasta`); si uno pasa al otro, el otro se mueve (`resFechaCambio`). Con más de un día: tarjeta "Por día" y la lista de
  remisiones plegada (`details.res-lista`). `resCargaId`: solo pinta la carga más reciente y nada después de cerrar la sesión.
- **Utilidad** (solo si quien entró es administrador, `resEsAdmin(resAsesor)`; quien tiene `ver_resumen` ve el resumen sin ella;
  decisiones del usuario, dic. 2026), tarjeta `res-utilidad`, calculada en `resCalcularUtilidad` tras leer 📱 Equipos
  (`eqLeerInventario(false)`, `resPintarUtilidad`):
  - **Utilidad bruta** = venta de los equipos − su costo. Costo: el de la fila de Equipos si es de esta venta
    (`remision` = la remisión; costo + costo de mantenimiento); si no, el `costo` de la remisión (en el prestado, lo que se le
    paga al prestador). Sin costo no entra y se lista. Accesorios (sin costo registrado) y recargos (cubren comisiones) no entran.
  - **Ganancia potencial** = precio de 📱 Equipos › Precios (`eqPrecioDe`, modelo + capacidad, precio de usado) − costo de cada retoma recibida
    (valor de la retoma, o el costo de su fila de Equipos + mantenimiento si la fila es de esa retoma: notas
    `Retoma Remision-NNNN ·`). Sin precio no entra; si ya se vendió tampoco (su ganancia está en esa venta). No es dinero todavía.
  - Si Equipos no se puede leer, se avisa y se usan solo los costos de las remisiones, sin precios (nada de una lectura vieja).
  - **No** va en el mensaje de WhatsApp (decisión del usuario).

### Asesores
- Salen del archivo **`CLAVES-ASESORES-V2`** en Drive (`aseLista(modulo)`): `"activo": false` los oculta y
  `"solo_remisiones": true` los deja solo como Asesor Principal y colaboradores de Remisiones (no en
  Mantenimientos ni Inventario). Agregar un asesor = agregarlo al archivo; no se toca el código.
- Listas **de transición** en `CONFIG_NEGOCIO.asesores`: `respaldo` (hoy Camilo, Sirley, Nicolas y Sara: se muestran
  aunque aún no estén en el archivo; si están, manda el archivo) y `ocultos` (hoy Male, Sandra, Josue y Karime: ya no
  trabajan; no se muestran aunque sigan en el archivo sin `activo: false`). Vaciarlas cuando el archivo esté al día.
  Equipo actual (dic. 2026): Camilo y Sirley administradores; Nicolas y Sara asesores (los roles y claves van en el archivo).
- La última lista leída se guarda en el celular (`skadii-asesores`, solo nombres, nunca claves) y se usa si
  Drive falla, para no dejar la venta sin asesores. El archivo se busca por nombre (el más reciente) si su ID
  falla, y se lee aunque tenga comas de más o de menos (`aseDescargarClaves`, `aseParsearJSON`).
- Claves de 4 dígitos y permisos (`autorizar_garantias`, `registrar_gastos`, `administrador`,
  `ver_resumen`) viven en **`CLAVES-ASESORES-V2`** en Drive (`CONFIG_FILES.clavesAsesores`), no en
  el código. Garantías (con su aviso `gar-auth-aviso`) y Gastos listan a quien tenga el permiso en ese
  archivo; la aprobación de Inventario, solo a los administradores.
- **Resumen del día** pide asesor + clave y solo deja entrar a administradores o a quien tenga
  `ver_resumen` (`resPuedeVer`). La sesión se cierra al salir del módulo, con "Salir" o tras más de
  5 minutos con la app en segundo plano. Nunca poner una contraseña en el código (repo público).
- **Pagar Prestadores e Ingresos Pendientes** (decisión del usuario, dic. 2026) piden lo mismo con un solo juego de
  funciones (`ASE_ACCESO`, `aseAccesoMostrar` / `aseAccesoEntrar` / `aseAccesoSalir`; tarjetas `prest-auth-card` y
  `ing-auth-card`, contenido en `prest-panel` e `ing-panel`): administradores, o quien tenga `pagar_prestadores`
  (Prestadores) o `registrar_ingresos` (Ingresos) en el archivo. Hasta entrar no se lee nada de Drive. La sesión es por
  módulo y se cierra igual que la del Resumen; al cerrarla se borra lo pintado y se cierra el modal de pago, salvo que el
  pago se esté registrando (botón deshabilitado), que termina solo.

### Equipos (inventario de iPhones, `eq…`)
- Traído del módulo de IMAX. Vive en la hoja de Google `CONFIG_NEGOCIO.hojaInventario` (`INVENTARIO-EQUIPOS-SKADII`,
  carpeta principal; se crea la primera vez que el administrador guarda algo) con las pestañas **Equipos** (17 columnas,
  `EQ_COLUMNAS`, una fila por IMEI; la 17, **Bodega** (Q), se agregó al final), **Movimientos** (Fecha, IMEI, Equipo, Movimiento, Detalle, Usuario) y **Precios**
  (Modelo, Capacidad, Precio, Condición). Todo se escribe con `valueInputOption: 'RAW'`.
- **Lista de precios por condición** (decisión del usuario, dic. 2026: los volantes traen nuevo y seminuevo): la columna
  Condición dice `Nuevo`, `Usado` (también se lee "Seminuevo") o vacío (vale para los dos; así quedan las filas de antes, que
  tenían 3 columnas). `eqPrecioDe(modelo, capacidad, condicion)` toma el de la condición del equipo; si no hay, el general;
  sin condición conocida, el general o el de usado. Un usado nunca toma el precio de nuevo. La caja de 📱 Equipos con nuevos y
  usados muestra los dos (`eqPrecioGrupo`); el aviso del IMEI en Remisiones y el margen usan la condición del equipo; la
  ganancia potencial del Resumen usa el de usado. Guardar (`eqGuardarPrecios`) escribe encabezado y filas en una sola
  llamada y **después** borra lo que sobra abajo (si falla, la lista anterior no se pierde); no se repite modelo + capacidad +
  condición.
- **Lista vigente** = `CONFIG_NEGOCIO.preciosEquiposIniciales` (`[modelo, capacidad, precio, condición]`, título en
  `preciosEquiposTitulo`; hoy "Navidad, dic. 2026", 34 usados y 16 nuevos de los volantes). Siembra Precios al crear la hoja y
  la carga el botón "📥 Cargar lista vigente" del cuadro (`eqCargarListaVigente`): actualiza el precio de cada modelo +
  capacidad + condición, agrega los que faltan, reemplaza la fila sin condición de lo que la lista trae por condición y deja lo
  demás; lo cambiado queda en amarillo (`eq-p-cambio`) y **nada se guarda hasta "Guardar precios"**. Sin precios en la hoja, el
  cuadro abre con la lista vigente toda en amarillo. Para una lista nueva: reemplazar la lista y su título en `CONFIG_NEGOCIO`.
  Decisiones del usuario: con SIM física (SF) no se carga aparte (va el precio normal, y el SF solo si es la única versión);
  los agotados no van; los precios dudosos de los volantes se cargaron tal cual y el administrador los corrige en el cuadro.
- Modelos como en la retoma: `Air`, `16e`, `17e`, `Duo`. Al leer un texto (`eqParsearEquipo`), "iPhone 17 Air" = `Air` y
  "iPhone Duo" = `Duo`; un "Air"/"Duo" sin "iPhone" ni número sigue sin leerse. `eqOrdenModelo` pone el Air con los 17.
- **Bodegas** (decisión del usuario, dic. 2026: inventario inicial de dos bodegas, Skadii y Sirley):
  `CONFIG_NEGOCIO.bodegas` (`EQ_BODEGAS`; la primera, `EQ_BODEGA_PRINCIPAL`, es la principal). La bodega va en la columna
  Bodega; una fila sin bodega (las de antes) es de la principal (`eqBodegaDe`). En las hojas que no la tenían, `Q1` se
  escribe la primera vez que se guarda un equipo (`eqAsegurarColumnaBodega`). Los nombres se comparan sin tildes,
  mayúsculas, "Bodega de" ni letras dobles ("Skaddi" = Skadii, `eqBodegaNorm` / `eqBodegaClave`). En 📱 Equipos: botones
  Todas / Skadii / Sirley (`eq-filtro-bodega`, `eqSetBodega`; las tarjetas, los estados y el costo en stock cuentan la bodega
  elegida), el chip 🏬 en cada equipo, cuántos de cada bodega en la caja (viendo Todas) y el buscador también busca la
  bodega. ✏️ Editar tiene la bodega (`eq-f-bodega`); cambiarla deja el movimiento "Traslado: A → B" (solo el administrador
  traslada y cambia estados; los asesores ven la disponibilidad de las dos). Las retomas y lo que entra por garantía van a la
  principal; una venta no cambia la bodega.
- **Propio o de Sirley en la remisión** (decisión del usuario, dic. 2026: que el asesor no se equivoque): un equipo de la
  principal es **Propio**; uno de otra bodega se vende como **Prestado por** el prestador que se llama como la bodega
  (Sirley → SIRLEY, `eqPrestadorDeBodega`; así se le paga en 💰 Pagar Prestadores). El aviso del IMEI (`eqRemisionRevisarImei`)
  lo dice y, si el asesor aún no eligió, lo marca solo (`eqRemAplicarSugerido`); si eligió distinto, avisa, y al agregar el
  dispositivo pregunta (`eqRemConfirmarBodega`: Cancelar lo cambia a como debe ir). Solo con el inventario ya leído y el
  equipo en stock (`eqRemEstadoSugerido`); el valor a pagar sigue escribiéndolo el asesor. Vendido así (o en una garantía
  que sale prestada por SIRLEY) el equipo pasa a Vendido en 📱 Equipos (`eqEsBodegaPrestador`); los demás prestados no se tocan.
- **IMEI malo** (los Excel traían IMEI de 14 o 16 dígitos, o que no cuadran con el dígito de control): `eqImeiValido`
  (15 dígitos + Luhn). Al cargar entran en **Por revisar** con la nota de qué revisar (`eqImeiProblema`; con 14 dígitos
  sugiere el último). Solo un IMEI que no es válido se puede corregir en ✏️ Editar (`eq-f-imei-aviso`): la fila es la
  misma, la nota pasa a "IMEI anterior: …" (`eqQuitarNotaImei`) y queda el movimiento "IMEI corregido". Una carga o
  conteo con los 15 dígitos de un IMEI al que le faltaba el último también lo propone corregir (`eqImeiCorregidoDe`).
- Los asesores ven Disponible y En mantenimiento. El modo administrador (permiso `administrador` + clave) ve costos y
  márgenes, agrega/edita equipos, carga el Excel, edita precios y coteja el conteo; se cierra al salir del módulo o tras
  5 minutos en segundo plano (`eqSalirAdmin`). Guardar equipo, precios, aplicar conteo y deshacer conteo van con `sinDobleToque`.
- **Cargar Excel / Cotejar conteo** (`eqProcesarExcel` → `eqInterpretarExcel(filas, mapa)`): acepta `.xlsx`, `.xls`, `.csv` y
  `.ods`; se convierte en una hoja temporal de Drive para leerlo y se borra. Usa la pestaña "Equipos" o la primera donde haya
  IMEI, y los números largos sin formato (un IMEI no llega como `3,56E+14`). Las columnas se reconocen por varios nombres
  (`EQ_EXCEL_CAMPOS`: "IMEI", "Serial / IMEI", "Equipo", "Descripción", "Referencia", "Modelo", "Capacidad", "Color", "Estado",
  "Valor compra"…), aunque haya títulos arriba; si no, por el contenido (15 dígitos / nombre de iPhone). Equipo + modelo +
  capacidad + color se unen en un solo nombre. El formato de IMAX ("IMEI", "Equipo", "Propiedad"…) se lee igual que antes.
  Cargar **siempre** muestra el modal `eq-columnas-modal` con las columnas y una vista previa: nada se escribe hasta
  "Continuar" (`sinDobleToque`). Si no reconoce el IMEI (o el equipo, al cargar), el administrador elige la columna y queda
  recordada en el celular para los Excel con los mismos encabezados (`skadii-eq-columnas`, solo posiciones). Un estado que
  la app no conoce entra como Por revisar con el del Excel en Notas (`eqEstadoDeExcel`). El conteo puede traer solo IMEI.
  Desde las bodegas el cuadro también pide **la bodega** de esos equipos (`eq-col-bodegas`, obligatoria salvo que el Excel
  traiga su columna Bodega / Ubicación / Sede), ya elegida si el nombre del archivo la dice (`eqBodegaDeTexto`:
  "Bodega_de_Sirley.xlsx"); no se recuerda con las columnas. Con dos bodegas **el conteo siempre pasa por el cuadro** y solo
  revisa los Disponibles de su bodega (`eqCompararConteo(..., alcance)`): los de la otra no se tocan, y un equipo contado que
  la app tiene en otra bodega se propone trasladar (tipo `traslado`).
  Formato del informe de inventario (Bodega Skadii): "Nombre producto" con el IMEI al final ("iPhone 12-128- 3569…":
  `eqImeiDeExcel` toma el número de 8 a 17 dígitos sin pegarle "12-128", y el nombre queda sin él), "Total en productos"
  (cantidad: 0 = se omite, más de 1 = nota) y "Valor unitario"; también "Costo real". Lo que va entre paréntesis en el nombre
  pasa a notas; "SEMI" = Usado; "SIM FISICA", "COLOR", "SEMI", "RETOMA" no son color; un "75%" del nombre es la batería
  (`eqBateriaDeExcel` lee también 0,81); un costo negativo no se carga (nota); un "Max" sin "Pro" deja nota.
  **Formato común con el programa multi-empresas** (decisión del usuario, dic. 2026: un solo archivo para los dos;
  plantilla `Plantilla_carga_equipos.xlsx`, pestaña "Equipos"): Nombre, Propiedad (Propio / Consignación), Dueño, IMEI, Estado,
  Fecha de último movimiento (= fecha de ingreso aquí), Costo, Batería, Condición, Bodega y Notas. Una fila "Consignación" o
  "Prestado" es de otro dueño y se omite, como en el formato de IMAX, **salvo** que su bodega (columna Bodega o la elegida en el
  cuadro) sea una bodega de la tienda que no es la principal (Sirley, `eqEsBodegaPrestador`): esa entra a esa bodega.
  El multi-empresas ignora Bodega y Notas; esta app ignora Dueño.
  Ojo: `eqImeiDeExcel` (limpia la celda del Excel) no es `eqLimpiarImei` (la de las conexiones con los demás módulos).
- Conexiones (`eqRegistrarDesdeRemision`, `eqRevertirAnulacion`, `eqRegistrarDesdeGarantia`, `eqRegistrarDesdeMantenimiento`
  → `eqAplicarOperacion`): venta de equipo propio → Vendido; retoma (solo iPhone) → Por revisar con costo = valor de la
  retoma (y modelo, capacidad, color y batería elegidos en la retoma estandarizada); anulación → lo vendido vuelve a Disponible y la retoma queda para verificar; garantía → el que sale, Vendido; el
  que entra, Por revisar (o De baja si va al proveedor o es pérdida); mantenimiento de un equipo **de la tienda** → En
  mantenimiento al ingresar; al cerrarlo, Entregado → Disponible y No reparado → Por revisar, y el precio final se suma al
  costo de mantenimiento (un Vendido o De baja no se "revive": queda una nota para verificar). Los prestados y los equipos
  de clientes nunca se tocan, salvo el prestado por la dueña de una bodega (SIRLEY). Si no existe la hoja, no se hace nada.
- **Si el inventario falla, la operación ya quedó guardada**: el paso va a la cola automática como
  `{tipo: 'inventario', accion: 'remision'|'anulacion'|'garantia'|'mantenimiento', docName, ...}`. Es idempotente: cada
  cambio revisa si ya se aplicó (estado / "Último movimiento" con el mismo documento) y al reintentar no se escriben los
  movimientos que ya están en Movimientos con ese documento (`eqMovimientosDeDoc`).
- En Remisiones, debajo del IMEI (`eq-rem-imei-info`) avisa si el equipo está Disponible (y llena la descripción),
  Vendido u otro estado; solo avisa, no bloquea. El escáner y el OCR disparan el evento `input` del campo.

### Mantenimientos (`mant…`)
- **Quitado del menú** (decisión del usuario, dic. 2026: ya no se reciben teléfonos de clientes para soporte técnico; lo de la tienda se maneja desde 📱 Equipos, que tiene el estado "En
  mantenimiento" y el costo de mantenimiento). `CONFIG_NEGOCIO.modulosOcultos: ['mantenimientos']`: `negAplicar` oculta el
  botón del menú y `mostrarModulo` lleva a Remisiones si se pide un módulo oculto (`negModuloOculto`). El código, los
  `Mantenimiento-NNNN.json` de Drive y lo que haya en la cola (`accion: 'mantenimiento'`) no se tocan: quitarlo de la lista
  lo vuelve a mostrar tal como estaba. Lo de abajo describe el módulo tal como queda guardado.
- **Origen primero** (`mantSetOrigen`): el formulario (`mant-form-cuerpo`) aparece al elegir "🏢 SKADIICELL" (equipo de la
  tienda) o "👤 Cliente". El de la tienda no pide datos ni firma del cliente (`mant-card-cliente` y `mant-card-firma` ocultas):
  se guarda `origen: CONFIG_NEGOCIO.origenPropio` (`'skadii'`; no cambiarlo, queda en cada archivo), `cliente.nombre` = nombre
  del negocio y `firma_cliente: null`; se conecta con 📱 Equipos. El de cliente guarda `origen: 'cliente'`. Los archivos viejos
  no tienen `origen` y se tratan como de cliente. Al cerrar (novedad Entregado / No reparado) el de la tienda tampoco pide
  inspección ni firma. La firma se redimensiona al mostrarse (`mantFirmaAsegurarTamano`).
- **Lista agrupada** (`mantCargarLista`): lee **todos** los `Mantenimiento-NNNN.json` (sin tope de 50) y guarda un resumen sin
  firmas en el celular (IndexedDB `skadii-mant-indice`); en cada carga solo lee de Drive los nuevos o modificados. Los que no
  se movieron en `MANT_DIAS_RECIENTES` (60) días y el celular aún no tiene se leen al tocar "📂 Cargar los más antiguos".
  Tarjetas resumen y grupos plegables: En mantenimiento, Con novedad, Finalizados (últimos `MANT_DIAS_FINALIZADOS` = 7 días
  desde el cierre) y Finalizados anteriores; un grupo cerrado no se pinta hasta abrirlo. Buscador `mant-buscar` (hasta 4
  dígitos = número; 5 o más = también teléfono, identificación o IMEI). Si en Drive hay copias del mismo número se muestra
  una sola, la de más novedades (`mantQuitarDuplicados`); los archivos no se tocan.
- **🔎 Detalle** (`mantVerDetalle`, modal `mant-detalle-modal`): ingreso, novedades y salida, con las fotos de
  `fotosMantenimientos` (`Mantenimiento-NNNN-…`) y las firmas (lee el archivo completo; solo pinta firmas PNG/JPEG en base64).
- **Errores con su causa** (`mantMotivoError`): sin conexión, sesión vencida (muestra la franja), sin permiso, Drive lleno,
  límite de Google, error N. Si el JSON ya se subió y algo falla después, el aviso dice que quedó guardado y que no lo repita.

### Garantías (`gar…`)
- Pestañas **➕ Nueva** (`gar-tab-content-nuevo`, el formulario de siempre) y **📋 Lista** (`gar-tab-content-lista`,
  `garMostrarTab`). Al abrir la lista (`garCargarLista`) se leen los `Garantia-….json` de la carpeta `garantias`; queda en
  memoria un resumen **sin la firma** y al actualizar solo se leen las nuevas o modificadas (y las que no se pudieron leer, que
  se cuentan y avisan). Más reciente primero, de a 30 ("Ver más"). Buscador `gar-buscar` (`garCoincide`): hasta 4 dígitos =
  número de remisión; 5 o más = IMEI; texto = cliente, equipos, prestador o autorizador.
- **🔎 Detalle** (`garVerDetalle`, modal `gar-detalle-modal`): motivo, equipo que entra (destino, daños, fotos de
  `fotosGarantias` `Garantia-NNNN-SS-…`), equipo que sale (prestado, costo), diferencia y autorización con la firma (lee el
  archivo completo; solo pinta firmas PNG/JPEG en base64). Los archivos no se tocan.
- **Lo que falla al guardar va a la cola automática** con el nombre de la garantía: la foto del equipo que entra
  (`{tipo: 'foto'}`), el `Prestado-Garantia-…` (`{tipo: 'archivo'}`, mismo formato de Pagar Prestadores) y el inventario de
  equipos (`eqRegistrarDesdeGarantia`). El modal de éxito lo muestra en la caja azul `gar-success-pendientes` (se actualiza
  sola, `garRefrescarPendientes`); "Intentar ahora" (`garReintentarPendientes`) fuerza la cola y cerrar no pregunta (salvo
  `colaSoloMemoria`). Si no se pudo subir la garantía, el aviso dice el motivo (`garMotivoError`) y el formulario se conserva.

### Gastos (`gas…`)
- Mismo formato que IMAX (no cambiarlo): `Gasto-NNNN.json` en la carpeta `gastos` (`tipo:'gasto', numero, fecha_registro,
  categoria, proveedor, descripcion, monto, fecha_gasto` (AAAA-MM-DD del formulario)`, metodo_pago, referencia, notas, asesor,
  soporte_foto, soporte_foto2, estado:'pendiente_contabilizar'`), fotos `Gasto-NNNN-Soporte.jpg` / `-Soporte2.jpg` en la misma
  carpeta y categorías en `CATEGORIAS-GASTOS.json` (`{ categorias: [...] }`; se crea con `GAS_CATS_DEFAULT` si no existe y se lee
  aunque tenga comas de más o de menos). En pantalla el número se ve `Gas-NNNN`.
- Pestañas (`gasMostrarTab`): 💸 Nuevo gasto (`gas-tab-content-nuevo`), 📋 Gastos (`gas-tab-content-lista`) y 📦 Bajas
  (`gas-tab-content-categorias`: es Inventario, el nombre viene de antes). Al entrar al módulo abre Bajas, como antes.
- **Registrar** pide asesor con permiso `registrar_gastos` (o administrador) + clave (`gasPuedeRegistrar`); la lista de nombres
  solo trae a quien tiene el permiso. Antes de guardar se relee el consecutivo (todos los `Gasto-NNNN.json`,
  `gasLeerConsecutivo`) y se verifica que el número esté libre, como en Inventario. Una vez subido el JSON, la foto que falla va
  a la cola automática (`{tipo: 'foto'}`) y nada lo hace repetir; si no se subió, el aviso dice el motivo (`gasMotivoError`).
- **📋 Gastos** pide asesor con el mismo permiso + clave (decisión del usuario: en IMAX la lista está abierta, aquí no, porque
  muestra nómina y gastos del negocio); la sesión se cierra al salir del módulo, con "Salir" o tras 5 minutos
  en segundo plano (`gasCerrarSesion`). Lee todos los gastos (en memoria; al actualizar solo los nuevos o modificados), filtra por
  mes (`gas-mes`, arranca en el actual; "Todos los meses") y muestra total, **totales por categoría** y cada gasto con sus fotos.
- **Categorías**: la administración (permiso `administrador`) las edita en la lista (`gas-cats-card`, `gasCatGuardar` con
  `sinDobleToque`). Si el archivo no se pudo leer (`gasCatsOk` falso) no se reescribe. Quitar una no cambia los gastos viejos.

### Accesorios
- `CONFIG_NEGOCIO.accesorios` (= `ACCESORIOS_CATALOGO`): `{ codigo, nombre, categoria }`. El **código**
  (ACxx / V-x) es el identificador oficial y no se repite. Categorías en `CONFIG_NEGOCIO.categoriasAccesorios`.
- **Comprobante del cliente** (modal de éxito e imagen de WhatsApp, `remBloquesComprobante`; también lo reenvía Buscar): cada ítem con
  su precio o "obsequio" (`remDescripcionCliente` quita el "(Obsequio)" del final; `remPrecioCliente`), Total, Pagado y, si
  falta, Saldo pendiente (`success-total-venta`, `success-total` = pagado, `success-saldo-fila`). El código del accesorio
  ("AC01 · …") **no** se muestra: `CONFIG_NEGOCIO.comprobanteCodigosAccesorios` está en `false` (decisión del usuario,
  dic. 2026; en `true` volvería a salir). Lo guardado (JSON, Sheets) no cambia. En la lista del formulario 🎁 solo marca obsequios.
- Agregar o quitar un accesorio = editar el catálogo. Quitarlo no afecta remisiones viejas
  (cada una guarda su código y nombre). Los populares salen de `ACCESORIOS-POPULARIDAD.json`
  en Drive, filtrados por el catálogo. Al guardar, `accGuardarPopularidad` relee el archivo y suma solo lo de este celular
  (`accPopularidad` − `accPopBase`), una escritura a la vez; si la lectura al entrar falló (`accPopCargaOk` falso) no crea
  otro archivo ni pisa el que hay.

### Convenciones de naming ya en uso
- Selector de prestadores en Remisiones: `prest-chips-list`, `item-prestado-por`, `prestadoresLista` (lista compartida).
- Selector de prestadores en Garantías (equipo que sale): `gar-sale-…` (reutiliza `prestadoresLista`).
- **Buscador de prestadores** (`prest-buscar` y `gar-sale-prest-buscar`, decisión del usuario, dic. 2026): sin texto se ve la
  lista de siempre (5 más usados, "Ver más" y "+ OTRO" solo al final, a propósito). Con texto (`prestadoresFiltrar`: sin
  tildes, mayúsculas ni espacios, "i mod" = IMOD) salen todos los que coinciden y, si ninguno se llama así,
  "+ Agregar «texto»" (`prestadoresChipsFiltro`), que abre el cuadro de nuevo prestador ya escrito, con su aviso de duplicado
  (`prestadoresAgregarBuscado` / `garSalePrestadoresAgregarBuscado`). `prestadoresReset` y `garSalePrestadoresReset` lo vacían.
- La lista de prestadores sale de `PRESTADORES-LISTA.json` en Drive (`CONFIG_NEGOCIO.prestadoresIniciales` solo
  la crea la primera vez). Si no se pudo leer, se usa la última guardada en el celular (`skadii-prestadores`) y
  **no** se guarda en Drive (`prestadoresCargaOk`), para no crear otra lista sin los nombres nuevos.
  Antes de escribir, `prestadoresGuardarLista` relee el archivo y une (`prestadoresUnir`): los nombres que agregó otro
  celular se conservan (y aparecen aquí), y la frecuencia = la de Drive + lo sumado en este celular desde la última lectura
  (`prestadoresFrecBase`). Una escritura a la vez (`prestadoresGuardando`). Si la relectura falla se escribe como antes.
- Con "Prestado", el costo del ítem se llama "Valor a pagar a {prestador} *" (`remCostoEtiqueta`) y es **obligatorio**
  (decisión del usuario, dic. 2026): en $0 no se agrega y se marca el campo (también para el equipo que sale en Garantías),
  para que 💰 Pagar Prestadores nunca muestre un préstamo en $0. Para un equipo propio el costo sigue siendo opcional.
- **🔒 Datos internos** (`<details class="rem-interno">`, cerrado; decisión del usuario, dic. 2026: el cliente suele ver la
  pantalla): en la tarjeta del ítem van Propio/Prestado, el prestador y el costo; en E-Credit (`recRender`, recargo interno)
  el valor, el adicional y el crédito a solicitar (si el asesor lo abrió, sigue abierto mientras escribe el monto); en la
  lista de pagos, el adicional interno. El aviso al agregar dice solo "✅ Dispositivo agregado". Solo cambia lo que se ve.
- Modales de éxito: `success-modal` (remisiones), `gar-success-modal` (garantías).

### Comprobante en imagen (`img…`, decisión del usuario, dic. 2026)
- **Motor común** `img…`: `imgCanvas(bloques)` dibuja en un canvas de `IMG_ANCHO` (1080 px) el logo
  (`CONFIG_NEGOCIO.logoComprobante`), nombre y teléfono del negocio y los bloques (`titulo`, `aviso`, `dato`, `seccion`, `item`,
  `linea`, `total`, `nota`; colores por nombre: `exito`, `peligro`, `suave`). `imgPreparar(fn)` la arma **antes** del toque
  (la ventana de compartir solo se abre con un toque) e `imgCompartir(blob, nombre)` usa `navigator.share({ files })`:
  el asesor elige WhatsApp y el chat. Si el celular no comparte archivos o no dejó, sale `img-vista-modal` con la imagen para
  mantener presionada o descargar; si el asesor cierra el menú no pasa nada más. Sin emojis dentro de la imagen.
- **Remisión** (y Buscar): "📲 Enviar comprobante por WhatsApp" comparte `Remision-NNNN.png` (`remBloquesComprobante`, el mismo
  contenido que tenía el texto; `remTextoComprobante` queda pero ya no se envía) y "💬 Abrir chat del cliente"
  (`remAbrirChat`) abre `wa.me/57…` sin texto, para el cliente que no está en contactos: se abre el chat y luego se envía la imagen.
- **Pagar Prestadores**: ya **no** se pide foto del comprobante (se quitó `btn-prest-soporte`). Al confirmar, con lo que **sí**
  quedó pagado (en un pago a medias, solo esos equipos y su parte del monto), `prestComprobanteGuardar` arma el comprobante
  (`prestBloquesComprobante`: pagado a, método, referencia, quién registró, equipos con IMEI y remisión, total), lo deja listo
  para "📲 Enviar comprobante por WhatsApp" (`prestCompartirImagen`, también en "Pago no completado") y lo sube en JPEG a
  `recibosCaja` como `Pago-<prestador>-<ms>-Comprobante.jpg`; ese nombre queda en `pagos[].soporte_archivo` (con
  `soporte_foto: true`). Si no sube, va a la cola automática (`{tipo: 'foto'}`, documento `Pago <prestador>`) y el pago no se
  repite. Los pagos viejos con `-Soporte.jpg` no cambian.
- El modal de éxito de Remisiones lleva el encabezado `success-encabezado`: logo SKADIICELL
  (PNG incrustado en base64), nombre y teléfono **317 146 5168**. Sin círculo verde ni título;
  la confirmación es la línea `success-drive-ok` (o la caja `success-pendientes`).
- Debajo del monto del pago, `payment-falta` dice "Falta por pagar: $Z" siempre que haya ítems (`remActualizarFalta`, se llama
  desde `actualizarResumenPagos`, el cambio de medio, `recSetForma` y `limpiarFormularioPago`) y el botón "Usar el saldo"
  (`remUsarSaldo`) lo copia al monto; sin botón si no hay medio, con retoma, con cuota inicial en curso o con cupo completo.
- `rem-telefono-aviso` (`remTelefonoAviso`, al salir del campo): avisa si el teléfono no sirve para WhatsApp. No bloquea.
- Al tocar un accesorio, `acc-selbox` se lleva a la vista y el cursor queda en `acc-precio`.
- `acc-cantidad` aparece dos veces a propósito (dos plantillas alternativas: precio u obsequio).

---

## Helpers compartidos (usarlos siempre)

- **`sinDobleToque(this, 'clave', fn)`**: todo botón que guarde en Drive se llama así en su
  `onclick`. Bloquea el botón ("⏳ Guardando...") hasta que termina y **renueva la sesión de
  Google** si venció (`asegurarSesionGoogle` / `renovarSesionGoogle`; el permiso dura ~1 hora).
  Excepción: `prestConfirmarPago`, que tiene su propio bloqueo.
- **`faltaCampo([[valor, 'id', 'Nombre visible'], ...])`** y **`marcarCampoFaltante(id, msg)`**:
  validaciones que dicen qué campo falta, lo marcan en rojo y llevan la pantalla hasta él.
- **`confirmarImeiDudoso(imei, idCampo)`**: si el IMEI no son 15 dígitos válidos (Luhn), pide confirmar.
- **Fechas — `fechaLocalISO()`, `fechaLocalYMD()`, `formatearFechaCorta()`**:
  - Toda fecha que se guarde en un documento usa `fechaLocalISO()` (hora local con zona, p. ej.
    `2026-11-22T20:30:00-05:00`). **Nunca `new Date().toISOString()`**: es UTC, 5 horas adelante
    de Colombia, y desde las 7 p. m. deja el archivo con fecha del día siguiente.
  - Valores por defecto de `<input type="date">`: `fechaLocalYMD()`.
  - Para mostrar una fecha guardada: `formatearFechaCorta(fecha)` o `new Date(fecha)`.
    **Nunca `fecha.slice(0, 10)`**: los registros viejos están en UTC.
- `parsearValor`, `formatMoney`, `formatearInput` para dinero; los campos de dinero llevan
  `inputmode="numeric"` (no el NIT ni el IMEI, que pueden llevar guión o letras).
- **Pintar datos — `escHtml(t)` y `jsArg(v)`**: todo dato del usuario o de Drive que se pinte con
  `innerHTML` va con `escHtml(...)`; si va como argumento de un `onclick`, con `jsArg(...)`
  (`onclick="fn(${jsArg(nombre)})"`). Nunca `'${nombre}'` dentro de un onclick: un apóstrofo lo rompe
  y un `<img onerror>` se ejecuta con el token de Drive. Los avisos (`mostrarToast`) usan textContent.
- **Avisos — `mostrarToast(msg, ms)`**: un solo temporizador (`toastTimer`): un aviso nuevo reemplaza al anterior
  y dura lo suyo. `toastOcultar()` lo quita (se llama al abrir los modales de éxito); con un `.success-modal.show`
  el aviso sale arriba para no tapar "Aceptar" ni "WhatsApp". `#toast` lleva `role="status"`. Lo rutinario no se avisa
  (al entrar, `cargarClavesAsesores()` no dice "Cargando/Asesores cargados"; con 🔄, `{ avisar: true }`, sí); los errores
  dicen la causa y qué hacer, nunca "Ver consola".
- **Errores al guardar — `remMotivoError(e)`** (Remisiones y Buscar) y `garMotivoError` (Garantías) reutilizan
  `mantMotivoError`: sin conexión, sesión vencida, sin permiso, Drive lleno, límite de Google, error N. Sin internet el
  guardado de la remisión lo dice y recuerda que los datos siguen en el formulario.
- **`conReintentos(fn, intentos)`**: reintenta subidas que fallan por un momento (1 s, 2 s…).
- **`driveListarTodo(params)`** (pagina con `nextPageToken`) y **`driveLeerJSONs(archivos)`** (lee de a 10,
  reintenta 429/5xx, `doc = null` si falló): usarlos para listar carpetas completas; contar los `null`
  y avisar en vez de mostrar "todo al día".
- **`celdaTexto(v)`**: todo texto del usuario que va a Sheets (USER_ENTERED) pasa por aquí: lo que
  empieza por `= + - @` o es solo dígitos (IMEI, NIT) se guarda como texto.
- **Fotos livianas — `fotoReducir(dataUrl)`** (dentro de `subirImagenDrive`, así cubre todos los módulos y la cola): lado
  mayor `FOTO_LADO_MAX` = 2000 px en JPEG `FOTO_CALIDAD` = 0,85. No agranda, no toca lo que no es imagen y, si falla, tarda
  más de 8 s o pesa más, deja la original. Al elegir de la galería, `fotoReducirEnSitio` reemplaza la foto por la liviana
  solo si sigue siendo la misma. La cámara pide 1920×1080 y, si el celular no acepta, la de siempre (el OCR del IMEI, como
  antes). Nombres y carpetas no cambian.
- **Fotos — `capturedPhotos` es compartido por todos los módulos.** Cada módulo borra y copia solo sus
  claves (Remisiones: `REM_FOTOS` / `remLimpiarFotos()`). Nunca `capturedPhotos = {}`.

---

## Guardado de una remisión (`guardarDocumento`)

1. Valida campos (también que el cliente haya respondido la autorización de datos, `tdpRespuesta`); si quedó algo escrito
   sin tocar "Agregar" (dispositivo, ítem en edición, accesorio elegido, pago,
   cuota o retoma, fotos de un pago: `remPendienteSinAgregar`) pide confirmar; si los pagos no cuadran con el total,
   también pide confirmar (no bloquea).
2. Reserva el consecutivo con un archivo `Remision-NNNN.lock` y sube `Remision-NNNN.json`. El documento lleva **copias**
   de los ítems y pagos: si el formulario se toca mientras guarda, lo que se registra sigue siendo lo del JSON.
3. **Desde que existe el JSON, nunca se repite el guardado completo** (crearía una remisión
   duplicada con otro número). Cada paso siguiente se intenta por separado y, si falla, se
   agrega a `fallas`: fotos, fila en Sheets, equipos prestados, cobros pendientes, inventario de equipos.
   `agregarFilaExcel`, `registrarPrestadosEnDrive` y `registrarCobrosPendientes` reciben el
   parámetro opcional `fallas` y agregan ahí el reintento del archivo exacto que falló.
   - **Justo después del JSON** el borrador pasa a ser la marca `{guardadoComo, cliente, guardadoEn}`
     (`borradorMarcarGuardado`) y no se vuelve a escribir el formulario encima (`remGuardadoComo`). Si la app se cierra
     a mitad, al volver se muestra `borrador-guardada` ("ya quedó guardada… búsquela en 🔎 Buscar") en vez de ofrecer
     "Recuperar" (que crearía la misma venta con otro número).
   - Las fotos entran a la cola **antes** de subirlas (`remEncolarFotos`, mismo nombre y carpeta de siempre,
     `remFotosDe`; si dos pagos traen la misma foto, p. ej. dos soportes, la primera conserva el nombre y las otras llevan
     `-1`, `-2`: `Remision-NNNN-Soporte-Pago-1.jpg`) reservadas en `colaReservados` (la cola no las toca mientras este guardado las sube); al subir cada una
     se quita de la cola (`remSubirFotos`); si falla, queda con su motivo. Orden: fila de Sheets, `Prestado-…`,
     `Cobro-…` e inventario primero; las fotos al final.
   - Frecuencia de prestadores y popularidad de accesorios van **sin esperar**, después de abrir el comprobante
     (`remTrasGuardar`).
   - Si algo lanza un error después del JSON, lo que falló va a la cola, el formulario queda en pantalla pero
     `guardarDocumento` se niega a guardarlo otra vez y `borrador-guardada` ofrece "🧹 Empezar otra remisión"
     (`borradorMarcaCerrar` → `limpiarTodo`).
4. Cada falla lleva `dato` (`{tipo: 'foto'|'archivo'|'sheets'|'inventario', ...}`: todo lo necesario para repetir
   ese paso) y `colaAgregar` la guarda en la **cola automática** (`cola…`, IndexedDB `skadii-cola`).
   La app la sube sola, sin que el asesor haga nada: 3 s después de guardar, al volver el internet,
   al volver a la app, al entrar con Google (`colaAlEntrar`), al renovar la sesión y cada 2 minutos;
   cada paso que sigue fallando espera su turno (30 s, 1 min, 2 min… hasta 10 min). **Antes de subir
   se revisa que no esté ya** (`colaArchivoYaEsta` por nombre y carpeta, `colaFilaYaEsta` en la
   columna A de la hoja): la primera vez pudo quedar arriba aunque no llegó la respuesta, y así nunca
   se duplica un préstamo, un cobro ni una fila. Sin sesión vigente (`colaSesionLista`) o sin internet
   no intenta. El modal de éxito muestra lo pendiente con su motivo en una caja azul informativa que
   se actualiza sola; "Intentar ahora" (`remReintentarPendientes`) fuerza la cola; cerrar no pregunta
   (salvo que la cola solo viva en memoria, `colaSoloMemoria`). Si algo lleva más de un día sin
   subir, al entrar se avisa que hay que decirle al administrador. La frecuencia de prestadores y la
   popularidad de accesorios son informativas: si fallan no tumban la remisión.
5. Mientras guarda, el botón `rem-btn-guardar` dice el paso (`remProgreso`: número, remisión, hoja, préstamos y cobros,
   "foto i de N") y `rem-progreso-aviso` dice "no cierre la app" y, desde el JSON, "ya quedó guardada como …";
   `sinDobleToque` devuelve el botón a su texto.
   `limpiarTodo()` limpia el formulario (también el de dispositivo y el de pago), quita `remGuardadoComo` y borra el
   borrador (o la marca).
6. Debajo del número, `rem-sync-estado` dice lo que pasó al leerlo de Drive (`remSyncEstado`): leído o no se pudo
   leer; en ambos casos se confirma al guardar.
7. El consecutivo se relee justo antes de guardar y la doble verificación también mira `.lock`
   rivales (gana el más antiguo); si la verificación falla se reintenta el mismo número.

Mismo principio en los demás módulos: **una vez subido el JSON, nada lo hace repetir**.
Mantenimientos e Inventario releen y verifican su número antes de guardar y las fotos que fallan
se avisan; Garantías usa el siguiente sufijo libre (`Garantia-0042-01`, `-02`…) y lo que falla
va a la misma cola automática de Remisiones (se ve en `gar-success-pendientes`).
Toda lectura o PATCH con `fetch` revisa `response.ok`; si se va a reescribir un archivo, se lee
fresco y se verifica que sea del tipo y estado esperados (nunca reescribir con una respuesta de error).

---

## Integraciones con Google (puntos sensibles)

- **OAuth**: `gapi` (Google API) + `google.accounts` (GIS). La inicialización está al final
  del script, en `window.addEventListener('load', …)`. No tocar el flujo de auth salvo necesidad.
  `handleAuthClick` registra cuándo vence el permiso (`tokenVenceEn`).
  `api.js` se carga con `defer` (no frena el primer dibujo; corre después del script principal, que no usa `gapi` al
  cargar): en `load` se inicia de una vez si Google ya está y, si no, con el intervalo de 500 ms y 10 intentos de siempre.
  `sesEntrar` hace las seis cargas de la entrada a la vez (`Promise.allSettled`: consecutivo, hoja, asesores,
  prestadores, popularidad, colores de la retoma; ninguna depende de otra) y después avisa "Conectado", sube la cola y revisa la franja.
- **Ingreso sin pedir la cuenta cada vez (`ses…`)**: nunca usar `prompt: 'consent'` (obligaba a elegir
  cuenta y aceptar permisos en cada ingreso). `sesOpcionesPermiso()` pide `prompt: ''` con
  `login_hint` = la cuenta recordada (`skadii-cuenta-google` en `localStorage`, se toma de
  `drive.about.get`); sin cuenta recordada, el ingreso usa `select_account` y la renovación `''`.
  El permiso vigente y su vencimiento se guardan en `skadii-sesion-google` (al entrar y al renovar,
  `sesGuardarPermiso`); al abrir la app, `sesRestaurar` lo usa si le quedan más de 5 minutos, lo
  comprueba con `drive.about.get` y entra directo (`sesEntrar`, la misma carga que el ingreso normal).
  Si Google lo rechaza (401/403) se borra; sin internet se conserva y se muestra el botón. La ventana
  de Google solo se puede abrir con un toque, así que pasada la hora hay que tocar "Continuar con
  Google" (ya sin elegir cuenta). `sesCerrar` (menú) borra permiso y cuenta de este celular y recarga;
  **no** revoca en Google a propósito: cerraría la sesión de los demás celulares con la misma cuenta.
- **Franja de sesión (`ses-franja`, `sesFranja…`)**: 5 minutos antes de vencer el permiso aparece arriba (encima
  de los modales) "Tu sesión de Google vence en N min — Renovar"; vencida, se pone roja. "Renovar" abre la
  ventana de Google con ese toque y **no recarga** (el formulario no se pierde); × la oculta hasta que cambie el
  estado. Un 401 de Google en cualquier `fetch` (`sesVigilarFetch`) o en Sheets/cola llama a
  `sesSesionRechazada()`: la marca vencida y muestra la franja; lo que falle queda en la cola y se sube al renovar.
  `renovarSesionGoogle` comparte un solo pedido en curso (`sesRenovacionEnCurso`): nunca abre dos ventanas.
- **Carpetas de Drive**: definidas en `CONFIG_NEGOCIO.carpetas` (= `FOLDER_IDS`). Cada tipo de documento tiene su carpeta.
  No cambiar estos IDs sin confirmar con el usuario; apuntan a carpetas reales en producción.
- **Subida de archivos**: helpers `subirArchivoDrive(...)` y `subirImagenDrive(...)`.
- **Registro en Sheets**: `agregarFilaExcel(...)`. El ID de la hoja se guarda **por equipo** en
  `localStorage` (`spreadsheet_id`); si un equipo no lo tiene, `verificarOCrearSpreadsheet`
  crea una hoja nueva (encabezado en `REM_ENCABEZADO_SHEETS`).
  - La fila pasa por `remAppendSheets`: si el equipo no tiene hoja, la crea antes de escribir; si la
    hoja quedó inservible (404 o 403 sin permiso de edición) crea una nueva; si le falta la pestaña
    "Remisiones" (400 "parse range") la agrega con encabezado; luego reintenta una vez. Red, límite de
    Google, API apagada o falta de permiso de Sheets no se "reparan": van a la cola automática. Con 401
    pone `tokenVenceEn = 0`: la cola espera y la próxima acción con `sinDobleToque` renueva la sesión.
  - `remMotivoSheets(error)` / `colaMotivo(error, dato)` dan el motivo en palabras; la lista de
    pendientes lo muestra al lado del paso (`detalle`).
- **Compatibilidad entre módulos**: el módulo "Pagar Prestadores" detecta archivos cuyo nombre
  empieza por `Prestado-` en la carpeta `prestamosPagos`, con `estado: 'pendiente'` y un array
  `equipos[]`. Cualquier registro nuevo de equipo prestado DEBE seguir ese mismo formato para que
  el reporte de pagos lo recoja. (Ver `registrarPrestadosEnDrive` y `garRegistrarPrestadoEntregado`.)
  - **Pago por equipo**: al pagar, cada equipo pagado lleva `pagado: true` y `fecha_pago`, el archivo
    acumula `pagos[]` (`monto` de ese archivo, `monto_lote`, `equipos`: posiciones pagadas) y pasa a
    `estado: 'pagado'` solo cuando todos sus equipos lo están. `prestCargar` omite los ya pagados.
  - Antes de pagar se verifica que el archivo siga `pendiente` (no pagar dos veces).
  - **Pago no completado** (`prest-error-pago-modal`): dice equipo por equipo qué quedó pagado, qué no (con el motivo,
    `prestMotivoHttp`) y qué no se tocó por estar ya pagado o anulado. "🔁 Reintentar solo los faltantes"
    (`prestReintentarFaltantes`) reabre el pago con los mismos datos y solo esos equipos; como se relee cada archivo, un
    equipo que sí quedó pagado aunque no llegó la respuesta no se paga dos veces. Cada intento arma su propio comprobante
    con lo que quedó pagado (ver "Comprobante en imagen").
- **Cobros a financieras (`Cobro-…` en `ingresos`)**: un abono que no completa el cobro lo deja en `'parcial'` con
  `monto_recibido`, `diferencia` (recibido − esperado) y `abonos[]` (`monto, fecha, cuenta, soporte` del formato común con
  IMAX, más `fecha_pago, cuenta_bancaria` de siempre); sigue a la vista por el saldo y pasa a `recibido` al completarse.
  Se leen también los de antes (`'pendiente'` con `abonos[]`, `'parcial'` con `ingreso_registrado.monto_real`, que
  `ingAbonosDe` convierte en el primer abono). Saldo: `ingSaldo(doc)`; abiertos: `ingEsPendiente(doc)`. Los cobros nuevos
  guardan además `metodo` (agrupa en Ingresos, `ingClave`), `plazo_dias` y `cupo_usado` si hubo cupo completo.
  Dos pagos del mismo medio en una venta (p. ej. dos ADDI) no comparten nombre (decisión del usuario, dic. 2026): el primero
  es `Cobro-Remision-NNNN-Addi.json` como siempre, el segundo `…-Addi-1.json`, el tercero `…-Addi-2.json`
  (`registrarCobrosPendientes`). Con el mismo nombre, si el segundo fallaba, la cola lo daba por subido al ver el primero.
- **Anulación**: verifica que la remisión exista y no esté ya anulada, y confirma con cliente y total.
  Luego `anulMarcarRelacionados` pone `estado: 'anulado'` (con `anulacion: {archivo, asesor, motivo,
  fecha}`) a los `Prestado-Remision-NNNN-…` y `Cobro-Remision-NNNN-…` que sigan pendientes y **sin
  pagos ni abonos**; los que tienen dinero de por medio no se tocan y se avisa. Volver a anular la
  misma remisión reintenta lo que haya quedado sin marcar. Cualquier asesor con su clave puede anular
  (decisión del usuario).

## Librerías externas (con verificación de integridad)

`html5-qrcode@2.3.8` (escáner) y `tesseract.js@5.1.1` (OCR del IMEI) se cargan desde unpkg con
`integrity` (SRI sha384) y `crossorigin="anonymous"`. **Si se cambia la versión hay que
recalcular el hash**, o el navegador bloquea la librería y dejan de funcionar el escáner y el OCR.
Calcularlo sobre el archivo del paquete oficial de npm:
`openssl dgst -sha384 -binary archivo.min.js | openssl base64 -A`.

---

## Flujo de trabajo con Git (importante)

Como toda la app es un único archivo crítico:

1. **Trabajar en una rama**, nunca directo en `main`:
   ```
   git checkout -b ajuste/<descripcion-corta>
   ```
2. Aplicar el cambio en `index.html`.
3. Revisar SIEMPRE el diff antes de confirmar:
   ```
   git diff
   ```
4. Commit con mensaje claro en español describiendo el ajuste.
5. Abrir Pull Request hacia `main`, mergear (squash) y borrar la rama.

### Política de automatización (acordada con el usuario)

El usuario pidió el flujo **totalmente automático**: el asistente ejecuta
solo los pasos 1–5 (rama → commit → push → PR → **merge a `main`** → limpieza
de la rama) sin pedir confirmación manual para cada paso. Aun así:

- Cada cambio se evalúa primero **dónde encaja** (dónde se agrega o reescribe)
  y se aplica de forma **quirúrgica y aislada**, sin tocar lo que ya funciona.
- Se respetan SIEMPRE las validaciones de la sección siguiente antes de mergear.
- El merge se hace por **squash** para mantener `main` limpio.
- Los PR/merge se gestionan por la **API de GitHub** usando las credenciales ya
  guardadas (Git Credential Manager); no hay `gh` instalado en el equipo.
- GitHub tiene activo **"Automatically delete head branches"**: al mergear, la rama del PR
  se borra sola. Para el siguiente ajuste, volver a crearla desde `main`.
- En sesiones en la nube (Claude Code web) se trabaja en la rama asignada a la sesión y los
  PR/merge se hacen con `gh api` (REST). Desde ahí **no** se pueden borrar ramas ni cambiar la
  configuración del repositorio: esos pasos los hace el usuario en GitHub.

---

## Validaciones antes de dar por bueno un cambio

Antes de declarar terminado cualquier ajuste a `index.html`, verificar:

- [ ] **IDs únicos**: ningún `id="..."` nuevo duplica uno existente.
- [ ] **Etiquetas balanceadas**: `<div>`/`</div>`, `<button>`/`</button>`, `<script>`/`</script>`.
- [ ] **Sintaxis JS válida**: extraer el bloque `<script>` principal y pasar `node --check`
      (también el de `panel-admin.html` si se toca).
- [ ] **onclick → función real**: cada `onclick="fn(...)"` nuevo apunta a una función definida.
- [ ] **No se rompió otro módulo**: confirmar que los IDs/funciones de los demás prefijos siguen intactos.
- [ ] **Reset de formularios**: si se añaden campos, agregarlos a la función de limpieza del módulo.
- [ ] **Botones de guardar nuevos** pasan por `sinDobleToque`; **fechas nuevas** usan `fechaLocalISO()`.
- [ ] **Datos pintados** con `escHtml` (y `jsArg` en onclick); **texto a Sheets** con `celdaTexto`;
      **fetch** con `response.ok` revisado.
- [ ] **Prueba en navegador** cuando el cambio tiene comportamiento: Chromium headless
      (Playwright) con `gapi`/Drive simulados. La app está detrás del login: en la prueba,
      ocultar `#login-screen` y mostrar `#main-content`.

---

## Tono y estilo

- Comentarios y mensajes de UI en **español**.
- Mantener el esquema visual existente (variables CSS `--primary`, `--success`, `--danger`, etc.).
- No introducir dependencias externas nuevas sin confirmar.
