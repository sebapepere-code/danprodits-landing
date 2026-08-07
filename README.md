# Landing Page — danprodits

Landing de página única para el servicio de **estrategia de contenido + guionización + edición
de video de alta retención** (Fórmula NOEC), dirigido a coaches, consultores y dueños de marca
personal.

**Objetivo de conversión:** que el visitante agende una *Llamada Estratégica*.

> **Estado:** esta web es una **propuesta comercial**. danprodits todavía no es cliente: la página
> se le envía para intentar cerrarlo. Los puntos de "Pendientes" de más abajo no bloquean el envío
> de la propuesta; quedan documentados para cuando el proyecto se confirme.

## Cómo verla

Es HTML estático, sin build ni dependencias. Se puede abrir `index.html` directamente, o servirla:

```bash
npx serve danprodits-landing -l 4321
```

## Estructura

```
index.html                       Todo el sitio (HTML + CSS + JS en un archivo)
assets/
  favicon.png                    Marca creada para el proyecto (no había logo)
  vsl/portada-vsl.png            Portada del VSL (hero)
  casos/<cuenta>/
    reel.mp4                     Reel destacado (se reproduce en loop)
    poster.jpg                   Fallback mientras carga (extraído con ffmpeg al 30%)
    perfil.jpg                   Foto de perfil del overlay
  testimonios/
    <cuenta>.mp4                 Testimonio en video
    <cuenta>-poster.jpg          Fallback
  elementos/                     6 gráficos decorativos, uso estático a baja opacidad
```

Las rutas están fijas: **reemplazar un archivo en `assets/` no requiere tocar código.**

## Secciones

1. **Hero (VSL)** — H1 + reproductor + CTAs
2. **Marquee divisor** — dos cintas cruzadas en "X"
3. **Casos de Éxito** — 3 Reels con overlay de cuenta y flecha a Instagram
4. **Testimonios** — 3 videos, se reproduce uno a la vez
5. **Proceso de Trabajo** — 3 pasos
6. **Preguntas Frecuentes** — acordeón
7. **CTA Final** — calendario simulado (`#agenda`)

**Todos los CTA del sitio** (header, hero, footer del calendario) llevan a `#agenda`.

## Datos reales cableados

| Cuenta | Link | Seguidores |
|---|---|---|
| @andresguevarai | https://www.instagram.com/andresguevarai/ | 1.474 |
| @intezia_ | https://www.instagram.com/intezia_/ | 15,6 mil |
| @jeaniovino | https://www.instagram.com/jeaniovino/ | 65 mil |

> ⚠️ El handle real de intezia lleva **guion bajo al final** (`intezia_`), distinto del nombre de
> la carpeta (`intezia`). El link del sitio usa el handle real.

---

## ⚠️ Pendientes antes de publicar

### 1. Video del VSL
La carpeta original solo traía la **imagen** de portada, no el video. Por eso el hero muestra un
**reproductor simulado**: portada + ícono de play decorativo (no es clicleable, para no dejar un
botón que no hace nada). Cuando exista el video, reemplazar el bloque `.vsl__media` por:

```html
<video src="assets/vsl/vsl.mp4" poster="assets/vsl/portada-vsl.png" controls playsinline></video>
```

y borrar `.vsl__play` y `.vsl__bar` (la barra de progreso también es decorativa).

### 2. Calendario no funcional
La Sección 6 es una **vista previa visual**, tal como se pidió. Deja elegir día y horario, pero
al confirmar solo muestra un mensaje de demo. Lo dice explícitamente al pie de la tarjeta.
Cuando haya agenda real (Calendly u otra), hay dos caminos: incrustar el widget en `.cal`, o
apuntar todos los CTA al link externo (buscar `#agenda` en `index.html`).

### 3. Marca y logo
**No había logo**, así que se creó: un wordmark `danprodits` (Inter 900, con la `i` en rojo) y
una marca de reproducción en rojo (`assets/favicon.png`, generada para este proyecto). Si aparece
un logo oficial, reemplazar `assets/favicon.png` y revisar `.brand` en el CSS.

### 4. Copy propio (a confirmar)
Todo el copy de las secciones es **literal del brief**. Lo que redacté yo y conviene revisar:
- La línea bajo los CTA: «Sin compromiso · 30 minutos · Cupos limitados por mes» — **confirmar
  que sea cierto** antes de publicar.
- Las bajadas de las secciones 2 y 3.

El H1 del brief se repartió en dos piezas para que el titular entre en **2 renglones** también
en móvil: el titular es «Transforma tu Marca Personal en un Imán de Clientes» y el paréntesis
pasó a subtítulo («Sin perder horas editando.»). No se perdió nada del copy original.

**No se inventaron citas de testimonios.** Las tarjetas muestran solo el video, el handle y una
etiqueta neutra: poner palabras en boca de personas reales sería falsear una reseña.

### 5. Seguidores hardcodeados
Las cifras están escritas en el HTML (buscar `case__followers`). Hay que actualizarlas a mano
cuando cambien.

---

## Nota sobre los assets recibidos

Los archivos de `Testimonios/` estaban inicialmente **duplicados** en las carpetas
`Casos de éxito/*/video/` — es decir, los Reels y los testimonios eran el mismo archivo para
andresguevarai e intezia. Se detectó comparando checksums (md5) y se corrigió reemplazando los
Reels por los correctos. Hoy los 6 videos son distintos: **verificado, 0 duplicados**.

## Decisiones de diseño

**Tokens derivados de la portada del VSL** (negro profundo + rojo puro + tipografía ultra pesada)
y del rojo de marca `#E11D2E` del brief.

- **Color:** se evita el `#000` puro (`--bg:#08080A`) por el banding y el *smear* en pantallas
  OLED. El rojo de marca sobre negro da 4.21:1, **insuficiente para texto pequeño**, así que hay
  un token aparte `--red-text:#F5384A` (5.29:1) para el texto rojo; `--red` queda solo para
  rellenos con texto blanco encima (4.76:1).
- **Tipografía:** Inter 800/900 para titulares (eco de la portada) + Anton para el Marquee.
- **Una sola escala** de radios y de sombras, reutilizada en tarjetas, videos y paneles.
- **Sin etiquetas tipo "eyebrow"** sobre los títulos: se quitaron a propósito porque son un
  patrón muy asociado a webs generadas con IA.
- **Decoración estática:** los 6 gráficos de `elementos/` se usan como acentos laterales a baja
  opacidad (0.07–0.14), tinte rojo/negro. **Sin animaciones de flotación.** En móvil se ocultan
  los más grandes; la torre se sube a 0.28 de opacidad porque, siendo casi negra sobre fondo
  negro, a 0.1 era invisible en pantallas chicas.
- **Titular del hero:** el salto de línea va forzado con `<br>`. Dejarlo al balanceo automático
  era inestable — cambiaba de 2 a 3 renglones entre 375 y 390px.
- **Botones:** `white-space:nowrap` para que «Agendar Llamada Estratégica» nunca se parta. El del
  header se acorta por pasos («Agendar Llamada» ≤640px, «Agendar» ≤359px) porque no cabe junto al
  wordmark; el `aria-label` mantiene la frase completa para lectores de pantalla.
- **Marquee:** el loop es perfecto porque cada cinta contiene **dos grupos idénticos** y se anima
  `transform:translateX(-50%)` (nunca `left`/`margin`, que causarían layout shift y jank).
  Verificado: los dos grupos miden exactamente lo mismo (2159/2159 y 1571/1571 px).
- **Videos:** los Reels arrancan solo cuando entran en pantalla (IntersectionObserver) y se pausan
  al salir, con `preload="none"` — así la página no descarga 20 MB de golpe.
- **Movimiento:** solo reveal al scroll y hover. Respeta `prefers-reduced-motion` (el Marquee se
  detiene).

## Verificado

Medido programáticamente con Chrome headless por CDP (`Emulation.setDeviceMetricsOverride`, que
sí respeta anchos <500px; `--window-size` **no**).

- Contraste **AA: 118/118** en 320 / 375 / 768 / 1024 / 1440px.
- El titular del hero entra en **exactamente 2 renglones** en los 5 anchos.
- **Sin scroll horizontal** en ningún ancho (incluso tras recorrer toda la página).
- Objetivos táctiles **≥44px**: 0 elementos por debajo.
- Sin imágenes rotas ni errores de consola.
- Los 3 Reels cargan y reproducen en loop, muted, al entrar en pantalla.
- Testimonios: **solo uno suena a la vez** (verificado pulsando play en cadena).
- FAQ abre y cierra; `aria-expanded` correcto.
- Calendario: renderiza el mes real, deshabilita pasados y fines de semana, preselecciona el
  próximo día hábil.
- Reveals: **0 elementos quedan invisibles** tras recorrer la página (doble IntersectionObserver
  + respaldos en `load`, `scroll`, `resize`, `fonts.ready` y `visibilitychange`).
- En móvil (375×812) los CTA del hero quedan **completos sobre el pliegue**.
