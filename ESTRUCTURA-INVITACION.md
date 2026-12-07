# Estructura de textos — Invitación de Francesca (Mis 15)

> Documento de referencia. NO es parte del sitio. No modifica estilos ni contenedores.
> Regla: al recibir datos nuevos, se reemplaza **solo el texto**, manteniendo etiquetas, clases,
> orden, saltos `<br>`, mayúsculas y el resto de la estructura idéntica.
> Última actualización: datos de Francesca aplicados.

---

## 0. Archivos del proyecto

| Archivo | Rol |
|---|---|
| `index.html` | Toda la estructura y textos visibles |
| `css/styles.css` | Estilos (NO TOCAR) |
| `css/normalize.css` | Reset (NO TOCAR) |
| `js/script.js` | Temporizador, playlist, regalos, confirmación, lightbox, swiper, AOS |
| `js/main.js` | Registro del service worker |
| `js/cache.js` | Recarga forzada de assets (versión `v3`) |
| `js/service-worker.js` | Cache offline |
| `assets/musica.mp3` | Canción de fondo |
| `assets/imagenes/...` | Header, fondo, estrella, dresscode, 10 fotos, 5 iconos |

---

## 1. `<head>` — metadatos (líneas 6-26)

- `og:title`: `Francesca - Mis XV Años `
- `og:description`: `¡La cuenta regresiva ha comenzado! Descubre los detalles y confirma tu asistencia.`
- `og:image`: `.../15Barbarita240126/assets/imagenes/miniatura.png`  ← sin actualizar (no hay dato)
- `og:url`: `.../15Barbarita240126/`  ← sin actualizar (no hay dato)
- `<title>`: `Francesca - Mis 15 Años`

---

## 2. Header + reproductor (33-71)

- Fondo: `assets/imagenes/header.webp`
- Texto fijo: `Toca play para reproducir la canción`
- Audio: `assets/musica.mp3` (sin cambios, no se proporcionó canción)

---

## 3. Frase principal (76-86)

`"Hay momentos que soñamos e imaginamos durante mucho tiempo, y hoy llegó uno de ellos. Quiero celebrar mis 15 años rodeada de las personas que forman parte de mi vida y compartir una noche llena de alegría, emociones y momentos inolvidables."`

---

## 4. Fecha del evento (89-106)

| Posición | Clase | Valor actual |
|---|---|---|
| Mes | `.section_fecha_mes` | `Enero` |
| Día | `.section_fecha_texto` (1º) | `SÁBADO` |
| Número | `.section_fecha_numero` | `9` |
| Año | `.section_fecha_texto` (2º) | `2027` |

> 09/01/2027 = sábado (verificado).

---

## 5. Temporizador (109-159)

- Título: `Faltan` · etiquetas `DÍAS` / `HORAS` / `MINUTOS`
- `js/script.js:106` → `new Date("january 09, 2027 20:30:00")`
  Formato: mes en inglés minúscula, día 2 dígitos, año, `HH:MM:SS`.

---

## 6. Fotos (162-202)

- Título: `Mis Fotos`
- 10 slides `uno.webp` … `diez.webp` ← **imágenes de plantilla, sin reemplazar** (no se enviaron fotos)

---

## 7. Misa (205-213) — OCULTA

- `style="display: none;"` en `<section class="contenedor donde">`.
- Contenido interno **sin modificar** (se conserva por si se reutiliza).

---

## 8. Fiesta (216-224) — VISIBLE

- Icono: `iconos/fiesta.webp`
- Título: `Golf Chascomús Country Club`
- Dirección: `Juan Manuel de Rosas 2250`
- Fecha/hora: `9 de Enero del 2027 <br> 20:30hs`
  (mismo patrón que Misa: fecha + `<br>` + hora en `.contenedor__hora`)
- Botón: `Ver ubicación` → `https://maps.app.goo.gl/yfjWiRUw1j793uKt6`

---

## 9. Itinerario — NO EXISTE BLOQUE

- No hay sección en el HTML → no se agregó nada.
- Si se pide más adelante: crear `<section class="contenedor">` con los 5 datos
  (ingreso de invitados, tu ingreso, cena, inicio del baile, fin de la fiesta)
  o dejarla con `style="display:none;"`.

---

## 10. Dresscode (227-241)

- Título: `DRESSCODE: <br>ELEGANTE SPORT`
- Subtítulo: `COLOR RESERVADO PARA LA QUINCEAÑERA: EVITAR EL PLATEADO`
- Se mantienen los 2 círculos (gris/plateado) porque representan el color a evitar.
- Botón: `Ver ejemplo` → lightbox con `assets/imagenes/dresscode.webp` (imagen de plantilla).

---

## 11. Playlist (243-256)

- Título: `¿QUÉ CANCION NO PUEDE FALTAR EN MI FIESTA?`
- Inputs: `tu nombre aqui` · `tu canción recomendada`
- Botón: `Enviar recomendación`
- Número usado (`js/script.js:169`): `542241460989`
  (el número 2 no tiene botón propio en la plantilla; no se agregó)
- Mensaje: `Hola! mi nombre es {nombre} y mi tema recomendado es {canción}`

---

## 12. Regalos (258-281)

- Título: `EL MEJOR REGALO ES TU PRESENCIA`
- Texto: `Quiero que sepas que tu presencia es lo más importante en mi fiesta y si deseas hacerme un presente, podés hacerlo por transferencia a mi cuenta... <br> ¡Tu cariño es el mejor regalo que puedo recibir!`
- Alias: `frannapoli.mp` · botón `Copiar Alias`
- CBU: bloque con `style="display: none;"` (dato no proporcionado); valor viejo conservado dentro.

---

## 13. Álbum (283-290) — NUEVA SECCIÓN

- Título: `ÁLBUM`
- Usuario: `@fran_napolii`
- Botón: `Ver Instagram` → `https://www.instagram.com/fran_napolii/?utm_source=ig_web_button_share_sheet`
- Álbum compartido: **no existe bloque** y no se envió link → no se agregó.

---

## 14. Confirmación (292-319)

- Título: `Por favor confirma tu presencia hasta el día 25 de Diciembre del 2026`
- Botones: `Si asistiré` · `No asistiré`
- Inputs: `Escribe tu nombre aquí...` · `Escribe tu DNI aquí...` (`#dniInput`, con `<br>` entre ambos)
- Restricción: `Celic@` · `Diabetic@` · `Hipertens@` · `Vegan@` · `Ninguna`
- Envío:
  - `Confirmar a Francesca` → `542241460989`
  - Botón secundario `#btnConfirmarAsistencia2` → `style="display: none;"`
- Mensaje: `Hola confirmo que {si asistiré|no asistiré}, mi nombre es {nombre}, mi DNI es {dni} y mi restriccion alimenticia es {restricción}`

> Pendiente: nombre del primer contacto ("Florencia" es de la plantilla).

---

## 15. Frase final (321-330) — NUEVA SECCIÓN

- Reutiliza el bloque `.frase` (misma estrella y tipografía del inicio).
- Texto: `Tu presencia hará que esta noche sea aún más especial. ¡Te espero para compartir juntos este momento tan esperado!`

---

## 16. Footer (336-373)

- `Página creada por Luno Digitales para los 15 años de Francesca . Todos los derechos reservados. Visítano en:`
- `www.luno.net.ar` · Instagram `lunodigitales` · Facebook `61581720891655`
- (sin datos nuevos: se conserva)

---

## 17. Pendientes / avisos

1. Fotos del carrusel y música: siguen siendo de la plantilla.
2. `og:image` y `og:url` siguen apuntando a Barbarita; `miniatura.png` no existe.
3. `cache.js` y `service-worker.js` usan rutas `estilos/` y `javascript/` (deberían ser `css/` y `js/`).
4. Nombre del contacto 1 de confirmación sin definir.
5. Playlist: segundo número sin botón donde aplicarse.
