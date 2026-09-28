# Oleada iOS design — integración JARVIS

Nueve fuentes externas de diseño iPhone / HIG revisadas en septiembre de 2026. Siete aportaron **proceso** a una sola skill acumuladora, [`ios-design-ops`](../skills/mobile/ios-design-ops/SKILL.md) (v1.7), reescrito en español para Flutter y, si aplica, web. Dos se descartaron. No se vendoriza código, CLI, MCP ni texto de la HIG de Apple.

## Fuentes

| # | Fuente | SHA | Licencia (titular) | Decisión | Qué entró |
|---|--------|-----|--------------------|----------|-----------|
| 1 | [wondelai/skills `ios-hig-design`](https://github.com/wondelai/skills/blob/main/ios-hig-design/SKILL.md) | `c172996` | MIT (Wondel.ai sp. z o.o.) | Fold | v1.0: chrome, navegación, checklist |
| 2 | [emilkowalski/skills `apple-design`](https://github.com/emilkowalski/skills/tree/main/skills/apple-design) | `d16ebe6` | MIT (Emil Kowalski) | Fold | v1.1: motion fluido; v1.7: su traducción web |
| 3 | [borghei/Claude-Skills `apple-hig-expert`](https://github.com/borghei/Claude-Skills/blob/main/product-team/apple-hig-expert/SKILL.md) | `5318eda` | MIT + Commons Clause (Amin Borghei) | Fold | v1.2: presentación modal, estados, a11y operativa |
| 4 | [raintree-technology/hig-doctor](https://github.com/raintree-technology/hig-doctor) | `3ec08f5` | MIT (Raintree Technology); refs © Apple no incorporadas | Fold | v1.3: patrones de interacción; v1.7: registro diferido |
| 5 | [Prisma-Labs-Dev/apple-skills `ios-liquid-glass`](https://github.com/prisma-labs-dev/apple-skills) | `4986260` | MIT (Ilia Abolhasani) | Fold | v1.4: Liquid Glass (proceso); v1.7: sin glass sobre glass |
| 6 | [dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill) | `39ea3fb` | Sin licencia publicada; texto HIG © Apple | Fold, solo ideas | v1.5: modo revisión (redacción propia desde v1.7) |
| 7 | [WTPieh/SigmaMCP](https://github.com/WTPieh/SigmaMCP) | `8ca91f7` | Sin licencia publicada | Dejar | Nada: MCP Figma → SwiftUI, ingeniería Swift |
| 8 | [bernaferrari/FigmaToCode](https://github.com/bernaferrari/FigmaToCode) | `f5c4831` | GPL-3.0 | Dejar | Nada: plugin de codegen, sin proceso HIG |
| 9 | [wei18/designmd-swift `DESIGN-apple-swiftui`](https://github.com/wei18/designmd-swift/blob/main/docs/DESIGN-apple-swiftui.md) | `60b7231` | Apache-2.0 (Wei); deriva de [google-labs-code/design.md](https://github.com/google-labs-code/design.md) (Google LLC) | Fold | v1.6: tokens DESIGN.md → Flutter |

**v1.7 (cierre):** auditoría con dos jueces independientes. Se fusionaron las reglas repetidas por folds sucesivos, se verificaron las APIs Flutter contra el SDK 3.35.2, se reescribieron los pasajes cercanos a las fuentes y se corrigió la atribución.

## Qué toca cada skill

| Skill | Papel |
|-------|-------|
| `ios-design-ops` | Proceso completo: chrome, modales, patrones, Liquid Glass, motion, modo revisión, tokens |
| `ui-router` | Precedencia y escenarios "Flutter con aspecto iPhone" y "Auditar pantalla estilo iPhone" |
| `flutter-expert` | Puntero a `ios-design-ops` para apariencia iPhone |
| `scroll-landing-ops` | Remite la traducción web del motion Apple a `ios-design-ops` |
| `ui-ux-pro-max` | Base HIG genérica; no se edita (lo regenera `scripts/patch-ui-ux-pro-max.py`) |

## Reglas de la acumuladora

- Una fuente nueva **mejora o reescribe** la sección que ya existe; no añade una segunda versión.
- Tope de 300 líneas; al acercarse, fusionar en vez de añadir.
- No editar `ui-ux-pro-max` ni ninguna skill que escriba un `scripts/sync-*.sh`.
- Redacción propia: nada de texto de las fuentes ni de la HIG. SF Pro y SF Symbols solo en plataformas Apple.
- APIs Flutter solo si existen en el SDK (`rg` en `$FLUTTER_ROOT/packages/flutter/lib`) o en la fuente. Marcar la era de iOS cuando una regla dependa de ella.
- Sin marca de producto: los tokens viven en la skill de dominio de cada repo.
- En la skill, la línea "Basado en" lleva repo y licencia; SHA, titulares y decisiones van en este doc.

## Añadir una fuente

1. `git status`: anotar los cambios ajenos y no tocarlos.
2. Clonar en `/tmp` con `--depth 1`; anotar SHA, licencia y titular.
3. `python3 skills/ops/skill-security-auditor/scripts/skill_security_auditor.py <carpeta> --json`. FAIL rechaza la fuente; WARN sigue con los avisos en el informe.
4. Clasificar cada criterio. **Fold** si está en la fuente, no está ya en la library (buscar con `rg` en `skills/`, incluido `ui-ux-pro-max`), es diseño y no ingeniería Swift, y se puede reescribir sin copiar. Si no, **Dejar** o **Rechazar**.
5. Escribir en `ios-design-ops` (y como mucho 6 skills vecinas), con la traducción a Flutter.
6. `python3 scripts/sync-catalog.py && python3 scripts/sync-lock.py && bash scripts/validate-all.sh`.
7. Añadir la fila en la tabla de fuentes. Commit y push solo con orden explícita.

## Productos

`ios-design-ops` no está en ningún `.global-sync-manifest`: en los productos llega por la instalación global (`bash scripts/install.sh --all`). ZonixPharma-Front, CorralX-Frontend y ZONIX-IMPORT-MODELO-NEGOCIO tienen `ui-router` y `flutter-expert` como passthrough; tras un commit que los cambie, correr su sync:

- Zonix y ZONIX-IMPORT: `./scripts/sync-global-skills-from-library.sh` + `./scripts/check-global-skills-sync.sh` en cada repo ([ZONIX_INTEGRATION.md](ZONIX_INTEGRATION.md)).
- CorralX: `./scripts/sync-all-corralx-skills.sh` en cualquiera de sus repos ([CORRALX_INTEGRATION.md](CORRALX_INTEGRATION.md)).
