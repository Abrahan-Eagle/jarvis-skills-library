---
name: ios-design-ops
description: "Proceso para UI con aspecto nativo iPhone: chrome, revisión HIG, presentación modal, patrones, Liquid Glass (si el brief lo pide), motion, tokens DESIGN.md y traducción a Flutter. Usar cuando pidan estilo iPhone, que se vea nativo en iOS, auditar una pantalla contra la HIG, Dynamic Island, sheets, onboarding iOS, glass o un DESIGN.md para iOS."
license: UNLICENSED
metadata:
  author: JARVIS Global
  version: "1.7"
  scope: [global]
  category: mobile
  auto_invoke:
    - "Estilo iPhone o UI nativa iOS"
    - "HIG / Dynamic Island / tab bar iOS"
    - "Motion fluido Apple / sheets con inercia"
    - "Review o auditoría de pantalla estilo iPhone"
    - "DESIGN.md o tokens iOS a Flutter"
  triggers: iPhone, iOS HIG, nativo iOS, Cupertino, Dynamic Island, SF Symbols, tab bar iOS, spring iOS, interruptible, sheet iOS, action sheet, onboarding iOS, Liquid Glass, glass, review HIG, DESIGN.md iOS, tokens iOS
  related-skills:
    - ui-router
    - ui-ux-pro-max
    - flutter-expert
    - flutter-animations
    - mobile-developer
    - responsive-design
    - scroll-landing-ops
    - stitch-router
allowed-tools: [Read, Edit, Write, Glob, Grep]
---

# iOS design ops

Proceso para pantallas que deben **sentirse como iPhone** dentro del stack JARVIS (Flutter y, si aplica, web). No sustituye la HIG genérica de `ui-ux-pro-max` ni el dominio de marca del producto. El valor está en el **chrome iOS**, la **presentación modal**, los **patrones de interacción**, el **motion fluido**, el **modo revisión**, el **vocabulario de tokens** (pt / Dynamic Type / adaptive) y la **traducción a Flutter**.

Asume iOS reciente (notch / Dynamic Island / home indicator). No mezclar lenguajes visuales de eras distintas sin marcarlo. iPad / Mac / Watch / TV / visionOS: fuera de alcance salvo brief explícito (entonces ampliar caso a caso; no estirar el layout iPhone). **Liquid Glass (iOS 26+)** solo si el brief lo pide; no es el default Flutter de los productos JARVIS.

## Cuándo usar y cuándo no

Usar cuando pidan **estilo iPhone**, **que se vea nativo en iOS**, checklist HIG, **auditar / review** de pantallas, tab bar / navigation stack iOS, safe areas con Dynamic Island, sheets/drag con inercia, action sheets, iconografía tipo SF Symbols en app Apple, o traducir un **DESIGN.md** / tokens de identidad iOS a Flutter.

No sustituye:

- `ui-ux-pro-max` — touch 44 pt, safe area, Dynamic Type, VoiceOver, háptica, gestos del sistema, estados vacíos/error, `interruptible` / `spring-physics` / `reduced-motion` (base; no duplicar aquí).
- Skill dominio del producto (`zonix-ui-design`, `corralx-ui-design`; viven en el repo de cada producto) — tokens y marca.
- `flutter-expert` / `flutter-animations` — widgets, lifecycle, APIs de animación Flutter.
- `scroll-landing-ops` — landing web con scroll narrativo; para motion con estética Apple remite a Motion fluido (incluye la traducción web).
- `stitch-router` — generar o sincronizar un DESIGN.md en la plataforma Stitch.

No usar para App Clips, Live Activities, Siri Shortcuts, Handoff o widgets de Home Screen (fuera del Flutter diario de los productos).

Lint de **código fuente** contra reglas HIG (CLI tipo hig-doctor): solo si el usuario lo pide explícitamente y con tooling externo; **no** está vendorizado en esta library ni se invoca `npx` desde aquí.

Precedencia: brand → dominio → overlay (opc.) → **`ios-design-ops`** → `ui-ux-pro-max` → `responsive-design`. Ver `ui-router`.

## Antes de diseñar

Cerrar con el usuario (o del brief del producto):

1. **Versión de iOS objetivo** — qué se asume (Dynamic Island sí/no; iOS 26+ o anterior). Marcar la era cuando una regla dependa de ella.
2. **Stack** — Flutter (default JARVIS) u otro. Las APIs Flutter de esta skill están verificadas en el SDK 3.35; con un SDK anterior, usar el fallback indicado.
3. **Idioma de navegación** — tab bar (2–5 destinos) vs stack push vs solo modales.
4. **Marca** — tokens del producto (o su `DESIGN.md`; ver Tokens); no inventar paleta “Apple blue” si el producto ya tiene brand.
5. **Una base de código para iOS y Android** — anotar en el brief, control por control, si adapta su aspecto a cada plataforma (constructores `.adaptive` como `Switch.adaptive`, `showAdaptiveDialog`) o si mantiene el diseño propio del producto. Empezar por navegación y modales: son los que más delatan una app que no es nativa.

Sin esto, no implementar chrome iOS a ciegas.

## Navegación y estructura

Elegir **un** modelo principal:

| Modelo | Uso | Flutter |
|--------|-----|---------|
| **Tab bar** | 2–5 destinos primarios, siempre visibles (salvo teclado/modal) | `CupertinoTabScaffold` + `CupertinoTabBar`; en app Material, `NavigationBar` / `BottomNavigationBar` |
| **Stack** | Jerarquía list → detail → edit | `Navigator` / `GoRouter` push con transición Cupertino; back = título de la pantalla anterior, no “Atrás” genérico |
| **Modal / sheet** | Tarea focal (componer, filtros, settings) | ver tabla de presentación abajo |

Reglas:

- **No hamburger** como navegación primaria en iOS: los usuarios esperan tabs.
- Cada tab **recuerda** su stack; tocar el tab activo vuelve a la raíz de ese tab.
- **Búsqueda** (marcar la era): iOS ≤ 18, campo en la nav bar o pull-to-reveal; iOS 26+, tab de búsqueda o campo en la parte inferior. No inventar un FAB de búsqueda estilo Material.
- **Swipe-back desde el borde** en todo push. En Flutter lo da la transición Cupertino (default en iOS: `pageTransitionsTheme` con `CupertinoPageTransitionsBuilder`); lo desactivan `PopScope(canPop: false)`, las rutas `fullscreenDialog` y las transiciones propias con `PageRouteBuilder`. Usarlos solo a propósito.

### Presentación modal

| Patrón | Cuándo | Flutter |
|--------|--------|---------|
| **Sheet** (medio / grande) | Tarea modal con escape claro; detents | iOS: `showCupertinoSheet` (hoja apilada que se cierra deslizando). Detents medio/grande: `showModalBottomSheet` (+ `isScrollControlled`) con `DraggableScrollableSheet(snap: true, snapSizes: …)` |
| **Full-screen cover** | Tarea inmersiva (editor, onboarding largo) | ruta `fullscreenDialog` o `PageRouteBuilder` opaco; sin swipe-back, así que Done/Cancel explícitos |
| **Popover** | Opciones ancladas al trigger (iPad+) | en **compact/iPhone** se comporta como sheet — diseñar ambos |
| **Action sheet** | 2–8 opciones + cancel; a menudo destructivo | `CupertinoActionSheet` / `showCupertinoModalPopup` |
| **Menú** | Opciones breves en contexto (menos “alarma”) | long-press: `CupertinoContextMenu`; desde un botón: `PopupMenuButton` tematizado (el SDK no trae menú desplegable Cupertino) |

En iPhone el popover no existe como tal: si el mock solo lo contempla, falta el diseño real (sheet o action sheet).

Alturas de referencia del chrome (pt). Son orientativas: los insets reales se leen de `MediaQuery.paddingOf(context)` / `SafeArea`, nunca como constantes.

| Pieza | Altura típica |
|-------|----------------|
| Inset superior (status bar) | notch ~44–50 · Dynamic Island ~59–62 |
| Navigation bar (compacta) | 44 |
| Large title (extra) | ~52 |
| Tab bar | 49 (`CupertinoTabBar` de Flutter: 50) |
| Home indicator inset | 34 |

Diseñar primero a **375 pt** de ancho (SE); validar Pro Max. Contenido interactivo **dentro** de `SafeArea`; `extendBody` / ignorar safe area solo para fondos decorativos.

## Componentes y patrones

- Listas como patrón base de contenido (settings agrupados, disclosure, toggles). Flutter: `CupertinoListSection` / `CupertinoListTile`, o su equivalente del tema del producto.
- Primario: botón relleno con acento de **marca** (no forzar systemBlue si hay brand).
- Destructivo: rojo. Deshacer o confirmar: ver Patrones de interacción.
- Swipe en filas para acciones; long-press → menú contextual.
- Teclado: tipo semántico (email, teléfono, URL) + autofill (`AutofillGroup` / hints).
- Acción primaria al alcance del pulgar (zona inferior) cuando el flujo es de una mano.
- **Estados** (vacío, error, carga): base en `ui-ux-pro-max`; para contenido, skeleton antes que spinner.

Flutter: preferir widgets de plataforma (`.adaptive` o Cupertino) o `Theme`/`CupertinoTheme` alineados al producto; no reimplementar controles nativos desde cero salvo branding explícito.

## Tipografía, color, iconos y materiales

- Tipografía: estilos semánticos que escalen (equivalente Dynamic Type). En Flutter: `Theme.of(context).textTheme` o estilos Cupertino; **no** `fontSize` fijos en cuerpo. El contenido escala siempre: nada de `TextScaler.noScaling` global; si una etiqueta de chrome (tab bar, nav bar) se rompe, limitar solo esa zona con `MediaQuery.withClampedTextScaling`. Probar el tamaño de texto del sistema al máximo.
- Color: roles semánticos (texto primario/secundario, superficie, destructivo). Light y dark; contraste ≥ 4.5:1. En productos JARVIS: tokens `AppColors` / tema — no hex sueltos “como Apple”.
- Espaciado: múltiplos de **4 u 8** pt; márgenes de lectura ~16 pt en iPhone.
- Iconos en **plataformas Apple**: SF Symbols (escalan con texto). En Flutter iOS: `CupertinoIcons` o asset aprobado; en Android/web: iconografía Material o del producto — **no** pretender SF Symbols fuera de Apple.
- Icono de app: cuadrado 1024; máscara squircle la aplica el sistema. Sin texto largo en el glifo.

### Tokens / DESIGN.md → Flutter

Si el brief o un `DESIGN.md` aportan identidad (tokens + prosa), leerlos como **contrato de valores** — no como export Swift. Vocabulario Apple → stack JARVIS:

| Concepto DESIGN.md / Apple | En Flutter (productos JARVIS) |
|----------------------------|-------------------------------|
| Dimensiones en **pt** (no px de dispositivo) | `logical pixels` vía `MediaQuery` / theme; no hardcodear `@2x`/`@3x` |
| `textStyle` + `fontSize` base (Dynamic Type) | `TextTheme` / estilos Cupertino; el `fontSize` del token es **base**, no fijo absoluto |
| Color `{ light, dark }` (y highContrast si viene) | pares en `ColorScheme` / `AppColors`; la variante de alto contraste se elige con `MediaQuery.highContrastOf`; sin hex sueltos en pantallas |
| `materials` / elevación por material | chrome translúcido del tema (las barras Cupertino ya lo son); no sustituir jerarquía solo con sombras. El look Liquid Glass sigue exigiendo brief |
| `rounded.curve: continuous` | `RoundedSuperellipseBorder` / `ClipRSuperellipse` (el SDK los documenta como el estilo iOS); fallback `ContinuousRectangleBorder` o `RoundedRectangleBorder` |
| Prosa de intent (por qué ese acento, qué es “sistema”) | guía de craft; **no** copiar ejemplos de estética de plantilla (ver Modo revisión) |

Para generar o sincronizar un DESIGN.md en Stitch: `stitch-router`, que instala en el repo producto las skills Stitch upstream (p. ej. `design-md`). **No** vender CLI Swift, `Theme.swift` ni Asset Catalog desde esta skill.

### Liquid Glass (solo si el brief lo pide)

Estética iOS 26+ / “glass”. En Flutter **no** existe `glassEffect`: aproximar; no portar SwiftUI.

1. **Jerarquía** — el glass enmarca **chrome y controles** (tab bar, nav, toolbars, sheets, chips flotantes). No barnizar superficies de contenido (listas, artículos, fotos de fondo de pantalla completa): rompe el muestreo y la legibilidad. Nunca glass sobre glass: una capa no puede muestrear otra; agrupar los controles cercanos en un solo contenedor.
2. **Uso** — *regular*: chrome estándar; *clear*: controles flotantes sobre media (mapa, foto, vídeo). Sobre media brillante, una capa oscura de atenuación (~35 %) bajo el glass clear. Tint solo con acento de **marca**.
3. **Armonía** — esquinas alineadas al contenedor/dispositivo; gestos fluidos (ver Motion fluido).
4. **A11y** — fallback opaco y sin morphing ornamental según Motion fluido, punto 9.

Flutter: `BackdropFilter` + `ImageFilter.blur` en chrome; con varias superficies glass en pantalla, `BackdropGroup` + `BackdropFilter.grouped` comparten una sola capa de fondo. El SDK advierte que el blur es caro: pocas capas y nada de blur dentro de celdas de listas. Barras Cupertino/`NavigationBar` translúcidas si el tema del producto lo permite; web: `backdrop-filter` con fallback opaco. Priorizar tokens `AppColors` / tema.

## Patrones de interacción

Proceso de producto, en el orden en que el usuario los encuentra. Complementa la presentación modal de arriba.

1. **Arranque** — abrir rápido y volver a donde el usuario lo dejó; nada de pantallas de logo que alarguen la espera. **Registro diferido** cuando el negocio lo permita: dejar explorar antes de pedir cuenta.
2. **Onboarding** — como mucho **3** pantallas y siempre saltable; el resto se enseña en contexto, cuando la función aparece, no con un tutorial obligatorio.
3. **Permisos en el momento de uso** — cámara, ubicación o notificaciones cuando el beneficio es evidente, con una explicación corta; nunca todos al primer arranque.
4. **Modalidad mínima** — modal solo para exigir atención, cerrar una tarea acotada o una experiencia inmersiva; si el usuario necesita conservar contexto, push o inline.
5. **Feedback** — cada acción responde de forma visible; háptica solo cuando confirma algo (selección, éxito), no en cada tap.
6. **Deshacer mejor que preguntar** — si la acción se puede revertir, ejecutarla y ofrecer deshacer; la confirmación modal (action sheet o alert) queda para lo irreversible o caro de revertir.
7. **Ajustes al alcance** — lo que se cambia a menudo vive dentro de la app, no solo en Ajustes del sistema.

Flutter: `ScaffoldMessenger` / SnackBar con `action` para deshacer; `HapticFeedback.selectionClick()` / `lightImpact()` para háptica; `permission_handler` (o el del producto) en el momento del uso; deep links / `restorationId` si el producto ya los usa.

## Motion fluido

Cuatro pruebas para cualquier cosa que el usuario pueda tocar mientras se mueve: ¿arranca desde donde está ahora?, ¿conserva la velocidad del dedo?, ¿aterriza donde apuntaba el gesto?, ¿se puede agarrar a mitad de camino? Si alguna falla, la interfaz se siente mecánica. El detalle genérico de springs está en `ui-ux-pro-max`; aquí, el checklist operativo con su traducción.

1. **Respuesta al down** — feedback al tocar (press), no solo al soltar. Arrastre/slider/sheet: seguimiento **1:1** durante el gesto.
2. **Offset de agarre** — al drag, respetar dónde agarró el usuario; no saltar al centro del elemento.
3. **Interrumpible** — el input nunca espera a que acabe una transición. Si el usuario agarra algo en movimiento, la animación nueva sale de lo que se ve en pantalla, no del destino que llevaba.
4. **Muelles, no duración fija** — para lo que el usuario puede tocar. Por defecto sin rebote; rebote leve **solo** si el gesto traía impulso (flick). Referencia de diseño: ~0.3–0.4 s sin rebote para reposicionar; rebote ~0.2 tras un flick.
5. **Handoff de velocidad** — al soltar, la animación arranca con la velocidad del dedo (sin costura drag→animación).
6. **Proyección** — al soltar, no ir al ancla más cercana al dedo: proyectar con la deceleración del scroll de iOS (~0.998 por ms) e ir al ancla más cercana a ese punto proyectado.
7. **Rubber-band** — en el borde, resistencia progresiva; no pared dura.
8. **Camino simétrico** — enter y exit por el mismo eje; popover/sheet anclado al trigger (`transform-origin` / Alignment del origen).
9. **Reducir movimiento y transparencia** (regla única; Liquid Glass y la checklist remiten aquí) — con reducir movimiento: fundido corto, sin rebote, parallax ni morphing ornamental. Con reducir transparencia o más contraste: superficies opacas. Flutter: `MediaQuery.disableAnimationsOf(context)`; Flutter no expone “reducir transparencia”, así que el fallback opaco se dispara con `MediaQuery.highContrastOf(context)`. Web: `@media (prefers-reduced-motion: reduce)` y `@media (prefers-reduced-transparency: reduce)`.

Flutter: `Listener` / `GestureDetector` / `RawGestureDetector` para capturar; `AnimationController` + `SpringSimulation` con `SpringDescription.withDurationAndBounce` (el SDK lo documenta como equivalente al `spring(duration:bounce:)` de SwiftUI): `bounce: 0` y 300–400 ms para reposicionar, `bounce: 0.2` tras un flick. Al interrumpir, parar y relanzar desde `controller.value` con la velocidad actual. Proyección: `FrictionSimulation(0.135, posición, velocidad).finalX` equivale a 0.998 por ms con velocidad en px/s. Rubber-band: `BouncingScrollPhysics` (default en iOS) ya lo aplica al scroll; no forzar `ClampingScrollPhysics` global. No portar a Flutter snippets JS/CSS ni de Framer Motion.

Web: Pointer Events con `setPointerCapture` para seguir el dedo 1:1 aunque salga del elemento; una librería de springs que retargetee desde el valor y la velocidad actuales; nada de CSS transitions ni `@keyframes` en lo que se arrastra. `scroll-landing-ops` remite aquí.

## Licencias de Apple

- **SF Pro / SF Symbols**: solo en plataformas Apple según licencia de Apple; no empaquetar SF Pro en web ni Android.
- **Texto de la HIG**: reescribir proceso; no pegar párrafos de developer.apple.com.
- Referencias oficiales (enlaces, no copia): [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/), [SF Symbols](https://developer.apple.com/sf-symbols/).

## Modo revisión

Cuando pidan **auditar**, **review HIG** o **que se vea menos genérica** una pantalla Flutter (screenshot, mock o código):

1. Contexto primero: plataforma y framework, qué trabajo hace la pantalla y qué debería recordarse de ella, y qué permite medir el artefacto (el contraste real solo se mide con valores hex, no sobre un JPEG).
2. Lentes **en este orden**: (1) a11y, (2) convenciones de plataforma iOS, (3) craft visual, (4) interacción, (5) copy. Usar las secciones de esta skill + `ui-ux-pro-max`; **no** pegar corpus HIG de terceros.
3. Cada hallazgo en tres partes: **qué pasa**, **por qué importa** (el principio, sin citar párrafos de Apple) y **arreglo** en Flutter. Severidad: bloqueante (a11y o tarea imposible) → alta → media → baja.
4. **Craft:** ¿la pantalla tiene punto de vista? Un solo gesto propio; el chrome se queda familiar y la identidad vive en color, tipografía y momentos concretos. Desconfiar de la paleta o la tipografía que no se pueden justificar desde la marca o el contenido: suele ser la estética por defecto de un generador. La marca cede ante el contenido.
5. Informe: **veredicto** (nivel: lista / lista con ajustes / requiere cambios / bloqueada, y dos frases) → **hallazgos** ordenados por severidad (qué / por qué / arreglo; el craft entra como un hallazgo más) → **qué funciona** (para no romperlo al arreglar). Omitir lo vacío.

## Verificación

Antes de dar por lista una UI “estilo iPhone”, recorrer esta checklist (sí/no + arreglo). La base genérica (targets ≥ 44 pt, contraste, estados vacíos/error/carga) es la checklist pre-entrega de `ui-ux-pro-max`; aquí va solo lo específico de iOS. Meta: filas en verde + sensación nativa (sin fugas Material donde el brief pida iOS).

Si “no se siente Apple”, casi siempre fallan las filas 2, 3, 5 u 8, o el espaciado no sigue la rejilla de 4/8.

| # | Pregunta | Si no |
|---|----------|--------|
| 1 | ¿Safe areas en SE y Pro Max (notch / Island / home indicator)? | `SafeArea` / `MediaQuery.paddingOf`, sin constantes |
| 2 | ¿Light y Dark con tokens semánticos? | Quitar colores hardcodeados |
| 3 | ¿Texto escala con el sistema sin romper layout (sin `TextScaler.noScaling` global)? | Estilos semánticos; limitar solo el chrome |
| 4 | ¿A11y: labels, decorativos ocultos, traits, color no único canal; VoiceOver/TalkBack completa el flujo? | `Semantics` / `ExcludeSemantics` + hints |
| 5 | ¿Navegación iOS (tabs/stack/modal) sin hamburger ni FAB ajeno? | Rehacer chrome |
| 6 | ¿Swipe-back desde el borde funciona en cada push? | Transición Cupertino; revisar `PopScope`, `fullscreenDialog` y rutas propias |
| 7 | ¿Presentación modal correcta (sheet vs cover vs action sheet; popover pensado en compact)? | Cambiar patrón |
| 8 | ¿Controles nativos, Cupertino o `.adaptive`, sin toggles ni pickers dibujados a mano? | Sustituir por widgets de plataforma |
| 9 | ¿Gestos drag/sheet se pueden interrumpir y retargetear sin salto? | Partir del valor en pantalla + handoff de velocidad |
| 10 | ¿Bordes con rubber-band; reducir movimiento/transparencia según Motion fluido #9? | Ajustar springs / fundido / opacar |
| 11 | ¿Onboarding breve con skip; permisos solo en el momento de uso? | Acortar flujo / mover permisos |
| 12 | ¿Acciones reversibles con deshacer en lugar de confirmaciones en cascada? | Sustituir alertas por deshacer |
| 13 | Si el brief pide glass: ¿solo en chrome, sin glass sobre glass, con fallback opaco? | Quitar blur de contenido / agrupar / opacar |
| 14 | ¿Tesis y gesto propio claros; sin estética de plantilla? | Definir punto de vista o justificar un utilitario sobrio |
| 15 | Si hay DESIGN.md/tokens: ¿pt + Dynamic Type + light/dark + esquinas continuas, sin export Swift? | Mapear a Theme/`AppColors`; remitir a Stitch si falta el doc |

Además: no bloquear los gestos del sistema (bordes superior e inferior). Reportar solo lo verificado (`verification-before-completion`).

Basado en: wondelai/skills `ios-hig-design` (MIT); emilkowalski/skills `apple-design` (MIT); borghei/Claude-Skills `apple-hig-expert` (MIT + Commons Clause); raintree-technology/hig-doctor (MIT tooling; refs Apple no incorporadas); Prisma-Labs-Dev/apple-skills `ios-liquid-glass` (MIT; solo proceso); dickwu/apple-design-skill (sin licencia publicada: solo ideas, redacción propia; corpus HIG © Apple no incorporado); wei18/designmd-swift `DESIGN-apple-swiftui` (Apache-2.0, deriva de google-labs-code/design.md; vocabulario tokens → Flutter, sin CLI/Swift). Solo el proceso, reescrito para JARVIS/Flutter. Fuentes, SHA y decisiones: [docs/IOS_DESIGN_INTEGRATION.md](../../../docs/IOS_DESIGN_INTEGRATION.md).
