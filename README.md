# expedientes-juridicos

App de gestión de expedientes de la Dirección General de Asuntos Jurídicos. Es un único `index.html` (HTML + CSS + JS vanilla, sin build) que lee y escribe en Google Sheets a través de un Web App de Google Apps Script (`SCRIPT_URL`).

## Hojas que usa el backend

| Hoja | Uso |
|---|---|
| `expedientes` | registro principal (expte., iniciador, ingreso, reparto, resp. asig, tema, salio) |
| `agentes` | lista de agentes (columnas: `nombre`, `cumple_mes`, `cumple_dia` — mes y dia de cumpleaños en columnas numericas separadas, **no** una sola columna de fecha: Sheets reconoce texto tipo "05-03" como fecha y lo reinterpreta segun el idioma de la planilla, invirtiendo dia y mes. **Ademas** estas columnas se guardan como texto (string), no como numero: si la celda tiene formato Fecha, un numero como `5` se coerce al serial de fecha `1900-01-04` y se pierde el mes; guardar `"5"` evita esa coercion y "cura" el formato. La lectura ademas ignora valores fuera de rango (1-12 / 1-31) por si quedo algun valor corrupto de antes; y `clave_hash` — hash SHA-256 de la contraseña de cada agente para "Mi Panel", ver abajo) |
| `programas` | pares programa/expediente para la pestaña Programas. También guarda, en la fila placeholder de cada programa (`expte` vacío), la columna `palabras_clave` (separadas por coma): si el tema de un expediente nuevo menciona alguna, se asigna solo a ese programa. Requiere agregar la columna `palabras_clave` a la hoja. |
| `licencias` | licencias por agente (agente, tipo, desde, hasta, obs) |
| `dictamenes` | búsqueda de PDFs en Drive por número de expediente (solo GET) |
| `inventario` | bienes de la oficina (columnas: `bien`, `categoria`, `cantidad`, `estado`, `ubicacion`, `obs`) |
| `pedidos` | pedidos de insumos (columnas: `fecha`, `insumo`, `cantidad`, `solicitante`, `estado`, `obs`) |
| `normativas` | **no es una hoja de Sheets**: `hoja=normativas` en el GET devuelve, del lado del Apps Script, el listado de archivos de una carpeta de Drive con una subcarpeta por categoría (`Programas`, `Contrataciones`, `Dictámenes Fiscalía`, `Legal y Técnica`). Solo lectura (igual que `dictamenes`): subir/editar/borrar un archivo se hace directo en Drive, no desde la app. |

> **Para activar la pestaña Inventario**: crear en la planilla dos hojas nuevas llamadas exactamente `inventario` y `pedidos`, con los encabezados de la tabla de arriba en la fila 1 (en minúsculas). El Apps Script debe soportar las acciones `agregar`, `editar` y `eliminar` de forma genérica por nombre de hoja (igual que con las hojas existentes).

> **Para activar la pestaña Normativas**: en Drive, crear una carpeta contenedora y adentro 4 subcarpetas con el nombre **exacto** de cada categoría: `Programas`, `Contrataciones`, `Dictámenes Fiscalía`, `Legal y Técnica`. Los archivos que se suban a cada subcarpeta aparecen automáticamente en esa sub-pestaña de la app (nombre del archivo, fecha de última modificación y link para abrirlo) — no hace falta ni hoja de cálculo ni cargar nada desde la app. Hay que agregar al `doGet` del Apps Script el manejo de `hoja === 'normativas'` (mismo patrón que ya usa `dictamenes` para leer una carpeta de Drive), con el ID de la carpeta contenedora en una constante nueva (`CARPETA_NORMATIVAS`).

### Botón "🔄 Refrescar ubicación" (Registro)

Revisa los expedientes "en la Dirección" contra el portal de expedientes de la provincia y evita tener que anotar en un papel y después cargar a mano si alguno ya salió. La **búsqueda general** del portal (`https://apps2.entrerios.gov.ar/consulta/expedientes/`, por DNI/asunto/fecha) tiene un reCAPTCHA real y esa no se automatiza. Pero la **vista directa por número** (`#/ver?nro=...`, la misma que usa el botón 🔗 "Consultar en el portal" de la tabla) no pasa por esa búsqueda ni pide captcha, y la API que usa esa vista (`expedientes-api/detalle/{numero}?intranet=false`) tampoco: alcanza con conocer el número de expediente.

- **"🤖 Revisar automáticamente"**: el Apps Script consulta esa API por cada expediente en la Dirección (acción `ubicacion`, ver más abajo) y lee el `ente_destino` del movimiento más reciente. Si sigue conteniendo "asuntos jurídicos" no hace nada; si no, deja el expediente marcado con el destino y la fecha detectados, con la fecha de salida ya precargada — listo para "Guardar" (uno por uno o todos juntos con "✅ Aplicar los N cambios detectados"). Nunca escribe nada sin que alguien lo confirme. Los que no se pudieron consultar (portal caído, expediente no encontrado) quedan pendientes con un aviso, sin bloquear el resto.
- **"🔗 Abrir portal"** (por expediente): para revisar a mano un caso puntual, sin esperar a la revisión automática.
- **"✅ Sigue en Jurídicos"** / **"📤 Ya salió"**: las mismas acciones manuales de siempre, por si se prefiere no usar la revisión automática.

**Requiere agregar al `doGet` del Apps Script** el manejo de `hoja === 'ubicacion'` (mismo patrón que ya usa `dictamenes`/`normativas` para pegarse a un servicio externo), con una llamada a `UrlFetchApp.fetch` hacia la API pública del portal. Sin ese agregado, "Revisar automáticamente" simplemente no encuentra nada y todo queda para revisión manual con "🔗 Abrir portal" — no rompe nada. El Apps Script devuelve el JSON del portal tal cual, más dos campos calculados (`enteDestino` y `fecha`, del movimiento más reciente), así que para agregar funciones que usen otros datos del expediente no hace falta volver a tocar el backend.

> ⚠️ El `UrlFetchApp` necesita un permiso que el script no tenía (`script.external_request`). Google lo pide una sola vez: hay que correr a mano, desde el editor, cualquier función que llame a `UrlFetchApp` y aceptar la autorización. Correr `doGet` no sirve: falla antes de llegar a esa línea y nunca dispara el pedido de permiso.

### Botón "🧹 Refrescar carga" (Registro)

Mantenimiento de los expedientes **ya cargados**, en tres pasos. Nada se escribe sin confirmación explícita, y los botones de aplicar están bloqueados hasta descargar el backup.

1. **Copia de seguridad**: descarga un CSV con la hoja `expedientes` tal cual está (todas las columnas, más `_fila` para poder ubicar cada registro). Es el punto de retorno si algo sale mal.
2. **Unificar iniciadores**: agrupa los iniciadores con la misma lógica que el gráfico de organismos (`normalizarOrganismo` + `claveComparacionOrganismo`, que ya ignoran mayúsculas, acentos, abreviaturas, conectores y plurales). Por cada organismo escrito de varias formas ("Direc. Comedores" / "Direccion de Comedores" / "Dir Comedores"…) se elige cuál queda. **El canónico siempre es una de las formas que ya están cargadas** — por defecto la más usada, cambiable con un desplegable por grupo; nunca se inventa un nombre nuevo. Cada grupo se puede excluir.
3. **Corroborar número y traer el tema**: consulta cada expediente en el portal con la acción `ubicacion`. Si el portal no lo reconoce, o devuelve un número distinto del cargado, queda listado como "sin confirmar" **sin modificarse** (se revisa a mano). Si lo reconoce, propone escribir en `tema` el **`asunto` de la carátula, tal cual** (sólo se normalizan los espacios): no es un resumen redactado ni generado, es el texto oficial del expediente. Por defecto sólo completa los temas vacíos; una casilla permite además reemplazar los ya cargados. El alcance se elige entre "sólo los que están en la Dirección" y "todos".

> ⚠️ **El tema cargado a mano suele valer más que la carátula.** La localidad de destino del subsidio no figura en el `asunto` del portal: se anota a mano en el tema (por ejemplo `… - Gualeguaychú`), y de ahí salen el mapa y buena parte de la detección de programas. Por eso, antes de proponer un reemplazo, se compara qué detecta `detectarProgramaYDepto()` en el tema actual y en el asunto nuevo: si el reemplazo haría perder la localidad o el programa, ese expediente **se aparta en una lista propia y no se toca** con el botón normal. Tiene su propio botón ("Reemplazarlos igual") con una advertencia explícita. Sobre los datos reales, esto protege 498 de 1816 temas.

Las consultas al portal van de a 8 en paralelo (`PORTAL_CONCURRENCIA`) y las escrituras de a 3 (`CARGA_CONCURRENCIA`, con la acción `editar` de siempre, mandando sólo la columna que cambia), con progreso a la vista. Requiere la acción `ubicacion` en el Apps Script (ver arriba) para el paso 3; los pasos 1 y 2 funcionan sin backend nuevo.

> **Por qué 5 para leer y 3 para escribir.** Medido contra el backend real: 6 consultas al portal tardan 12,5 s de a una, 3,7 s de a 3 y 2,2 s de a 6 — escala casi lineal, y con 8 simultáneas las 12 respuestas volvieron completas y sin errores. Leer no tiene riesgo de pisarse, así que conviene el paralelismo; escribir en la planilla sí, y ahí se mantiene 3. Con 5, revisar 128 expedientes pasa de ~4,5 minutos a ~55 segundos.
>
> Con 8 el portal se saturó en uso real y la revisión quedó **congelada a mitad de camino**: no por el paralelismo en sí, sino porque las consultas no tenían tope de tiempo y un pedido que no vuelve deja ese hilo esperando para siempre. Por eso cada consulta tiene ahora `PORTAL_TIMEOUT_MS` (20 s) con un reintento: el expediente problemático queda marcado como "sin verificar" y la revisión sigue. Volver a correrla reintenta sólo los que quedaron pendientes.

### Autocompletar el alta con el número de expediente (Registro → Nuevo expediente)

Al cargar el número en "Nuevo expediente" (y salir del campo, o con el botón 🔍), la app consulta el portal con la misma acción `ubicacion` y completa:

| Campo | De dónde sale |
|---|---|
| Iniciador | primer organismo de `involucrados`, en formato título |
| Tema | el `asunto` oficial, tal cual (en mayúsculas, para recortarlo a mano si hace falta) |
| Fecha de ingreso | la **fecha de recepción** (`fecha_rec`) del pase que mandó el expediente a Asuntos Jurídicos — no la fecha del pase ni la de inicio del expediente, porque el ingreso es cuando entró realmente a la Dirección. Si el expediente entró **más de una vez** a Jurídicos (vuelve a la Dirección tiempo después), se toma la entrada más reciente, que es la que corresponde al alta que se está cargando |

Si el expediente todavía no tiene pase a Jurídicos, avisa y deja la fecha de ingreso para cargar a mano. Completando el tema automáticamente, además, la asignación por palabras clave a Programas funciona mejor (tiene el texto completo del asunto para buscar). En el modo automático sólo completa los campos vacíos, para no pisar lo ya escrito; el botón 🔍 sí sobrescribe.

### Pestaña "Mi Panel" (rendimiento por agente)

Control personal de expedientes de cada agente: elige su nombre en un selector (sin contraseña, para acceso rápido; la elección se recuerda en `localStorage` bajo la clave `panel-agente`). Es una vista enfocada en gestionar los expedientes propios, sin gamificación ni analítica:

- Encabezado con su nombre y estado (total, en la Dirección, resueltos).
- Métricas de control: mis expedientes, en la Dirección, resueltos y cuántos llevan +90 días sin resolver.
- Lista de sus expedientes con **buscador** (número, tema o iniciador) y filtros (Todos / En la Dirección / Resueltos), con acciones de consulta en el portal y ver dictámenes.
- **Vencimiento para dictaminar (opcional)**: no se calcula automáticamente. Cada agente puede cargar, si quiere, una fecha de vencimiento en cualquiera de sus expedientes en la Dirección (un selector de fecha al lado del expediente); a partir de ahí se muestran los días hábiles restantes (chip verde / ámbar "por vencer" / rojo "vencido"), excluyendo fines de semana y feriados nacionales + provinciales de Entre Ríos (usa el mismo `esFeriado()` que el módulo de Licencias). Un expediente sin vencimiento cargado no cuenta en las métricas "Dictamen por vencer" (≤5 días hábiles) ni "Dictamen vencido". Se guarda en la columna `vencimiento` de la hoja `expedientes`.

**Requiere agregar la columna `vencimiento`** a la hoja `expedientes` (el Apps Script ya soporta `editar` escribiendo solo las columnas enviadas, igual que con `cumple_mes`/`cumple_dia`). El resto de "Mi Panel" no requiere hojas ni cambios en el backend (salvo la contraseña, ver abajo): se calcula en el navegador a partir de los datos ya cargados de `expedientes` y `agentes`.

### Contraseña por agente y rol Director

- Cada agente puede tener una **contraseña propia** para ver su panel. Se la puede fijar/cambiar/quitar **el mismo agente** desde "Mi Panel" (botón "Fijar mi contraseña" / "Cambiar mi contraseña" una vez que ya está viendo su panel desbloqueado), o el **Director** desde la gestión de agentes (ver abajo, botón "Asignar/Cambiar clave" en cada fila). Se guarda como **hash SHA-256** en la columna `clave_hash` de la hoja `agentes` (nunca en texto plano).
- **El Director es `Alonso`** (constante `DIRECTOR` en el código). Se autentica con la **clave maestra** (`CLAVE_HASH`) y con eso accede a **todas las pestañas y a todos los paneles** de los agentes, sin necesidad de la contraseña individual de cada uno.
- En "Mi Panel", al elegir un agente con contraseña asignada se pide la clave; una vez validada, queda desbloqueado por esa sesión (`sessionStorage`). Un agente **sin** `clave_hash` tiene el panel abierto (útil para la carga inicial: el Director va asignando las contraseñas).
- **La pestaña "Agentes" ya no aparece en la barra de pestañas.** Solo el Director puede llegar a ella: en "Mi Panel" hay un botón "🔒 Acceso Director" que pide la clave maestra; al ingresarla correctamente se despliega directo la gestión de agentes (gráficos, carga de trabajo, tiempos de resolución, alta/edición de agentes y cumpleaños). Una vez desbloqueada la sesión, ese mismo botón cambia a "🔒 Gestión de agentes" para volver a entrar sin pedir la clave de nuevo; desde ahí hay un botón "← Volver a Mi Panel" para salir.
- **Requisito de backend**: agregar la columna `clave_hash` a la hoja `agentes`. El Apps Script debe permitir `editar` esa hoja escribiendo solo las columnas enviadas (igual que ya hace con `cumple_mes`/`cumple_dia`).

> ⚠️ **Alcance de seguridad**: esta protección es del lado del cliente (un "candado blando"). Sirve para separar vistas entre agentes, pero alguien con conocimientos técnicos podría eludirla desde el navegador. Los hashes son SHA-256 **sin sal**, así que conviene usar contraseñas no triviales. Para una protección real, la validación debe hacerse en el Apps Script (ver la sección de seguridad del backend más abajo).

## ⚠️ Seguridad del backend (pendiente — requiere cambios en el Apps Script)

El frontend ya escapa todo el HTML que renderiza (mitiga XSS), pero **la protección real tiene que estar en el Apps Script**, porque cualquiera que conozca `SCRIPT_URL` puede llamarlo directo con `fetch`/`curl`, sin pasar por esta página. Hoy ese endpoint permite leer, editar y **borrar** expedientes sin autenticación.

Recomendaciones, de más simple a más robusta:

### 1. Restringir el despliegue del Web App
En el editor de Apps Script → **Implementar → Administrar implementaciones**:
- **Ejecutar como**: vos (el dueño de la planilla).
- **Quién tiene acceso**: idealmente *"Cualquier usuario con cuenta de Google"* o usuarios del dominio, en vez de *"Cualquier usuario"*. Ojo: esto rompe el `fetch` anónimo desde la página; ver opción 3.

### 2. Validar en el servidor (mínimo indispensable)
Aunque se mantenga acceso anónimo, el `doPost` debería validar entrada y limitar acciones. Ejemplo:

```js
var HOJAS_PERMITIDAS = ['expedientes', 'agentes', 'programas', 'licencias'];
var ACCIONES = ['agregar', 'editar', 'eliminar'];

function doPost(e) {
  var body = JSON.parse(e.postData.contents);
  if (HOJAS_PERMITIDAS.indexOf(body.hoja) < 0) return error_('hoja invalida');
  if (ACCIONES.indexOf(body.accion) < 0) return error_('accion invalida');
  // Registrar auditoría: quién/cuándo/qué en una hoja "log"
  registrarLog_(body);
  // ... resto de la lógica
}
```

Además:
- **Auditoría**: agregar una hoja `log` donde cada mutación registre fecha, acción, hoja y datos. Con eso un borrado malicioso o accidental deja rastro.
- **Soft-delete**: en vez de `deleteRow`, marcar la fila con una columna `eliminado` y filtrarla en el GET. Permite recuperar datos.
- **Backups**: activar el historial de versiones de la planilla no alcanza; conviene un trigger diario que copie la planilla (`SpreadsheetApp.getActiveSpreadsheet().copy(...)`).

### 3. Opción más robusta: servir la página desde el propio Apps Script
En lugar de hostear `index.html` en GitHub Pages, servirlo con `HtmlService` desde el mismo proyecto de Apps Script y desplegar con acceso *"Cualquier usuario con cuenta de Google"* (o del dominio). Así:
- El acceso queda protegido por la sesión de Google (sin contraseñas propias).
- `Session.getActiveUser().getEmail()` permite autorizar por lista de emails y registrar quién hizo cada cambio.
- Se elimina el problema de tener la URL del endpoint pública en un repo.

> Nota: poner un "token secreto" en este HTML **no sirve** como protección, porque el repo y la página son públicos — cualquier token del lado del cliente es visible.

## Velocidad: dónde se va el tiempo

Medido sobre el sitio publicado, con ~1900 expedientes: **el navegador no es el cuello de botella** (`renderTabla()` tarda ~12 ms y cambiar de pestaña ~140 ms). Casi todo el tiempo son los pedidos al Apps Script: **cada uno cuesta ~2 segundos**, y eso no depende del tamaño de la respuesta (la hoja `agentes` son 918 bytes y tarda igual que los 590 KB de `expedientes`). Google agrega además un redirect a `googleusercontent.com`, o sea dos viajes por pedido.

Por eso las optimizaciones que importan son las que **evitan pedidos**, no las que achican datos:

- **Caché local (`localStorage`, clave `cache-datos-v1`)**: la última respuesta de las tres hojas se guarda y, al abrir la app, se pinta la tabla al instante con eso mientras se piden los datos frescos en segundo plano. Mientras tanto se ve un `🔄 actualizando…` junto a los filtros. Primera carga ~2700 ms; las siguientes, **~170 ms** hasta ver la tabla. La caché se descarta si tiene más de 12 horas.
- **Editar un expediente ya no recarga nada**: se actualiza en memoria, porque ya se sabe exactamente qué cambió (antes: escritura + recarga completa de las tres hojas). Las fechas se guardan en memoria como las devuelve el `<input>` (`AAAA-MM-DD`), que es lo que `fmt()` y `toInput()` saben leer; guardar ahí el formato `DD/MM/AAAA` que va a la planilla las rompería (`new Date("11/06/2026")` se lee como mes/día).
- **Al dar de alta** sí hay que releer (el número de fila lo asigna la planilla), pero se hace en segundo plano y sin dejar la tabla en blanco: el modal se cierra enseguida.

> ⚠️ Como ahora puede entrar un refresco **mientras hay un modal abierto**, el índice del array deja de ser una referencia confiable: `abrirModal()` guarda el `_fila` en `editFila` y `guardar()` ubica el expediente por ese número, no por posición. `eliminar()` fija el `_fila` antes de esperar la confirmación, por lo mismo. Sin eso se podría escribir sobre el expediente equivocado.

## Desarrollo local

Es un archivo estático; basta servirlo con cualquier server local:

```sh
npx http-server . -p 8123
```

Los datos vienen del Apps Script real, así que cuidado con las acciones de escritura al probar.
