# Rutina de Calistenia

Una app para seguir tu rutina de entrenamiento desde el celular. Lee tu planilla de Google Sheets (pegando el link o subiendo el Excel), te muestra **solo el día y la semana que te tocan**, con los videos, el RPE, las repes que hiciste y tus comentarios, y **pasa tu RPE a la planilla** cuando terminás el día.

Funciona dentro de **Claude** (claude.ai): cada persona publica su propia copia y sus datos quedan guardados en su cuenta.

## Qué hace

**La rutina**
- Cargás la rutina **pegando el link de tu planilla** o subiendo el Excel.
- Abre directo en el **primer día que no completaste**.
- En el celular, cada ejercicio se ve como una tarjeta: nombre, video, Reps / Series / Carga / tempo y aclaraciones, con el **botón del RPE en la esquina** y las flechas ▲▼ para reordenar.
- En la compu o la tablet se ve como tabla, por bloques (Super Serie A, B, C…).
- Podés **editar la rutina** tocando cualquier dato, agregar, quitar o mover ejercicios. Si cambiás Reps, Series o Carga, las semanas siguientes siguen la progresión (con "Deshacer").

**El RPE**
- Tocás el botón del RPE y se abre un panel, siempre en el mismo lugar, con los valores de la planilla: 5, 6, 7, 7,5, 8, 8,5, 9, 9,5, 10, "No llegué con las repes" y "No llegué con el tiempo". La pantalla no se mueve.
- También anotás las **repes que hiciste** y un **comentario** por día.

**Marcar el día completo**
- Al tocar **✓ Marcar día completo**, si falta RPE te deja ponerle "No llegué con el tiempo", terminar igual o volver a cargarlo.
- Salen **fuegos artificiales** 🎆. El último día de la última semana sale uno grande que escribe **¡FELICIDADES!** y después el **resumen del mes**.
- **Tu progreso se pasa solo a la planilla**, sin confirmar, con un aviso abajo ("Pasando tu progreso a la planilla…"). Si falla (sin señal, por ejemplo), queda **pendiente** y se reintenta solo al volver a abrir la app.

**Para ubicarte**
- Una barra abajo te dice **en qué sesión estás y cuántas te faltan**; tocándola ves el mapa del mes, saltás a cualquier sesión y abrís el **resumen del mes** (días completos, RPE de cada ejercicio por semana, promedio y si subió o bajó).
- Al bajar, queda una barra fina arriba con el día, la semana y el porcentaje.
- Te avisa qué RPE te quedaron sin cargar en días anteriores.
- En la última semana te recuerda **escribir en la pizarra** para cuándo necesitás la rutina nueva.

**Para ver mejor**
- Botones **A− / A+** para agrandar todo (hasta 160%) sin tener que deslizar hacia los costados. El tamaño queda guardado en tu cuenta.

## Cómo instalarla en tu Claude

### 1. Descargá el archivo

Descargá [`rutina.html`](rutina.html): abrilo y tocá el botón de descarga (**Download raw file**, la flecha hacia abajo arriba a la derecha).

### 2. Pedile a Claude que la publique

1. Entrá a [claude.ai](https://claude.ai) (en la web o en la app).
2. Abrí un chat nuevo y **adjuntá el archivo `rutina.html`**.
3. Pegá este mensaje:

> Publicá este archivo como artifact, sin cambiar el código, declarando las capacidades `db`, `user` y `mcp` con el servidor "Google Sheets" y las herramientas `get_spreadsheet` y `update_values`. Después pasame el link.

4. Claude te va a dar un link. Esa es tu app.

### 3. Cargá tu rutina

**Opción A: con el link (recomendada)**

1. Conectá **Google Sheets** en Claude, una sola vez: en claude.ai → Configuración → Conectores → Google Sheets → Conectar. Usá la cuenta de Google que puede ver tu planilla (y editarla, si querés que el RPE se pase solo).
2. En Google Sheets, copiá el link de tu planilla (**Compartir → Copiar vínculo**, o la dirección de la barra del navegador).
3. En tu app, pegalo en el recuadro y tocá **Cargar desde el link**. La primera vez, Claude te pide permiso para que la app use Google Sheets: aceptalo.
4. Elegí el mes y tocá **Usar esta rutina**.

**Opción B: con el Excel**

1. Descargá tu planilla como Excel:
   - **En la compu:** Archivo → Descargar → Microsoft Excel (.xlsx).
   - **En el celular:** los tres puntos ⋮ → Compartir y exportar → Guardar como Excel.
2. En tu app, tocá **Elegir archivo .xlsx**, subí el Excel y elegí el mes.

Para cargar otro mes u otra planilla, tocá **Cambiar rutina** (arriba, debajo del cartel del día).

### 4. Tenerla a un toque en el celular

En Safari (iPhone) o Chrome (Android), abrí el link de tu app → **Compartir** → **Agregar a pantalla de inicio**.

## Cómo actualizarla cuando salga una versión nueva

1. Descargá el `rutina.html` nuevo de este repositorio.
2. En claude.ai, adjuntalo y pegá:

> Publicá este archivo en mi artifact existente [pegá acá el link de tu app], sin cambiar el código, declarando las capacidades `db`, `user` y `mcp` con el servidor "Google Sheets" y las herramientas `get_spreadsheet` y `update_values`.

**Importante:** publicala **en el mismo link**. Si Claude crea una app nueva, no vas a ver lo que ya tenías cargado.

## Qué tiene que tener tu planilla

La app está hecha para planillas con este formato:

- Una celda que dice **EJERCICIOS** por cada día, con **DIA 1**, **DIA 2**… arriba.
- A la derecha, por cada semana, las columnas **Reps, Series, Carga, tempo, RPE, Aclaraciones**.
- Filas **SUPER SERIE A / B / C** que agrupan los ejercicios.

Si tu planilla tiene otro formato, la app te va a avisar que no encontró ninguna rutina.

## Preguntas frecuentes

**¿Dónde se guardan mis datos?**
En tu cuenta de Claude, dentro de tu propia copia de la app. Nadie más los ve. Si tu cuenta no permite guardar datos en las páginas publicadas, la app los guarda en el navegador de tu teléfono: siguen funcionando, pero no se sincronizan entre dispositivos y se pierden si borrás los datos del navegador.

**¿Funciona con una cuenta gratis de Claude?**
No está probado. Si te funciona (o no), contalo en [Sugerencias](https://github.com/luciano494494/rutina-calistenia/issues/new).

**¿La app cambia mi planilla de Google Sheets?**
Solo escribe el **RPE**: cuando marcás un día como completo (automático) o con el botón **Pasar mi progreso a la planilla** (te muestra antes qué va a escribir). Escribe los valores igual que la lista desplegable de la planilla, para que no queden en rojo, y corrige los que estén mal escritos. Nunca borra nada. Los cambios que hacés en la tabla (nombres, reps, ejercicios agregados) quedan solo en la app. Para esto la rutina tiene que estar cargada con el link y la cuenta de Google conectada tiene que poder editar la planilla. Si la cargaste con el Excel, la app solo lee.

**Si vuelvo a cargar la rutina o toco "Actualizar desde la planilla", ¿pierdo algo?**
Antes de actualizar, la app te muestra qué está distinto entre la app y la planilla y te pregunta. Al actualizar, la rutina queda como en la planilla, así que se pierden las ediciones que hiciste en la tabla. Tus RPE, repes hechas y comentarios se mantienen y quedan **atados al nombre del ejercicio**: si el entrenador agrega o mueve ejercicios, cada dato sigue en su ejercicio. Si un ejercicio desaparece de la planilla, sus datos quedan guardados aparte (no se borran).

**El link no me funciona.**
Revisá que Google Sheets esté conectado en tu Claude, con una cuenta que pueda ver la planilla. Si no, usá la opción del Excel.

## Sugerencias y problemas

Abrí un issue en [github.com/luciano494494/rutina-calistenia/issues](https://github.com/luciano494494/rutina-calistenia/issues/new) (necesitás una cuenta de GitHub, es gratis).
