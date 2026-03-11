# 🔍 Auditor de Accesibilidad — Skill para Claude

Un skill para [Claude](https://claude.ai) que audita interfaces digitales contra el estándar **WCAG 2.2 Nivel AA** desde una perspectiva de **diseño/UX**. Mandás una URL o un screenshot y recibís un reporte estructurado con problemas críticos, advertencias y sugerencias de fix concretas.

---

## ¿Qué hace?

Dado una URL o captura de pantalla de una interfaz, el skill:

- Analiza visualmente el diseño contra WCAG 2.2 AA
- Categoriza los problemas por severidad: ❌ Crítico / ⚠️ Advertencia / ✅ OK
- Reporta el criterio WCAG específico que se incumple
- Sugiere cómo arreglarlo con ejemplos concretos
- Prioriza las acciones por urgencia

### Categorías que evalúa

- 🎨 Contraste de colores (texto, componentes UI, íconos)
- 📝 Tipografía y legibilidad
- 🖱️ Tamaño de áreas de toque/clic
- 🔍 Indicadores de foco visible
- 🖼️ Imágenes e íconos (alt text, contexto)
- 🎯 Uso de color como único indicador de estado
- 📋 Formularios (etiquetas, mensajes de error)
- 🏗️ Jerarquía visual y estructura
- 📱 Zoom y escalabilidad
- ✨ Animaciones y movimiento

---

## Instalación

### Opción 1 — Instalar el `.skill` directamente

1. Descargá el archivo [`accesibilidad-wcag.skill`](https://github.com/dlcastan/auditor-de-accesibilidad/blob/main/auditor-de-accesibilidad.skill)
2. Abrí **Claude Desktop** en modo **Cowork**
3. Hacé clic en **"Copy to your skills"** o arrastrá el archivo a la sección de skills

### Opción 2 — Copiar el SKILL.md manualmente

1. Copiá el contenido de [`accesibilidad-wcag/SKILL.md`](https://github.com/dlcastan/auditor-de-accesibilidad/blob/main/auditor-de-accesibilidad.skill)
2. Creá una carpeta `accesibilidad-wcag/` dentro de tu directorio de skills
3. Pegá el contenido en un archivo `SKILL.md`

---

## Uso

Una vez instalado, simplemente mencioná accesibilidad en tu mensaje:

```
Revisá la accesibilidad de https://mi-sitio.com
```

```
Chequeá el WCAG de esta pantalla [screenshot]
```

```
¿Cumple con WCAG 2.2 este formulario? https://...
```

```
Haceme una auditoría de accesibilidad de esta landing page
```

El skill se activa automáticamente y genera un reporte como este:

```
## 🔍 Reporte de Accesibilidad — Mi Sitio
Estándar: WCAG 2.2 Nivel AA | Perspectiva: Diseño/UX

### Resumen Ejecutivo
| Severidad   | Cantidad |
|-------------|----------|
| ❌ Crítico  | 3        |
| ⚠️ Advertencia | 5     |
| ✅ OK       | 8        |

Puntuación general: Necesita trabajo

### ❌ Problemas Críticos
1. Contraste insuficiente en botón principal
   - Criterio WCAG: 1.4.3 Contraste (Mínimo)
   - Descripción: El texto blanco sobre fondo azul claro tiene ratio 2.8:1...
   - 💡 Fix sugerido: Cambiar el fondo a #0055AA para alcanzar ratio 4.6:1
...
```

---

## Requisitos

- **Claude Desktop** con Cowork mode activado, o
- **Claude.ai** con soporte de skills

---

## Estándar de referencia

Este skill está basado en [WCAG 2.2](https://www.w3.org/TR/WCAG22/) publicado por el W3C, Nivel de conformidad **AA**. Cubre todos los criterios de Nivel A y AA relevantes para evaluación visual/UX.

Para una referencia rápida de los criterios: [WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)

---

## Limitaciones

- El análisis de **contraste exacto** requiere valores de color precisos. Si la imagen tiene baja resolución, el skill lo indica y recomienda verificar con herramientas como [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/).
- Los **estados interactivos** (hover, focus, error) no siempre son visibles en un screenshot estático — el skill indica cuáles no pudo evaluar.
- El análisis es **visual/UX**, no una auditoría de código. Para auditoría técnica completa, complementar con [axe DevTools](https://www.deque.com/axe/) o [Lighthouse](https://developer.chrome.com/docs/lighthouse/).

---



## Autor
Desarrollado por Diego Lopez Castan

## Licencia
Uso libre para fines educativos y personales.
