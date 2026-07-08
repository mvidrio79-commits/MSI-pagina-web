# Proyecto: Sitio web MSI (Materiales y Servicios Industriales)

## Sobre el cliente
Empresa industrial que ofrece servicios de mantenimiento, soldadura y fabricación de piezas metálicas, instalaciones industriales y diagnóstico/inspección. El sitio es **informativo** (no requiere base de datos ni e-commerce). Objetivo principal: generar contacto/cotizaciones.

## Estado actual
- `index.html` (o `msi-inicio_1.html`) contiene la página de inicio completa: header, hero, franja de confianza/capacidades, servicios, nosotros, proyectos, contacto, footer, botón flotante de WhatsApp.
- Varios textos están marcados entre `[corchetes]` como placeholders (años de experiencia, certificaciones, datos de contacto, fotos de proyectos) — están **pendientes de confirmar con el cliente**. No inventar cifras ni datos reales para reemplazarlos; dejar el placeholder o preguntar primero.

## Sistema de diseño — seguir siempre estas reglas

### Paleta de colores (variables CSS ya definidas en :root)
- `--void: #05080d` — fondo general (negro azulado)
- `--panel: #0d1520` / `--panel-2: #101b29` — fondos de tarjetas y secciones
- `--navy: #0a3a68` — azul marino estructural
- `--signal: #2fa8f0` — azul acento principal (botones, íconos, highlights)
- `--arc: #7fd8ff` — azul claro para hover/glow
- `--plate: #eef4f9` — texto claro / blanco de placa
- `--steel: #8b98a8` — texto secundario / gris azulado

No introducir colores nuevos fuera de esta paleta sin pedir confirmación. No usar negro puro (#000) ni blanco puro (#fff).

### Tipografía
- **Oswald** (condensada, mayúsculas) — todos los títulos (h1, h2, h3, `.display`)
- **Inter** — texto de cuerpo
- **JetBrains Mono** — etiquetas técnicas, eyebrows, datos tipo spec (clase `.mono`)

### Elemento firma: la "placa cortada" (clase `.plate`)
Toda tarjeta, botón primario/ghost, panel de contacto y visual del hero usa la forma de esquina cortada (`clip-path` tipo placa industrial), inspirada en la forma del logo. **Este es el elemento distintivo del sitio — mantenerlo consistente en cualquier componente nuevo** (nuevas tarjetas, modales, badges, etc. deben usar `.plate` o replicar el mismo `clip-path`).

### Otros patrones establecidos
- Fondo tipo "blueprint" (cuadrícula sutil) solo en el hero — clase `.blueprint`.
- Botones: `.btn-primary` (degradado azul, texto oscuro) y `.btn-ghost` (contorno, transparente).
- Nunca usar números/estadísticas como placeholder genérico ("00") — el cliente pidió explícitamente evitar eso. Si falta un dato cuantitativo, usar texto descriptivo entre corchetes en su lugar, no un número inventado.

## Convenciones de trabajo
- Mantener todo en un solo archivo HTML por ahora (CSS y JS inline) a menos que se indique migrar a un proyecto con build (Next.js, Vite, etc.).
- Cualquier nueva sección debe seguir el mismo patrón de `.container`, `.section`, `.section-head` ya usado.
- Antes de reemplazar un placeholder `[entre corchetes]`, preguntar si ya se tiene el dato real confirmado por el cliente.
- Idioma del sitio: español (México/LatAm neutro).
